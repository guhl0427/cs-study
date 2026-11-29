---
id: l-llm-agent
slug: llm-agent
title: Agent 与记忆：从单轮到自主循环
difficulty: 3
estMinutes: 85
tags: [大模型, Agent, 上下文管理]
summary: Agent = 模型 + 工具 + 循环 + 终止条件——ReAct 模式（思考→行动→观察）的最小实现、对话记忆的分层策略、成本与延迟的优化清单；把前三篇的零件组装成「会自己干活的助手」。
updated: 2026-11-29
resources:
  - id: r-anthropic-agents
    title: Anthropic · Building Effective Agents
    url: https://www.anthropic.com/research/building-effective-agents
    type: doc
    difficulty: 3
    note: Agent 设计模式的权威方法论（工作流 vs Agent 的边界），本篇架构判断的出处。
  - id: r-langchain-agents
    title: LangGraph 文档
    url: https://langchain-ai.github.io/langgraph/
    type: doc
    difficulty: 3
    note: 工业级 Agent 编排框架——本篇手写循环之后再去看它，就知道框架帮你省了什么。
---

> 一句话定义：Agent = **模型 + 工具 + 循环 + 终止条件**——模型在循环里「思考→调工具→看结果→再思考」直到任务完成；记忆与上下文管理决定它能不能跑得久，成本与延迟优化决定它能不能用得起。

## 概念讲解

**Agent 与 FC 的关系**。Function Calling（上一篇）给了模型「出主意」的能力；Agent 给它**自主循环**——不再是你问一句它答一句，而是「给一个目标，它自己拆步骤、自己调工具、自己判断完成」：

```text
FC 单次循环：   提问 → 调工具 → 回答（人工驱动每一步）
Agent 自主循环：目标 → [思考→行动→观察]×N → 完成报告（模型自己驱动）

Agent 的额外三件套：
  1. 终止条件：什么时候算做完（模型判断 + 硬性轮数上限双保险）
  2. 记忆：跨步骤记住已做过的（上下文）与跨会话记住的（持久化）
  3. 观察：工具结果作为「环境反馈」喂回，指导下一步
```

**最小 Agent：ReAct 循环**。ReAct（Reasoning + Acting）是最经典模式——思考、行动、观察循环，手写版 60 行讲透原理：

```python
import json
from openai import OpenAI

client = OpenAI()
MAX_STEPS = 10                                  # 硬性终止条件 1：轮数上限

AGENT_SYSTEM = """你是运维助手，可以调用工具完成任务。
每次回复可以：
- 调用一个工具（tool_calls）
- 或输出 {"done": true, "summary": "..."} 表示任务完成
先想清楚步骤再动手；工具报错时分析原因调整，不要重复同样的调用。"""

def agent_run(goal: str, tools, toolbox) -> str:
    messages = [
        {"role": "system", "content": AGENT_SYSTEM},
        {"role": "user", "content": f"目标：{goal}"},
    ]
    for step in range(MAX_STEPS):
        resp = client.chat.completions.create(
            model="gpt-4o-mini", messages=messages, tools=tools,
        )
        msg = resp.choices[0].message

        # 终止条件 2：模型自己说做完了
        if msg.content and '"done": true' in msg.content.lower():
            return msg.content

        if not msg.tool_calls:                 # 没调工具也没说完成 → 引导它继续
            messages.append(msg)
            messages.append({"role": "user", "content": "任务完成了吗？完成后输出 done JSON；否则继续调用工具。"})
            continue

        messages.append(msg)
        for call in msg.tool_calls:
            args = json.loads(call.function.arguments)
            try:
                result = toolbox[call.function.name](**args)
            except Exception as e:
                result = {"error": str(e)}     # 错误是「观察」的一部分——喂回循环
            print(f'  [step {step+1}] {call.function.name}({args}) → {str(result)[:80]}')
            messages.append({"role": "tool", "tool_call_id": call.id,
                             "content": json.dumps(result, ensure_ascii=False)})
    return "达到最大步数仍未完成——目标可能过于模糊或工具不足，人工介入。"
```

```python
# 实战目标示例：Agent 自己编排两个工具
# tools/toolbox：check_status(server)（查状态）+ restart_service(server)（重启）
print(agent_run("web-1 服务响应慢，查一下并处理", tools, toolbox))
# 典型执行轨迹：
#   [step 1] check_status(web-1) → {"cpu": 92, "mem_ok": true, "resp_ms": 3400}
#   [step 2] restart_service(web-1) → {"restarted": true}
#   [step 3] check_status(web-1) → {"cpu": 31, "resp_ms": 120}    ← 自我验证！
#   {"done": true, "summary": "重启后恢复，CPU 92%→31%，响应 3400ms→120ms"}
```

step 3 的自我验证是 Agent 与普通 FC 调用的本质区别——它不仅「做了」，还「确认做对了」。

**记忆的分层策略**。跑得久的 Agent 必须管理记忆——三个层次，按需启用：

```text
1. 短期记忆 = messages 列表本身
   问题：工具调用多轮后爆炸（几十轮 × 每轮几千 token）
   对策：滑动窗口（保留最近 N 轮）/ 工具中间结果丢弃只留结论

2. 会话记忆 = 任务级别的摘要
   对策：每 N 步让模型把历史压缩成摘要，替换原始历史
   （"此前已完成：诊断（CPU 92%）；重启；验证通过。当前步骤：…"）

3. 长期记忆 = 跨会话持久化（用户偏好/历史结论）
   对策：向量库存对话结论（RAG 篇的设施复用），新会话开场注入相关记忆
```

```python
def compact_history(messages, keep_recent=6):
    """短期记忆压缩：system 保留 + 早期历史换成摘要 + 最近若干轮保留"""
    system = [m for m in messages if m["role"] == "system"]
    recent = [m for m in messages if m["role"] != "system"][-keep_recent:]
    old = [m for m in messages if m["role"] != "system"][:-keep_recent]
    if not old:
        return system + recent
    summary = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content":
            "把以下对话历史压缩成 200 字以内的要点（保留已完成的步骤、关键数据、待办）：\n" +
            json.dumps(old, ensure_ascii=False)[:4000]}],
    ).choices[0].message.content
    return system + [{"role": "system", "content": f"此前进展摘要：{summary}"}] + recent
# 在 agent_run 的每轮循环末尾调用——上下文恒定，成本可预算
```

**成本与延迟优化清单**。Agent 是 LLM 应用里的「重装部队」，每一分优化都值得：

```text
模型分级：简单步骤（格式化/摘要）用便宜模型，复杂决策用强模型——路由在代码里写清
上下文瘦身：工具结果只保留必要字段（别把整个 API 响应塞进 messages）
缓存：相同的工具调用结果短期缓存（幂等工具）；相同前缀的 prompt 用厂商的前缀缓存
并行：独立工具并行调用（models 的 parallel tool calls）
早停：验证通过立即 done，不「多走一步求安心」
预算：每次 Agent 运行记录 token 消耗与花费——没有预算观测就没有成本控制
```

**什么时候不该用 Agent**（Anthropic 方法论的核心判断）：**能确定步骤的任务写成固定工作流**（代码里写死「先查再重启再验证」）——确定性高、便宜、可测试；**步骤无法预知、需要根据环境随机应变**的任务才值得 Agent 循环。Agent 的「自主性」是双刃剑：灵活性换来不可预测性与成本——工程判断力就在这条边界上。

**工具清单的设计原则**。Agent 的行为质量上限由工具清单决定——设计工具时过四问：

```text
1. 粒度合适吗？——太细（get_user/get_order/merge 全拆开）模型要编排十步；
   太粗（process_everything 一把梭）模型没有决策空间——按「业务意图」拆
2. 有验证入口吗？——写操作工具应该配对应的读工具（restart 配 check_status），
   让 Agent 能自我验证（step 3 的自我检查就是靠它）
3. 错误可诊断吗？——工具报错要带「可行动的信息」（'订单不存在，已有 id: 88123'）
   而不是裸 traceback（模型读不懂堆栈只会瞎重试）
4. 数量克制吗？——20+ 工具时选择准确率明显下降，按任务域拆分多个专用 Agent
   （运维 Agent/客服 Agent），而不是造一个全能巨兽
```

## 跟做主线：运维助手 Agent 全流程

用「查状态+重启+验证」三工具跑通主线，再故意制造故障观察行为：

```python
# ops_agent.py —— 三工具运维 Agent（toolbox 用假数据模拟）
import random

def check_status(server: str) -> dict:
    return {"cpu": random.choice([15, 92]), "resp_ms": random.choice([120, 3400]),
            "mem_ok": True}
def restart_service(server: str) -> dict:
    return {"restarted": True}
def get_logs(server: str, lines: int = 20) -> dict:
    return {"tail": ["ERROR OOM at ...", "ERROR OOM at ..."]}

toolbox = {"check_status": check_status, "restart_service": restart_service,
           "get_logs": get_logs}

print(agent_run("web-1 响应慢，查明原因并处理", tools, toolbox))
# 观察：模型是否先 get_logs 找原因（而不是盲目重启）？是否自我验证？
# 追踪实验：print 每轮的 token 用量（resp.usage），接入 compact_history 前后对比总消耗
```

验收观察点：① 面对含糊目标（"看看 web-1 怎么了"）是否先收集信息再行动；② 工具连续报错 3 次后是否改变策略（而不是无限重试）；③ 总 token 消耗在接入记忆压缩后的下降幅度。

## 常见坑

1. **坑 1：没有终止条件**。轮数上限 + 模型自报 done 必须双保险——失控 Agent 一夜烧掉预算上限。
2. **坑 2：目标写得含糊**。"处理一下" "优化一下" 让模型自由发挥到失控——目标要可验证（"让响应时间 <200ms"），模型才知道何时 done。
3. **坑 3：工具结果全量进上下文**。一次 API 响应 5000 字全塞进去，三轮就撑爆预算——工具层先裁剪，只留模型需要的字段。
4. **坑 4：写操作没有人工闸门**。restart/deploy/退款类工具直接执行 = 交给一个「概率性正确」的系统——高风险工具要「请求确认」模式（Agent 输出建议 → 人批准 → 程序执行）。
5. **坑 5：把 Agent 当万能药**。固定流程的业务硬上 Agent——成本翻倍且不可测。先问「步骤能不能预知」，能预知就写工作流。
6. **坑 6：不做可观测**。Agent 的失败是「过程性失败」（第 7 步跑偏了）——每轮记录（步骤/工具/参数/结果/token）才能复盘，没有日志的 Agent 无法调试。

## 小练习

1. 跑通运维 Agent 主线，记录一次完整执行的步骤轨迹（每步调了什么工具、为什么——从输出推断模型思路）。
2. 终止实验：把 MAX_STEPS 设为 2 观察截断行为；再把目标改成不可完成的（"删除数据库"），观察模型如何拒绝或失败——验证双保险。
3. 记忆实验：跑一个 15+ 步的长任务（让工具随机报错拉长流程），接入 compact_history 对比总 token 消耗与完成质量。
4. 人工闸门实验：把 restart_service 改成「请求确认」模式（Agent 输出建议后暂停，人工输入 y/n 继续），改造 agent_run 循环。
5. 思考题：「工作流 vs Agent」的选择本质是在「确定性收益」与「灵活性收益」之间权衡——为你现在的项目列出 3 个候选任务，逐一判断该用哪种，写出判断依据。

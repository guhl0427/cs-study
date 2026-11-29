---
id: l-llm-tools
slug: llm-tools
title: Function Calling：让模型调用你的函数
difficulty: 3
estMinutes: 80
tags: [大模型, Tool Use, 工程化]
summary: 工具定义的 schema 写法、模型「决定调用」→ 程序「执行」→ 结果「回填」的完整循环、多工具路由与并行调用——LLM 从「聊天机器人」变成「会干活的助手」的关键机制。
updated: 2026-11-29
resources:
  - id: r-openai-fc
    title: OpenAI · Function Calling 指南
    url: https://platform.openai.com/docs/guides/function-calling
    type: doc
    difficulty: 2
    note: 工具定义与调用循环的官方正篇；本篇代码结构与其对齐。
  - id: r-anthropic-tools
    title: Anthropic · Tool Use
    url: https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview
    type: doc
    difficulty: 2
    note: 另一家的实现对照——设计思想一致，schema 细节有差异。
---

> 一句话定义：Function Calling = 你「声明」函数清单（名字+参数 schema+描述），模型「决定」调谁并生成参数 JSON，**你的代码**真正执行后把结果回填——模型只出主意，程序才动手；这个循环是所有 Agent 应用的地基。

## 概念讲解

**模型不能自己执行任何东西**——这是理解 FC 的第一句话。模型输出的是「我想调 get_weather，参数是 {city: 北京}」这样的**意图**；真正发 HTTP 请求查天气的是你的 Python 代码。执行权永远在程序手里，模型只负责「选工具 + 填参数」：

```text
┌────────┐ 1.提问+工具清单   ┌──────────┐
│ 你的程序 │ ───────────────→ │   模型    │
│         │                  │          │
│  3.执行  │ ←─────────────── │ 2.决策    │
│ get_weather("北京")         │ 「调 get_weather│
│         │                  │  参数 {city:北京}」│
│  4.回填  │ ───────────────→ │          │
│ 结果 24℃ │   5.生成最终回答   │ 「北京今天 24℃…」│
└────────┘                  └──────────┘
```

**工具定义：schema 即接口**。工具定义由三部分组成——名字、参数 schema、描述（模型靠描述决定用不用这个工具，描述的质量直接影响选择准确率）：

```python
import json

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市当前天气。用户问天气/温度/是否下雨时使用。",
            "parameters": {
                "type": "object",
                "properties": {
                    "city":    {"type": "string", "description": "城市名，如「北京」"},
                    "unit":    {"type": "string", "enum": ["celsius", "fahrenheit"],
                                "description": "温度单位，默认 celsius"},
                },
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "query_order",
            "description": "按订单号查询物流状态。用户问「我的订单/快递到哪了」时使用。",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string", "description": "订单号，格式 ORD-数字"},
                },
                "required": ["order_id"],
            },
        },
    },
]
```

schema 写法的三条经验：**description 写「什么时候用」而不只是「这是什么」**（模型的选择依据是场景匹配）；**enum 约束有限取值**（和结构化输出同理，减少参数跑偏）；**required 只放真必填**（可选参数放 properties 不进 required，模型会自己决定传不传）。

**执行循环：五步代码骨架**。把上图翻译成代码（这是 FC 的标准范式，所有厂商都长这样）：

```python
from openai import OpenAI
client = OpenAI()

def get_weather(city: str, unit: str = "celsius") -> dict:
    # 真实实现调天气 API；这里用假数据演示流程
    return {"city": city, "temp": 24, "condition": "晴", "unit": unit}

def query_order(order_id: str) -> dict:
    orders = {"ORD-77001": {"status": "运输中", "eta": "明天 18:00"},
              "ORD-77002": {"status": "已签收", "eta": None}}
    return orders.get(order_id, {"error": f"订单 {order_id} 不存在"})

TOOLBOX = {"get_weather": get_weather, "query_order": query_order}   # 名字→实现的路由表

def run_agent(user_msg: str) -> str:
    messages = [{"role": "user", "content": user_msg}]
    for _ in range(5):                                    # 最多 5 轮工具调用（防失控）
        resp = client.chat.completions.create(
            model="gpt-4o-mini", messages=messages, tools=tools,
        )
        msg = resp.choices[0].message
        if not msg.tool_calls:                            # 模型决定不调工具 → 最终回答
            return msg.content

        messages.append(msg)                              # 记下模型的「调用意图」
        for call in msg.tool_calls:                       # 可能一次调多个工具
            args = json.loads(call.function.arguments)    # 参数是 JSON 字符串
            fn = TOOLBOX[call.function.name]
            result = fn(**args)                           # ← 你的代码真正执行
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,                  # 结果与调用一一对应
                "content": json.dumps(result, ensure_ascii=False),
            })
        # 带着工具结果回到循环顶部：模型看到结果，决定继续调工具或给最终回答
    raise RuntimeError("工具调用轮数超限——可能陷入循环，检查工具描述或加终止条件")
```

```python
print(run_agent("北京今天多少度？适合穿外套吗？"))
# 模型：调 get_weather(city=北京) → 结果回填 → 最终回答「北京今天 24℃ 晴，早晚温差大建议带外套…」
print(run_agent("帮我查下 ORD-77001 到哪了，顺便看看北京下不下雨"))
# 两个工具都可能被调用——模型自己编排顺序
```

**安全的边界：工具白名单与参数校验**。模型生成的参数是「建议」不是「指令」——执行前程序必须把关：

```python
# 1. 工具白名单：TOOLBOX 里没有的名字直接拒绝（防止模型幻觉出不存在的工具）
def safe_execute(call) -> dict:
    name = call.function.name
    if name not in TOOLBOX:
        return {"error": f"工具 {name} 未注册"}
    args = json.loads(call.function.arguments)
    # 2. 参数校验：用 Pydantic 对每个工具的入参再验一遍（结构化输出篇的知识复用）
    try:
        return TOOLBOX[name](**args)
    except Exception as e:
        return {"error": str(e)}     # 错误也回填给模型——它能看懂并调整
```

错误回填的妙处：模型看到 `{error: 订单不存在}` 后会向用户澄清「没查到这个订单，请确认号码」而不是硬编造——**把工具的错误当对话的一部分，模型是很好的排障队友**。

**多轮对话与上下文管理**。FC 的 messages 会越来越长（每轮工具调用+结果都进历史），成本与延迟随之上升——基本的上下文管理策略：

```python
def trim_history(messages, keep_recent=12):
    """保留 system + 最近 N 条——工具调用的中间过程可以丢弃，只留结论"""
    system = [m for m in messages if m["role"] == "system"]
    rest = [m for m in messages if m["role"] != "system"]
    return system + rest[-keep_recent:]
# 下一篇（Agent）会把记忆与上下文管理展开
```

## 跟做主线：客服助手（双工具 + 安全执行）

把天气与订单两个工具组装成客服助手，完整走一遍「意图→执行→回答」：

```python
# assistant.py
SYSTEM = """你是电商客服助手。可用工具帮用户查天气和订单。
用户没给订单号时先追问；工具返回 error 时如实告知，不要编造。"""

def chat():
    messages = [{"role": "system", "content": SYSTEM}]
    while True:
        user = input("用户> ").strip()
        if user in ("exit", ""): break
        messages.append({"role": "user", "content": user})
        messages = trim_history(messages)
        reply = run_agent_loop(messages)          # 上文的执行循环
        print("助手>", reply)

chat()
```

```text
验收对话剧本（逐条验证）：
用户：北京多少度？            → 调 get_weather → 天气回答 ✓
用户：ORD-77001 到哪了？      → 调 query_order → 物流状态 ✓
用户：ORD-99999 呢？          → 工具返回 error → 助手如实说「没查到，请确认」✓（不编造）
用户：帮我查 ORD-77001，北京适合发货吗？→ 两个工具依次/并行调用 ✓
用户：1+1 等于几？            → 不调工具直接回答（无关问题不碰工具）✓
```

第 4、5 条验收最能看出 FC 的「智能」在不在：无关问题不碰工具 = 描述写得好；工具 error 如实转述 = 错误回填生效。

## 常见坑

1. **坑 1：让模型「执行」代码**。模型永远只输出意图，执行必须在你手里——任何「让模型直接跑 SQL/shell」的设计都要在中间加白名单+校验+只读账号（呼应 Linux 课的最小权限）。
2. **坑 2：工具描述太懒**。「查询天气」四个字的描述让模型不知道何时该用——description 写清「何时使用 + 参数从哪来」。
3. **坑 3：工具结果塞进 messages 后忘了 append 模型的 tool_calls 消息**。OpenAI API 要求 assistant 的调用意图与 tool 结果成对出现——顺序错了直接 400。
4. **坑 4：没有轮数上限**。模型陷入「调工具→结果不对→再调」的死循环烧钱——max rounds + 超限报错是标配。
5. **坑 5：把工具错误吞掉**。try-except 后返回空字符串——模型不知道失败，继续基于错误假设回答。错误要结构化回填。
6. **坑 6：参数 JSON 直接 **args 不校验**。模型给的参数可能类型错/多字段/注入尝试——Pydantic 校验 + 只读权限的工具实现双保险。

## 小练习

1. 跑通客服助手主线，完成六条验收剧本，记录每条的「是否调工具、调了哪个、最终回答」。
2. 加一个第三个工具 `create_ticket(title, priority)`（写操作）：实现参数校验（priority 枚举）+ 模拟入库，验证模型会正确生成参数——思考写操作工具比读操作多了哪些安全要求。
3. 错误回填实验：把 query_order 的实现改成随机失败 50%，观察助手如何应对失败（重试/澄清/告知）——对比「吞掉错误」版本的行为差异。
4. 上下文实验：连续对话 20 轮（每轮触发工具调用），打印 messages 长度与估算 token 数，然后接入 trim_history 对比成本变化。
5. 思考题：「模型出主意、程序动手」的分工里，哪些错误该归模型（选错工具/参数错）、哪些该归程序（没校验/权限过大）？为你的 FC 应用写一份「故障责任表」。

---
id: l-llm-structured
slug: llm-structured
title: 结构化输出：从自由文本到可用数据
difficulty: 3
estMinutes: 75
tags: [大模型, LLM, 工程化]
summary: JSON mode 与 Pydantic 校验的双重防线、提示词里「说清格式」的正确姿势、解析失败的重试策略——LLM 的输出要进程序，第一步是让它「像数据一样可靠」。
updated: 2026-11-29
resources:
  - id: r-openai-json
    title: OpenAI · Structured Outputs 文档
    url: https://platform.openai.com/docs/guides/structured-outputs
    type: doc
    difficulty: 2
    note: JSON Schema 约束输出的官方指南；国内各厂商 API 语法高度类似。
  - id: r-pydantic-docs
    title: Pydantic 官方文档
    url: https://docs.pydantic.dev/latest/
    type: doc
    difficulty: 2
    note: 输出校验的标准工具；《FastAPI 实战》课程学过的知识在这里复用。
---

> 一句话定义：给 LLM 的输出立规矩分两层——**API 层**（JSON mode/schema 约束保证「是合法 JSON 且字段齐全」）+ **应用层**（Pydantic 校验保证「字段值语义正确」）；两层防线 + 失败重试，输出才能进程序。

## 概念讲解

**为什么自由文本不可用**。让模型「从这段客服对话里提取订单号和情绪」：

```text
模型自由发挥的输出：
  "好的，这个对话中客户的订单号是 ORD-88123，他的情绪看起来比较激动，主要因为物流延迟……"
  → 程序没法读：字段位置不固定、格式每句话都不一样、没法直接入库

结构化输出：
  {"order_id": "ORD-88123", "sentiment": "angry", "topic": "物流延迟"}
  → 可以 json.loads、可以入数据库、可以路由给不同处理流程
```

**LLM 应用工程化的第一课**：把「聊天」变成「函数调用」——输入结构化（prompt 模板），输出结构化（JSON），中间的模型才是黑盒。自由文本只给人看，结构化数据才给程序用。

**第一层防线：API 的 schema 约束**。主流 LLM API 都支持「按 JSON Schema 约束输出」（各家叫法不同：JSON mode / structured outputs / response_format）：

```python
from openai import OpenAI
from pydantic import BaseModel

client = OpenAI()   # api_key 从环境变量读——呼应 Node 课的配置纪律

# 先用 Pydantic 声明你想要的形状
class Ticket(BaseModel):
    order_id: str
    sentiment: str        # 预期：positive/neutral/angry
    topic: str

completion = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": f"从下面的客服对话提取工单信息（情绪只能是 positive/neutral/angry）：\n{dialog}"}],
    response_format={"type": "json_object"},    # 最简约束：保证输出是合法 JSON
)
# 进阶（OpenAI structured outputs）：直接把 Pydantic 模型转 schema，字段级强约束
completion = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": f"提取工单信息：\n{dialog}"}],
    response_format=Ticket,
)
ticket = completion.choices[0].message.parsed   # 已经是 Ticket 实例
```

两层约束的区别要分清：**json_object 模式**只保证「是合法 JSON」（字段可能缺、值可能跑偏）；**schema 约束模式**在解码层强制「字段齐全、类型正确」。前者通用性好（多数厂商都支持），后者约束最强（支持面看厂商）。

**第二层防线：语义校验**。schema 保证「形状对」，保证不了「值对」——「情绪字段返回了 'angry'」合法，「返回了 'very mad'」也合法但不在你的枚举里：

```python
from pydantic import BaseModel, field_validator

class Ticket(BaseModel):
    order_id: str
    sentiment: str
    topic: str

    @field_validator('sentiment')
    @classmethod
    def check_sentiment(cls, v):
        if v not in ('positive', 'neutral', 'angry'):
            raise ValueError(f'sentiment 必须是三选一，收到：{v}')
        return v

    @field_validator('order_id')
    @classmethod
    def check_order(cls, v):
        if not v.startswith('ORD-'):
            raise ValueError(f'订单号格式不对：{v}')
        return v

# 校验失败 → ValidationError 带着明确原因 → 交给重试逻辑
```

**失败重试：错误信息喂回去**。模型解析失败时，把「错误原因」加进对话再试一次——这是 LLM 工程里最有效的自纠错模式：

```python
import json

def extract_ticket(dialog: str, max_retries: int = 2) -> Ticket:
    messages = [{"role": "user",
                 "content": f"从客服对话提取工单信息，输出 JSON：order_id/sentiment(positive|neutral|angry)/topic\n\n对话：\n{dialog}"}]
    for _ in range(max_retries + 1):
        resp = client.chat.completions.create(
            model="gpt-4o-mini", messages=messages,
            response_format={"type": "json_object"},
        )
        raw = resp.choices[0].message.content
        try:
            return Ticket.model_validate_json(raw)      # 形状+语义双校验
        except Exception as e:
            # 关键：把错误喂回对话，让模型看到自己的错
            messages.append({"role": "assistant", "content": raw})
            messages.append({"role": "user", "content": f"你的输出校验失败：{e}。请修正后重新输出完整 JSON。"})
    raise RuntimeError(f'重试 {max_retries} 次仍失败——降级处理（人工兜底）')
```

三次尝试仍然失败就**降级**（标记该条数据待人工处理）——LLM 应用的可靠性不是「永不失败」，而是「失败可观测、可兜底」。

**提示词里的格式纪律**。即使有 schema 约束，提示词本身也要把格式说清楚（约束+提示双保险）：

```python
SYSTEM_PROMPT = """你是工单提取器。只输出 JSON，不输出任何其他文字。
字段：
- order_id: 字符串，订单号（找不到填 null，不要编造）
- sentiment: 只能是 positive/neutral/angry 三者之一
- topic: 短语，客户的核心诉求（≤10 字）

示例输入：客服你好，我订单 ORD-77231 的快递三天没动，气死了
示例输出：{"order_id": "ORD-77231", "sentiment": "angry", "topic": "物流延迟"}"""
```

三条提示词纪律：**示例（few-shot）比描述管用**——一条示例顶十行说明；**枚举值显式列出**——「只能是 A/B/C」而不是「用户的情绪」；**null 处理说清**——「找不到填 null，不要编造」能显著减少幻觉字段。

## 跟做主线：客服对话批处理管道

```python
# batch_extract.py —— 100 条对话 → 100 条结构化工单 → CSV
import csv

SYSTEM_PROMPT = """你是工单提取器。只输出 JSON：
{"order_id": "ORD-xxxx 或 null", "sentiment": "positive|neutral|angry", "topic": "≤10字"}
找不到的填 null，不要编造。"""

def extract_all(dialogs: list[str]) -> list[dict]:
    rows, failures = [], []
    for i, dialog in enumerate(dialogs):
        try:
            t = extract_ticket(dialog)                  # 前文的「校验+重试」函数
            rows.append(t.model_dump())
        except RuntimeError:
            failures.append(i)                          # 降级：记录待人工处理的行
    print(f'成功 {len(rows)}，失败 {len(failures)}（索引：{failures[:10]}...）')
    return rows

# 用 10 条模拟对话跑通（真实场景接工单系统 API）
dialogs = [
    "客服你好！ORD-77001 两天就到了，给你们点赞",
    "ORD-77002 的商品有破损，我要退换",
    "你们这个系统也太慢了吧，ORD-77003 付款都卡了半小时，愤怒！",
    # ……（故意混入格式奇怪的对话，观察重试与降级）
]

rows = extract_all(dialogs)
with open('tickets.csv', 'w', newline='', encoding='utf-8') as f:
    w = csv.DictWriter(f, fieldnames=['order_id', 'sentiment', 'topic'])
    w.writeheader(); w.writerows(rows)

# 分析产出的分布（pandas 复习）
import pandas as pd
df = pd.DataFrame(rows)
print(df['sentiment'].value_counts())    # 情绪分布——这就是可入库、可分析的数据
```

验收点：CSV 里每行都是三个字段的结构化数据；故意制造一条「模型返回非 JSON」的对话验证重试链路；失败行进入人工兜底清单而不是静默丢失。

## 常见坑

1. **坑 1：信任输出直接 json.loads 入库**。没过校验的 JSON 可能缺字段/值跑偏/类型不对——Pydantic 校验是入库前的最后一道闸。
2. **坑 2：重试不带错误信息**。原样重发 prompt 大概率得到同样的错误——把 ValidationError 的具体原因喂回去，模型才知道改什么。
3. **坑 3：null 处理没说清**。没说明「找不到怎么办」时模型爱编造（幻觉订单号）——提示词显式「找不到填 null，不要编造」。
4. **坑 4：枚举校验放模型侧不放应用侧**。模型「记得」枚举约束，但概率上就是会偶尔跑偏——应用层校验兜底，别赌。
5. **坑 5：输出里有解释文字污染 JSON**。「好的，以下是提取结果：{...}」——提示词强调「只输出 JSON」+ 解析时容错（截取第一个 { 到最后一个 }）。
6. **坑 6：key 硬编码或提交进仓库**。API key 走环境变量（呼应 Node 课配置纪律），泄露 = 按条计费的钱包裸奔。
7. **坑 7：schema 里放「模型填不了」的字段**。让模型猜「数据库主键 id」「内部状态码」必出幻觉——schema 只声明模型真正知道的东西，系统字段由程序生成。

## 小练习

1. 跑通批处理主线：10 条对话 → CSV；观察情绪分布输出。
2. 重试链路实验：故意在提示词里要求一个不可能的格式（如 order_id 必须是纯数字但对话里是 ORD-xxx），观察重试是否成功、失败后是否正确降级。
3. 双层防线实验：只用 json_object 不做 Pydantic 校验跑 50 条对话，统计「形状对但值跑偏」的比例——用数据证明第二层防线的必要性。
4. 设计一个「简历解析器」：从一段简历文本提取（姓名/最高学历/工作年限/技能列表），写出 Pydantic 模型、校验器与提示词，跑通 3 条样例。
5. 思考题：为什么说「schema 约束 + Pydantic 校验」是「形状保证」与「语义保证」两层？举一个形状对但语义错的输出例子，说明为什么只靠 API 约束不够。

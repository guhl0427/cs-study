---
id: l-llm-rag-adv
slug: llm-rag-adv
title: RAG 进阶：分块、检索与重排
difficulty: 3
estMinutes: 85
tags: [大模型, RAG, 向量检索]
summary: 在 AI 入门课 RAG 概念之上深入三段工程：分块策略（chunk size 与重叠）、向量检索的索引与相似度、重排与引用——用「课程问答机器人」把每段代码跑通。
updated: 2026-11-29
resources:
  - id: r-openai-emb
    title: OpenAI · Embeddings 指南
    url: https://platform.openai.com/docs/guides/embeddings
    type: doc
    difficulty: 2
    note: 向量模型的调用与相似度计算官方指南。
  - id: r-chroma-docs
    title: Chroma（轻量向量数据库）文档
    url: https://docs.trychroma.com/
    type: doc
    difficulty: 2
    note: 本篇用的本地向量库——pip install 即用，适合学习与原型。
---

> 一句话定义：RAG 的效果 = **分块**（信息切得对不对）× **检索**（找得全不全）× **重排**（排得准不准）× **生成**（答得老实不老实）——四段各自可测、可优化，全是工程问题而非玄学。

## 概念讲解

**回顾 RAG 骨架**（AI 入门课讲过概念，本篇给工程细节）：

```text
离线索引：文档 → 分块 → embedding → 存入向量库
在线检索：用户问题 → embedding → 相似度搜索 TopK → （重排）→ 拼进 prompt → 模型回答
```

**分块：信息单元的切割艺术**。chunk 太大 → 检索到的块里一半是噪声、token 预算浪费；chunk 太小 → 上下文断裂、答案不完整。策略从朴素到精细：

```python
# 策略 1：固定长度 + 重叠（baseline）
def chunk_fixed(text: str, size: int = 500, overlap: int = 50) -> list[str]:
    chunks = []
    for i in range(0, len(text), size - overlap):
        chunks.append(text[i:i + size])
    return chunks
# 重叠的作用：防止关键句子正好被切断在边界上

# 策略 2：按结构切（优先！Markdown/代码天然有边界）
def chunk_by_heading(md_text: str) -> list[str]:
    # 按 ## 标题切：每个小节一个块，天然语义完整
    import re
    return [b for b in re.split(r'\n(?=## )', md_text) if b.strip()]

# 策略 3：结构切完还超长 → 段内再按段落二切（层级切分）
#   「先按标题 → 超长小节内按段落 → 超长段落按句子」递归收缩
```

选择逻辑：**有结构用结构，没结构退回固定+重叠**。中文技术文档（如本平台的课程）按标题切效果远好于固定长度——每篇知识点的每个小节就是一个天然 chunk。

**向量检索：embedding 与相似度**。文本 → 向量（高维空间里的点），语义相近 = 距离近：

```python
import chromadb
from openai import OpenAI

client = OpenAI()
chroma = chromadb.Client()
collection = chroma.create_collection("course_qa")

def embed(texts: list[str]) -> list[list[float]]:
    resp = client.embeddings.create(model="text-embedding-3-small", input=texts)
    return [d.embedding for d in resp.data]

# 索引（离线）：课程小节入库
sections = chunk_by_heading(open('lesson-git.md', encoding='utf-8').read())
collection.add(
    ids=[f'sec-{i}' for i in range(len(sections))],
    documents=sections,
    embeddings=embed(sections),
    metadatas=[{"lesson": "git-basics", "section": s[:30]} for s in sections],
)

# 检索（在线）：TopK 最近邻
def retrieve(query: str, k: int = 5):
    q_vec = embed([query])[0]
    res = collection.query(query_embeddings=[q_vec], n_results=k)
    return res['documents'][0], res['distances'][0], res['metadatas'][0]

docs, dists, metas = retrieve("怎么撤销已经 push 的提交？")
for d, dist in zip(docs, dists):
    print(f'距离 {dist:.3f} | {d[:60]}...')
# 距离越小越相似（余弦距离）；观察 TopK 的排序是否符合直觉
```

TopK 的 k 是一个被低估的参数：k 太小漏证据，k 太大噪声挤占上下文。经验：k=5~8 起步，配合下面的重排。

**重排：粗筛之后精排**。向量检索是「语义粗筛」（快但糙）——重排模型（cross-encoder）把 query 与每个候选「逐对细读」打分，精度高但慢（所以只对 TopK 的 5~20 个做）：

```text
两阶段检索的标准架构：
  向量召回（快，从 10 万块里捞 20 块）
    → 重排精读（慢而准，20 块里挑 5 块进 prompt）
精排模型：bge-reranker / Cohere rerank（API）；本篇用「分数阈值过滤 + 关键词加权」演示原理
```

```python
def rerank(query: str, docs: list[str], top_n: int = 3) -> list[str]:
    """轻量重排演示：关键词命中率 + 向量距离综合（真实项目换 cross-encoder）"""
    keywords = [w for w in query.split() if len(w) >= 2]
    def score(doc: str, vec_dist: float) -> float:
        hit = sum(1 for kw in keywords if kw in doc)
        return hit - vec_dist          # 命中多、距离小 → 分高
    paired = sorted(zip(docs, dists), key=lambda p: -score(p[0], p[1]))
    return [d for d, _ in paired[:top_n]]
```

**元数据过滤：检索的第一道筛**。纯向量检索对所有文档一视同仁——但很多问题天然带「范围」属性（只查某门课、只查最近半年）。向量库的 metadata 过滤把范围约束下推到检索层：

```python
# 入库时 metadata 就要带「可过滤维度」
collection.add(
    ids=[...], documents=sections,
    embeddings=embed(sections),
    metadatas=[{"course": "git-basics", "chapter": "撤销救急", "updated": "2026-11-22"}
               for s in sections],
)

# 检索时带 where 过滤：先在满足条件的子集里做向量搜索
res = collection.query(
    query_embeddings=[embed([query])[0]],
    n_results=5,
    where={"course": "git-basics"},        # 只搜 Git 课——其他课程的高相似块被排除
)
# 工程价值：跨课程问题（"Git 和分支的概念差异"）不加过滤；
# 定向问题（客服机器人查特定产品文档）必须过滤——否则检索预算被无关文档稀释
```

过滤维度的设计原则与缓存键同源：**提前想清楚业务上会「按什么切片」**（课程/章节/时间/文档类型），入库时就把这些写进 metadata——事后补维度要重嵌入全库。

**混合检索：向量 + 关键词**。向量检索擅长语义（"怎么撤销推送" 命中 revert 小节），关键词检索擅长专有名词（"rebase" 精确命中）——两者互补：

```text
混合方案（概念版）：
  向量召回 Top20 + BM25/关键词召回 Top20 → 合并去重 → 重排取 Top5
  （Chroma 之外，专业方案：Elasticsearch 混合查询、Qdrant 的 sparse-dense 双索引）
工程判断：文档量 < 1 万、术语密度高（技术文档/法规）时关键词通道收益明显；
         纯自然语言语料（闲聊记录）向量单通道就够——先测 Recall 再决定上混合
```

**生成段：引用与防幻觉**。最后一段是「老实回答」——把检索内容明确标注来源、指令「只用给定材料」：

```python
def answer(query: str) -> str:
    docs, dists, metas = retrieve(query, k=8)
    refined = rerank(query, docs, top_n=3)
    context = "\n\n".join(f'[{i+1}] {d}' for i, d in enumerate(refined))
    prompt = f"""回答用户问题。规则：
1. 只依据下面的参考资料回答，不要编造
2. 引用的句子后标注来源编号，如 [1]
3. 资料不足以回答时，明确说「资料中没有提到」，不要猜

参考资料：
{context}

问题：{query}"""
    resp = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.2,     # 事实型问答调低温度，减少发挥
    )
    return resp.choices[0].message.content

print(answer("怎么撤销已经 push 的提交？"))
# 预期：引用 [1]（git undo 小节）回答 revert 的用法——答案带出处可回查
```

**RAG 评估：不测就不知道哪段拖后腿**。四段各自可测——检索段的两个黄金指标：

```python
# 检索质量评估：准备 20 条「问题 → 应命中的文档 id」测试集
gold = {"怎么撤销已 push 的提交": "sec-12", "分支是什么": "sec-5", ...}
hits = sum(1 for q, doc_id in gold.items()
           if doc_id in [m['id'] for m in retrieve(q, k=5)[2]])
print(f'Recall@5: {hits}/{len(gold)}')      # 召回率——检索段的核心指标

# 端到端评估：人工/LLM 给答案打分（忠实性：答案是否真的来自资料）
# 简化版：检索命中且答案含引用编号 → 视为合格
```

诊断路径：**Recall@5 低 → 分块/embedding 有问题**（回去调分块策略或换 embedding 模型）；**Recall 高但答案烂 → 生成段问题**（prompt/引用指令）；**检索到但排不到前面 → 重排问题**。分段归因和性能篇的 LCP 四段归因是同一个方法论。

## 常见坑

1. **坑 1：固定长度硬切**。句子被拦腰截断、语义断裂——结构化文档优先按标题/段落切，重叠只是兜底。
2. **坑 2：只测端到端不测检索段**。「答案不准」可能是检索没找到（Recall 低）也可能是模型没用好——分段评估才能定位责任段。
3. **坑 3：metadata 丢了**。chunk 不带来源（哪篇文档哪一节）——引用没法回查、审计没法做。入库时 metadata 与文档同样重要。
4. **坑 4：把整库塞进 prompt**。「检索到什么全塞进去」token 爆炸且噪声淹没关键证据——TopK + 重排控制上下文预算。
5. **坑 5：temperature 默认 1.0 跑事实问答**。随机性太高导致发挥编造——事实型问答 temperature 0~0.3。
6. **坑 6：文档更新了向量库不更新**。索引是快照——建立「文档变更 → 重嵌入」的管线，否则用户问到旧版本内容。

## 小练习

1. 跑通课程问答机器人主线（用本平台的任一课程 md 文件做语料）；准备 10 条测试问题，统计 Recall@5。
2. 分块对比实验：同一文档分别用「固定 500 字」「按标题切」「按标题+段落两级切」三种分块建索引，对比 10 条测试问题的 Recall@5——用数据选出最优策略。
3. 重排实验：关闭/开启 rerank 各跑一遍，对比「正确文档是否进 Top3」的比例；再把 TopK 从 8 调到 3 观察召回与噪声的权衡。
4. 防幻觉实验：问一个语料里没有的问题（「Git 是谁发明的？」），观察模型是否老实回答「资料中没有提到」——调整 prompt 直到稳定。
5. 思考题：RAG 与「直接把全部文档塞给长上下文模型」的权衡是什么？从 token 成本、检索精度、可引用性三个维度比较，写出你选 RAG 的场景判断。

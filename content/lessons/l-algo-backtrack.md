---
id: l-algo-backtrack
slug: algo-backtrack
title: 回溯与剪枝：穷举的艺术
difficulty: 3
estMinutes: 85
tags: [算法, 回溯, LeetCode]
summary: 回溯 = 有组织的 DFS 穷举——「路径/选择列表/结束条件」三要素、排列/组合/子集三大模板、N 皇后（LC 51）的列/对角线剪枝；把「害怕穷举」变成「掌控穷举」。
updated: 2026-11-29
resources:
  - id: r-lc-backtrack
    title: LeetCode · 回溯标签
    url: https://leetcode.cn/tag/backtracking/
    type: tool
    difficulty: 3
    note: 本篇真题的提交环境。
  - id: r-oiwiki-backtrack
    title: OI Wiki · 递归与搜索
    url: https://oi-wiki.org/search/dfs/
    type: doc
    difficulty: 3
    note: DFS/剪枝的系统讲解，本篇剪枝思想的延伸。
---

> 一句话定义：回溯 = 「走一条路，走不通就退回来换条路」的系统性穷举——决策树上做 DFS，**路径**是已做的选择、**选择列表**是当前可选项、**结束条件**是叶子上收割答案；模板只有一套，排列/组合/子集的差异全在选择列表的收缩方式。

## 概念讲解

**决策树：回溯的世界观**。全排列（LeetCode 46）的决策树长这样——回溯就是在这棵树上做深度优先遍历：

```text
                     []                      ← 根：什么都没选
        ┌─────────┼─────────┐
       [1]        [2]        [3]            ← 第一层决策：第一个位置放谁
      ┌─┴─┐      ┌─┴─┐      ┌─┴─┐
    [1,2] [1,3] [2,1] [2,3] [3,1] [3,2]     ← 第二层：剩下的里选
      │     │     │     │     │     │
   [1,2,3][1,3,2][2,1,3][2,3,1][3,1,2][3,2,1]  ← 叶子：路径全满，收割
   叶子数 = 3! = 6 —— 全部排列
```

回溯三要素对应树上的三个角色：**路径**（从根到当前节点的选择序列）、**选择列表**（当前节点的分支——还没用过的元素）、**结束条件**（到达叶子时把路径收进结果集）：

```python
def permute(nums):                             # LC 46 全排列
    res, path = [], []
    used = [False] * len(nums)

    def backtrack():
        if len(path) == len(nums):             # 结束条件：路径长度已满（叶子）
            res.append(path[:])                # ⚠️ 拷贝！不是 res.append(path)
            return
        for i, x in enumerate(nums):           # 遍历选择列表
            if used[i]: continue               # 跳过已用的
            path.append(x); used[i] = True     # 做选择（进入子节点）
            backtrack()                        # 递归下一层
            path.pop(); used[i] = False        # 撤销选择（回溯！返回父节点）

    backtrack()
    return res
```

「做选择 → 递归 → 撤销选择」三连是回溯的心跳——**递归返回后必须恢复现场**（pop + used 复位），否则同一层的下一个分支会看到脏路径。`path[:]` 拷贝是 Python 版最著名的坑：append 引用会让所有结果指向同一个 list。

**三大模板的差异：选择列表怎么变**。排列/组合/子集共用一套心跳，差异在选择列表的收缩：

```python
# 组合（LC 77：C(n,k)）—— start 参数：只能往后选，防重复组合
def combine(n, k):
    res, path = [], []
    def backtrack(start):
        if len(path) == k:
            res.append(path[:]); return
        for i in range(start, n + 1):          # 从 start 开始 → 无序组合
            path.append(i); backtrack(i + 1); path.pop()
    backtrack(1)
    return res

# 子集（LC 78）—— 每个节点都是答案（不是只有叶子！）
def subsets(nums):
    res, path = [], []
    def backtrack(start):
        res.append(path[:])                    # 每个节点收进结果
        for i in range(start, len(nums)):
            path.append(nums[i]); backtrack(i + 1); path.pop()
    backtrack(0)
    return res
```

```text
三模板对照表：
        选择列表起点        收割时机           数量级
排列    全体（used 过滤）   叶子               n!
组合    start 之后的       叶子               C(n,k)
子集    start 之后的       每个节点           2^n
记忆锚点：「能否重复」用 used，「防顺序重复」用 start，「都在树上看」是子集
```

**剪枝：穷举的艺术在于少走**。全排列的指数级开销在 n 大时不可接受——剪枝在进入分支前预判「这条子树不可能有解」，整棵砍掉。N 皇后（LeetCode 51）是剪枝的集中营：

```python
def solve_n_queens(n):                         # LC 51
    res = []
    cols, diag1, diag2 = set(), set(), set()   # 列 / 主对角线(r-c) / 副对角线(r+c)
    board = []

    def backtrack(row):
        if row == n:                           # n 行都放好了 → 一个解
            res.append(["." * c + "Q" + "." * (n - 1 - c) for c in board])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue                       # 剪枝：列冲突/两条对角线冲突
            # 同一格的冲突标记：r-c 恒定的所有格共享一条主对角线（同斜线互斥）
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            board.append(col)
            backtrack(row + 1)
            cols.discard(col); diag1.discard(row - col); diag2.discard(row + col)
            board.pop()

    backtrack(0)
    return res

len(solve_n_queens(8))                         # → 92（八皇后共 92 解）
```

三层剪枝把暴力 O(n^n) 压到可接受范围（八皇后 92 解只探 ~2000 个节点）。剪枝的两条通用手法：

```text
1. 冲突剪枝（可行性）：当前选择与已有选择冲突 → 整个子树不可能 → skip
   （N 皇后列/对角线集合、数独的行列宫检查）
2. 边界剪枝（最优性）：当前路径就算走完也劣于已知最优 → 提前放弃
   （组合数总和问题：剩余元素全选也凑不齐 → return；配合排序的「排序后剪枝」更猛）
```

**回溯 vs DP 的分野**。两个都「穷举」，何时用谁？——回溯**枚举每个方案本身**（要输出全部排列/棋盘）；DP **只算指标值**（最优值/方案数），用「最优子结构」跳过大量子树。要「所有解」回溯，要「最优值/计数」DP——LC 22 括号生成（要所有解）回溯，LC 70 爬楼梯（只要计数）DP。

**回溯题的难度阶梯**。掌握模板后的刷题顺序——每级只加一个新考点：

```text
第 1 级（模板直用）：LC 46 全排列 / LC 78 子集 / LC 77 组合
第 2 级（+条件剪枝）：LC 39 组合总和（可重复选 → backtrack(i) 不 +1）
                     LC 22 括号生成（选择列表动态：左括号没用完/右括号多于左）
第 3 级（+同层去重）：LC 90 子集 II / LC 47 全排列 II（排序 + i>start 判断）
第 4 级（+棋盘剪枝）：LC 51 N 皇后 / LC 37 数独（行列宫三组约束）
第 5 级（+状态压缩/复杂剪枝）：竞赛向，面试很少——知道存在即可
每级练完回看：新增考点改的是三要素里的哪一个？（选择列表的构造方式）
```

## 跟做主线：三模板一剪枝 + 去重进阶

```text
✅ LC 46 全排列    —— 三连心跳写一遍；再写「无 used 的交换法」变体（原地）
✅ LC 77 组合      —— 加剪枝：if len(path) + (n - i + 1) < k: break
                       （剩余不够凑满 k → 后面全砍，经典边界剪枝）
✅ LC 78 子集      —— 对比「每节点收割」与「叶子收割」的输出差异
✅ LC 51 N 皇后    —— 手算 n=4 的剪枝轨迹（第一行 Q 在 (0,0) 时哪些格被排除）

去重进阶（LC 90 子集 II：输入含重复元素）：
  关键：排序 + 「同层跳过重复」
  if i > start and nums[i] == nums[i-1]: continue
  # 同一层（同一 start）里相同的值只走第一个分支——树同层去重，树间不去
  # 手算 nums=[1,2,2] 的决策树，数一数去重前后叶子数（8 → 6）
```

```python
# 手算验证：决策树可视化（n=3 全排列的实际遍历顺序）
def trace_permute(nums):
    path, used, order = [], [False]*len(nums), []
    def bt():
        if len(path) == len(nums):
            order.append(''.join(map(str, path))); return
        for i, x in enumerate(nums):
            if used[i]: continue
            path.append(x); used[i] = True
            bt()
            path.pop(); used[i] = False
    bt()
    return order
print(trace_permute([1, 2, 3]))
# ['123', '132', '213', '231', '312', '321']
# ← 这就是决策树的「深度优先」遍历序——对照上文树形图逐条核对
```

## 常见坑

1. **坑 1：res.append(path) 不拷贝**。path 后续被 pop 清空，res 里全是空列表——Python 引用语义的经典事故，永远 `path[:]` 或 `list(path)`。
2. **坑 2：忘了撤销选择**。递归返回后没有 pop/used 复位——同层下一分支继承脏状态，结果重复或丢失。「做了什么就撤销什么」逐行对称检查。
3. **坑 3：排列套了 start / 组合用了 used**。两个机制混用导致漏解或重复——对照三模板表：排列全选+used、组合子集用 start。
4. **坑 4：子集只在叶子收割**。子集的每个节点（含根）都是合法答案——只在叶子收会漏掉全部中间前缀。
5. **坑 5：去重剪枝条件写错**。`nums[i]==nums[i-1]` 就 continue 会把「不同层」的合法重复也砍掉——必须带 `i > start`（同层去重的准确语义）。
6. **坑 6：N 皇后标记用 row 判断冲突**。对角线冲突与 row 无关——(r-c) 与 (r+c) 是斜线的身份，col/r 单独判断都漏，三个集合缺一不可。

## 小练习

1. 提交四道主线真题；LC 46 的决策树手画一遍（3 层），标注路径/选择列表/结束条件三个要素的位置。
2. 交换法变体：用「原地交换」实现全排列（无 used 数组），对比两种实现的性能与可读性，写出取舍结论。
3. 剪枝对比实验：LC 77 分别用「无剪枝」「边界剪枝（排序后）」提交，记录执行用时分布（beat 百分比）——量化剪枝收益。
4. 完成 LC 90（子集 II 去重），手算 [1,2,2] 的去重前后叶子数，并用「同层去重」的条件逐行解释代码。
5. 思考题：LC 22 括号生成（回溯）与 LC 70 爬楼梯（DP）都是穷举思想的产物——从「要方案本身还是只要指标」出发，写出你判断「回溯还是 DP」的三步检查流程。

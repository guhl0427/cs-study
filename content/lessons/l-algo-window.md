---
id: l-algo-window
slug: algo-window
title: 双指针与滑动窗口：原地与线性
difficulty: 3
estMinutes: 80
tags: [算法, 双指针, LeetCode]
summary: 对撞指针、快慢指针、原地交换与滑动窗口三族——有序数组的两数之和（LC 167）、移动零（LC 283）、无重复最长子串（LC 3）、最小覆盖子串（LC 76），四题各占一族的门面。
updated: 2026-11-29
resources:
  - id: r-lc-two-pointer
    title: LeetCode · 双指针标签
    url: https://leetcode.cn/tag/two-pointers/
    type: tool
    difficulty: 2
    note: 本篇真题的提交环境；标签页按热度刷。
  - id: r-lc-sliding
    title: LeetCode · 滑动窗口专题（题单）
    url: https://leetcode.cn/tag/sliding-window/
    type: tool
    difficulty: 3
    note: 滑动窗口标签页；进阶题 LC 438/567 是本篇的延伸练习。
---

> 一句话定义：双指针用「两个下标协同移动」把 O(n²) 的枚举压成 O(n)——四族套路各有适用前提：**对撞**（有序/回文）、**快慢**（原地分区/环检测）、**滑动窗口**（连续子串满足约束）、**同向原地**（读写分离）——识别「该用哪族」是解题的第一步。

## 概念讲解

**族谱先行：四族双指针各管什么**。先看地图再进题，避免「知道双指针却不知道从哪下手」：

```text
对撞指针：    left 从头 →← 尾从尾 left       前提：有序（或有对称性质）
              用途：有序两数之和、回文判断、接雨水
快慢指针：    slow/fast 同起点不同速          用途：原地分区、链表中点、环检测
同向读写：    read/write 双下标原地搬运        用途：移动零、去重、原地压缩
滑动窗口：    [left..right] 连续窗口伸缩       前提：连续子串/子数组 + 单调性
              用途：最长/最短满足约束的窗口
```

**对撞指针：有序性是前提**。有序数组两数之和（LeetCode 167）——暴力两两枚举 O(n²)，有序性让它降到 O(n)：

```python
def two_sum_sorted(numbers, target):           # LC 167
    left, right = 0, len(numbers) - 1
    while left < right:
        s = numbers[left] + numbers[right]
        if s == target:
            return [left + 1, right + 1]
        if s < target:
            left += 1                          # 和太小 → 左指针只能右移（有序！）
        else:
            right -= 1                         # 和太大 → 右指针左移
# 正确性直觉：每次移动都「安全排除」了一个不可能的组合
#   s < target ⇒ numbers[left] 与任何更小的 right 配对都更小 → left 出局
```

正确性论证值得背下来——**每步移动排除一行候选**，n 步排除完毕且不漏解。这就是双指针「贪心地缩小搜索空间」的本质。注意前提：无序数组不能用对撞（排除逻辑失效）——先排序（O(n log n)）再用对撞依然优于 O(n²)。

**同向读写：原地操作的通用骨架**。移动零（LeetCode 283：把所有 0 移到末尾，保持非零相对顺序，原地）——「读写指针」分工：

```python
def move_zeroes(nums):                         # LC 283
    write = 0                                  # write：下一个非零数该放的位置
    for read in range(len(nums)):              # read：扫描指针
        if nums[read] != 0:
            nums[write] = nums[read]
            write += 1
    for i in range(write, len(nums)):
        nums[i] = 0                            # 剩余位置补零
# write 左侧全是非零（已处理区），read-write 距离 = 已跳过的 0 的数量

# 变体：交换版（非零元素更少时交换次数更少）
def move_zeroes_swap(nums):
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
```

读写分离是原地算法的万能模板——数组去重（LC 26）、移除元素（LC 27）、字符串压缩全是同款骨架：**read 负责「看」，write 负责「放」，write 永远 ≤ read**。

**滑动窗口：伸缩两步曲**。无重复字符的最长子串（LeetCode 3）——「连续子串 + 约束（无重复）」是滑动窗口的教科书场景：

```python
def length_of_longest_substring(s: str) -> int:   # LC 3
    seen = set()
    left = ans = 0
    for right, ch in enumerate(s):               # right 主动扩张（吸收元素）
        while ch in seen:                        # 约束被破坏 → left 被动收缩
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        ans = max(ans, right - left + 1)         # 窗口合法 → 更新答案
    return ans

length_of_longest_substring("abcabcbb")          # → 3（"abc"）
```

窗口两步曲的心法：**right 负责扩张（纳入新元素），约束被破坏时 left 负责收缩（恢复合法）**——left 从不回退，所以每个元素最多进出一各一次，整体 O(n)。为什么 left 不回退也是对的？因为「更长的窗口」一定包含「更短的旧窗口」——旧窗口都不满足的话长窗口更不满足（单调性），回退是浪费时间。

**最小覆盖子串：窗口的「需求记账」**。LeetCode 76（s 中包含 t 全部字符的最短子串）比 LC 3 更难一层——窗口需要记录「每个字符缺多少」：

```python
from collections import Counter

def min_window(s: str, t: str) -> str:         # LC 76
    need = Counter(t)                          # 需求账本：t 中每个字符要几个
    missing = len(t)                           # 还缺多少个字符（总账）
    left = start = 0
    best = float('inf')
    for right, ch in enumerate(s):
        if need[ch] > 0:                       # 这个字符是「正缺的」
            missing -= 1
        need[ch] -= 1                          # 可能变负（窗口里该字符超额）
        while missing == 0:                    # 窗口已覆盖全部需求 → 收缩找更短
            if right - left + 1 < best:
                best, start = right - left + 1, left
            need[s[left]] += 1                 # 移出左端字符
            if need[s[left]] > 0:              # 移出的字符变成「又缺了」→ 无法再缩
                missing += 1
            left += 1
    return s[start:start + best] if best != float('inf') else ""

min_window("ADOBECODEBANC", "ABC")              # → "BANC"
```

missing 总账 + need 明细账的设计让「窗口是否满足约束」的判断降到 O(1)——**把约束状态做成可增量维护的计数器**是滑动窗口进阶题的通用手法（LC 438 找异位词、LC 567 排列子串同款）。

## 跟做主线：四族各刷一题 + 识别训练

```text
✅ LC 167 两数之和 II（对撞）—— 先写暴力 O(n²)，再写对撞，对比提交耗时
✅ LC 283 移动零（同向读写）—— 两个版本（覆盖/交换）都写，讲清各自适用场景
✅ LC 3   无重复最长子串（窗口）—— 先自己写，卡住再看上文
✅ LC 76  最小覆盖子串（窗口进阶）—— 手算 "ADOBECODEBANC" 的窗口移动轨迹表

识别训练（看题面 30 秒内答出该用哪族，写出理由）：
a) 盛最多水的容器（LC 11）—— 对撞（面积 = min(h)×宽，短的指针移动才可能更优）
b) 删除有序数组重复项（LC 26）—— 同向读写
c) 找到字符串中所有字母异位词（LC 438）—— 定长窗口（计数器增量维护）
d) 快乐数（LC 202）—— 快慢指针判环（有趣变体：数值链的环检测）
```

手算作业（LC 76 的窗口轨迹表，提交前完成）：

```text
s = A D O B E C O D E B A N C, t = ABC
step: right → 窗口 [left..right] → missing → 是否收缩 → best
  r=0 (A)  [A]         missing=2  不缩
  r=2 (O)  [A D O]     missing=2
  r=5 (C)  [A..C]      missing=0  缩 → 左端 A 移出又缺 → 停  best=6
  r=10 (A) [B A] 前窗… missing=0  缩 → best=6→…→ "BANC"(4)
  （全表约 13 行——手算一遍后 min_window 的逻辑就不可能看错）
```

**窗口题的调试三板斧**。滑动窗口代码短、状态多（left/right/计数器/答案），一旦写错很难「目测」——三板斧按序使用：

```python
# 1. 打印窗口轨迹：每步把 [left..right] 与状态打出来
def debug_window(s):
    seen, left = set(), 0
    for right, ch in enumerate(s):
        while ch in seen:
            seen.remove(s[left]); left += 1
        seen.add(ch)
        print(f'r={right} ch={ch} window=[{left}..{right}] "{s[left:right+1]}" len={right-left+1}')
    # 输出逐行对照手算轨迹表——错在第几步一目了然

# 2. 边界用例专测：
#    全同字符 "aaaa" / 全异字符 "abc" / 单字符 "a" / 空串 "" / 重复模式 "abab"
#    ——窗口题的 bug 几乎全在边界（left 越过 right、空窗口更新答案）

# 3. 答案更新时机验证：把 ans = max(...) 移动位置看结果变化
#    「收缩后更新」vs「收缩前更新」——找最长该在合法态更新，位置错了答案会小
```

窗口题与 DP 的调试哲学相同：**小规模手算 + 打印中间态对照**——手感建立后再上大规模。

## 常见坑

1. **坑 1：无序数组用对撞**。排除逻辑依赖有序性——无序先排序，或改用哈希（LC 1 两数之和的正解是哈希不是双指针）。
2. **坑 2：窗口收缩条件写错方向**。LC 3 里「重复时收缩」、LC 76 里「满足时收缩找更短」——收缩方向由「找最长还是最短」决定：找最长 = 破坏才缩，找最短 = 满足就缩。
3. **坑 3：答案更新时机错位**。更新 ans 要在窗口「合法」的时刻（收缩完/扩张完的合法态），不是每步都 max——窗口非法时记录的长度没有意义。
4. **坑 4：need 计数器变负数没处理**。窗口超额字符 need 变负是设计的一部分（移出时 +1 回正），当成 bug 去 if 拦截反而破坏逻辑——理解「负数 = 超额」再写。
5. **坑 5：交换版读写指针混淆**。move_zeroes_swap 里 read 与 write 交换后 read 不前进会死循环——交换骨架的指针推进规则与覆盖版不同，逐行核对。
6. **坑 6：只记模板不懂单调性前提**。滑动窗口的正确性依赖「窗口性质随扩张单调变坏、随收缩单调变好」——性质不单调的题（如带负数的最大和窗口）套模板必错，得换前缀和。
7. **坑 7：计数器按固定字符集开数组**。Unicode/大小写混合时按 ASCII 下标会越界——用 Counter/Map 最稳，字符集明确且性能敏感时才用数组。

## 小练习

1. 提交四道主线真题；LC 76 完成手算轨迹表后再提交。
2. 暴力对照实验：LC 3 用暴力 O(n²)（每个起点独立扫描）与滑动窗口各提交一次，记录两者耗时差距。
3. 识别训练完成 a~d 四题（每题先 30 秒答「哪族 + 理由」再动手），a 的对撞正确性论证写出来。
4. 定长窗口变体：实现 LC 438（找 s 中所有 p 的异位词起点）——与 LC 76 对比「定长窗口」与「伸缩窗口」的骨架差异。
5. 思考题：滑动窗口的正确性依赖「单调性」，对撞指针依赖「有序性」——总结「每族双指针成立的前提条件」，写出一条「判断这道题能不能用双指针」的检查清单。
6. 调试实践：写「最小覆盖子串」时故意把收缩条件写反（找最短却用「破坏才缩」），用 debug_window 轨迹输出定位错误——体验「打印中间态」的定位效率。

---
id: l-ml-eval
slug: ml-eval
title: 评估的正确姿势：accuracy 会骗人
difficulty: 3
estMinutes: 80
tags: [机器学习, 模型评估]
summary: 混淆矩阵四格、精确率/召回率的业务翻译、类别不平衡下的陷阱、交叉验证与阈值选择——「模型好不好」必须先回答「对什么好」。
updated: 2026-11-29
resources:
  - id: r-sklearn-eval
    title: scikit-learn · 模型评估官方文档
    url: https://scikit-learn.org/stable/modules/model_evaluation.html
    type: doc
    difficulty: 3
    note: 全部指标的权威定义与实现，本篇指标的字典页。
  - id: r-kaggle-eval
    title: Kaggle · 模型评估微课
    url: https://www.kaggle.com/learn/intro-to-machine-learning
    type: video
    difficulty: 2
    note: 交叉验证与指标选择的交互练习。
---

> 一句话定义：**accuracy 在类别不平衡时会骗人**（99% 负样本的 fraud 检测里「全预测不欺诈」就有 99% 准确率但毫无价值）——正确姿势是混淆矩阵 + 按业务选指标（精确率/召回率/F1/AUC）+ 交叉验证给出稳定估计 + 按业务代价选阈值。

## 概念讲解

**从混淆矩阵出发**。二分类的全部指标都从 2×2 四格里算出来：

```text
                    预测正        预测负
  实际正(TP+FN)      TP 真阳性     FN 假阴性（漏报）
  实际负(TP+TN)      FP 假阳性     TN 真阴性（误报）

  精确率 Precision = TP/(TP+FP)   「预测为正的里面，真的正占多少」——误报的代价
  召回率 Recall    = TP/(TP+FN)   「实际为正的里面，抓到了多少」——漏报的代价
  F1 = 2×P×R/(P+R)                两者的调和平均——单数字平衡版
  Accuracy = (TP+TN)/全部          只有类别均衡时才有意义
```

**按业务代价选指标**——这是评估的核心思维，不同场景偏科不同：

```text
垃圾邮件识别 → 偏精确率：误报（好邮件进垃圾箱）代价高，漏一封垃圾无妨
癌症筛查     → 偏召回率：漏报（病人没查出来）代价致命，误报只是多做一次检查
风控/欺诈    → 召回优先但看业务预算：抓多了人工审核成本爆炸——看精确率@召回率
推荐系统     → 看具体口径：Precision@K（推荐 K 个里用户真点的比例）
```

判断方法一句话：**问「漏报和误报哪个更疼」**，疼的那边对应「率」降不得。

**类别不平衡的陷阱与解法**。1% 欺诈率的数据集：模型预测「全部不欺诈」→ accuracy 99%：

```python
from sklearn.metrics import (classification_report, confusion_matrix,
                             precision_recall_curve, roc_auc_score, average_precision_score)

y_true = np.array([0]*9900 + [1]*100)
y_pred = np.zeros(10000)                 # 全预测负类
from sklearn.metrics import accuracy_score
print(accuracy_score(y_true, y_pred))    # 0.99 —— 骗人的高分！

# 正确姿势 1：看少数类指标（classification_report 的 1 行）
print(classification_report(y_true, np.array([0]*9800 + [1]*200)))
#  precision   recall  f1-score   support
#    0.00      0.00      0.00     100    ← 少数类全崩——报告立刻现形

# 正确姿势 2：不平衡场景的首选指标
# PR-AUC（average_precision）：正类稀少时比 ROC-AUC 更灵敏、更贴近业务
print('PR-AUC:', average_precision_score(y_true, y_score))
print('ROC-AUC:', roc_auc_score(y_true, y_score))    # 也可用，但 PR-AUC 更「毒辣」

# 解法 3：训练侧处理不平衡
# class_weight='balanced'（多数模型支持）/ 过采样 SMOTE / 欠采样——优先 class_weight
clf = LogisticRegression(class_weight='balanced')
```

**阈值：概率到决策的最后一步**。模型输出的是概率（0.73），业务要的是决策（是否欺诈）——阈值 0.5 不是圣旨：

```python
precisions, recalls, thresholds = precision_recall_curve(y_val, y_score_val)

# 按业务代价算最优阈值：漏报损失 500 元/单，误报审核成本 50 元/单
# 期望损失 = FN×500 + FP×50 → 对每个候选阈值算总损失，取最小
costs = []
for t in thresholds:
    pred = (y_score_val >= t)
    fn = ((y_val == 1) & ~pred).sum()
    fp = ((y_val == 0) & pred).sum()
    costs.append(fn * 500 + fp * 50)
best_t = thresholds[int(np.argmin(costs))]    # 例如算出 0.31——比 0.5 低，宁可多抓
# 结论：阈值是业务参数，不是模型参数——由代价函数定，随业务变化重算
```

**交叉验证：稳定的性能估计**。单次 train/test 划分的分数有运气成分（70% vs 82% 可能只是划分不同）：

```python
from sklearn.model_selection import cross_val_score, StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)   # 分层：每折类别比例一致
scores = cross_val_score(model, X, y, cv=cv, scoring='average_precision')
print(f'PR-AUC: {scores.mean():.3f} ± {scores.std():.3f}')
# 输出：0.712 ± 0.015 ——均值±标准差，比单次分数可信得多
# scoring 参数要对齐你选的业务指标（accuracy/roc_auc/average_precision/f1...）
```

三句话总结交叉验证：**K 折轮流当测试集**（每份样本都被测过）、**分数的均值±标准差**才是模型真实水平、**scoring 必须对齐业务指标**。配合特征篇的 Pipeline 使用——每折内重算预处理参数，杜绝泄漏。

**验证集 vs 测试集：三划分纪律**。正经流程是三块：

```text
训练集（70%）：模型学习
验证集（15%）：调参/选模型/选阈值——「高考刷题」
测试集（15%）：最终只碰一次——「真高考」，反复看就失效了

反模式：在测试集上调参 → 测试集变成了验证集 → 分数虚高，上线后崩
数据量小（<1 万）→ 用交叉验证代替单独验证集；大数据 → 简单三划分即可
```

**回归任务的指标速查**。评估体系不止分类——回归（预测连续值）的指标族补全认知：

```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

# MAE：平均绝对误差——每个预测平均差多少（单位与目标一致，业务最好理解）
#   房价预测 MAE=5 万 → 「平均偏差 5 万」——汇报首选
mae = mean_absolute_error(y_true, y_pred)

# RMSE：均方根误差——大误差被平方放大（ outliers 代价更高）
#   与 MAE 差距大 = 存在严重离群错误（值得单独看这些样本）
rmse = mean_squared_error(y_true, y_pred) ** 0.5

# R²：与「全预测均值」这个笨基线比好了多少（1=完美，0=没用，负=比笨基线还差）
r2 = r2_score(y_true, y_pred)
# R²=0.72 的正确读法：「比『全预测均值』这个基线好了 72%」——不是准确率 72%！

选型与分类同构：先问业务疼什么（大误差疼 → RMSE，平均偏差 → MAE），再对着基线读指标。
```

## 跟做主线：给流失模型做一次「诚实体检」

```python
# 前置：接特征篇的 Pipeline，加一个基线模型
from sklearn.pipeline import Pipeline
from sklearn.linear_model import LogisticRegression

model = Pipeline([('pre', preprocess), ('clf', LogisticRegression(class_weight='balanced', max_iter=1000))])

# 1. 单次划分的「不可靠分数」先体验一次（故意）
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2, stratify=y, random_state=0)
model.fit(X_tr, y_tr)
print('单次划分 PR-AUC:', average_precision_score(y_te, model.predict_proba(X_te)[:, 1]))

# 2. 交叉验证的诚实分数
scores = cross_val_score(model, X, y, cv=StratifiedKFold(5, shuffle=True, random_state=42),
                         scoring='average_precision')
print(f'CV PR-AUC: {scores.mean():.3f} ± {scores.std():.3f}')

# 3. 阈值-代价实验（上文的代价函数代码跑一遍）
#    记录：最优阈值、该阈值下的精确率/召回率/总损失，与默认 0.5 对比

# 4. classification_report 全量解读：多数类/少数类各自的 P/R/F1
print(classification_report(y_te, (model.predict_proba(X_te)[:, 1] >= best_t)))
```

体检报告模板：

```text
指标口径（为什么选它）：流失预警偏召回——漏掉将流失的客户损失挽回机会
基线（全预测不流失）：PR-AUC = ___（必然很低，用来给模型垫底）
CV 分数：PR-AUC ___ ± ___（5 折）
阈值分析：默认 0.5 → 损失 ___ 元；代价最优 0.___ → 损失 ___ 元（降 ___%）
少数类指标：precision ___ / recall ___
下一步动作：___（按体检结果定：特征不够去特征篇 / 模型偏弱去下一篇）
```

## 常见坑

1. **坑 1：不平衡数据只看 accuracy**。99% 的准确率可以是零价值模型——少数类的 P/R/PR-AUC 才是真相。
2. **坑 2：用测试集调参**。测试集反复使用后分数虚高、上线崩溃——测试集只碰一次，调参在验证集/交叉验证里做。
3. **坑 3：阈值默认 0.5 不假思索**。业务代价不对称时 0.5 几乎必错——阈值由代价函数算出来，且随业务变化重算。
4. **坑 4：交叉验证不做分层**。 StratifiedKFold 保证每折类别比例一致；普通 KFold 在不平衡数据上某折可能几乎没正样本。
5. **坑 5：指标和业务脱节**。汇报「ROC-AUC 0.85」业务方无感——翻译成「在召回 80% 的情况下误报率 15%」才是沟通语言。
6. **坑 6：只报均值不报方差**。0.71 ± 0.015 和 0.71 ± 0.08 是两个完全不同的模型（后者不稳定）——均值±标准差一起报。
7. **坑 7：回归任务套分类指标**。accuracy/precision 对连续值没有定义——回归用 MAE/RMSE/R² 三件套，且汇报时必须带上业务单位。

## 小练习

1. 跑通流失模型体检主线，完成报告模板；写出你的指标口径选择与业务理由。
2. 陷阱实验：手工构造 1% 正类的数据集，分别用「全预测负类」「真实模型」跑 accuracy 与 PR-AUC——亲手看 accuracy 的 0.99 骗局。
3. 阈值实验：把漏报/误报的代价参数改成三组不同比例，观察最优阈值如何移动——用数据理解「阈值是业务参数」。
4. 交叉验证实验：同一模型用普通 KFold 与 StratifiedKFold 各跑一遍，对比五折分数的离散度——解释分层的作用。
5. 思考题：「验证集像平时刷题、测试集像高考」——那「线上真实表现」是什么？从这个类比推出「为什么离线分数高 ≠ 线上效果好」的至少两个原因（分布漂移、数据泄漏……）。
6. 指标翻译练习：把「CV PR-AUC 0.71」改写成三条业务语言（多少召回下误报多少、每天预计误报 X 单、人工审核成本 Y）——找同事（或假想业务方）看懂为准。

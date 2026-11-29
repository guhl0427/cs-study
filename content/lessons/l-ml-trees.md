---
id: l-ml-trees
slug: ml-trees
title: 树模型与集成：决策树、随机森林与 GBDT
difficulty: 3
estMinutes: 85
tags: [机器学习, 集成学习]
summary: 决策树的生长与过拟合、随机森林的「多数表决」、梯度提升的「纠错接力」、三者的调参地图与选型——表格数据上的主力军团。
updated: 2026-11-29
resources:
  - id: r-sklearn-ensembles
    title: scikit-learn · 集成方法官方文档
    url: https://scikit-learn.org/stable/modules/ensemble.html
    type: doc
    difficulty: 3
    note: 随机森林与梯度提升的参数全表。
  - id: r-xgboost-docs
    title: XGBoost 官方文档
    url: https://xgboost.readthedocs.io/
    type: doc
    difficulty: 3
    note: 工业界梯度提升的事实标准，本篇进阶段用它。
---

> 一句话定义：决策树是「一串 if-else 的自动生成」（单棵易过拟合），随机森林用「多棵树多数表决」降方差，GBDT 用「每棵新树纠正前面所有树的残差」降偏差——表格数据竞赛与业务建模的主力三件套。

## 概念讲解

**决策树：会自动学习的 if-else**。树模型的可解释性来自它就是规则本身：

```text
              MonthlyCharges > 70?
             /                  \
           是                    否
          /                        \
   tenure < 6 个月?          Contract = 两年约?
    /        \                 /        \
  是           否             是           否
 流失率高    流失率中        留存率高      流失率低
```

树的生成 = 贪心地选「哪个问题能把两类分得最开」（信息增益/基尼系数），逐层分裂。两个关键问题：**为什么容易过拟合**——树会一直长到完美拟合训练集（每片叶子纯度极高，学到了噪声）；**怎么控制**——`max_depth`（深度上限）、`min_samples_leaf`（叶子最少样本数）、`ccp_alpha`（剪枝强度）：

```python
from sklearn.tree import DecisionTreeClassifier, export_text

tree = DecisionTreeClassifier(max_depth=4, min_samples_leaf=50, random_state=42)
tree.fit(X_tr, y_tr)
print(export_text(tree, feature_names=list(X_tr.columns)))   # 直接打印规则！
# 训练分数 vs 交叉验证分数的差距 = 过拟合程度——树模型第一课就看它
```

**随机森林：Bagging 的多数表决**。单棵树不稳定（数据稍变树形大变）——随机森林造几百棵「各有各的偏见」的树投票：

```text
Bagging 两重随机性：
  1. 样本随机（Bootstrap）：每棵树用「有放回抽样」的数据训练
  2. 特征随机：每次分裂只在随机 √p 个特征里选
→ 树与树之间足够不同，投票平均掉彼此的噪声 = 降方差

代价：几百棵树 = 可解释性让位给性能；但换来对超参不敏感的稳定性
```

```python
from sklearn.ensemble import RandomForestClassifier

rf = RandomForestClassifier(
    n_estimators=300,        # 树的数量：越多越稳，收益递减（300 是常见起点）
    max_depth=12,            # 单树深度：森林里每棵树可以深些，集成来控制过拟合
    min_samples_leaf=3,
    class_weight='balanced', # 不平衡场景（接评估篇）
    n_jobs=-1,               # 并行训练（树与树独立，天然可并行）
)
rf.fit(X_tr, y_tr)
# 特征重要性：森林自带的副产品
importances = pd.Series(rf.feature_importances_, index=X_tr.columns).sort_values(ascending=False)
print(importances.head(10))   # 哪些特征在投票里话语权最大
```

**GBDT：梯度提升的纠错接力**。随机森林是「并列投票」，GBDT 是「接力赛」——每棵新树专门学习前面所有树留下的错误：

```text
第 1 棵树拟合目标 y → 残差 r1 = y - 预测1
第 2 棵树拟合残差 r1（专门修错误）→ 残差 r2
第 3 棵树拟合残差 r2 ……
最终预测 = 所有树的输出叠加（每棵树乘以学习率）

关键直觉：这是「加法模型 + 梯度下降」——在函数空间里一步步逼近目标。
学习率（shrinkage）小 → 步子小 → 需要更多树但更稳。
顺序依赖 → 树与树不能并行 → 训练比森林慢（但预测仍然快）。
```

```python
from sklearn.ensemble import GradientBoostingClassifier

gb = GradientBoostingClassifier(n_estimators=200, learning_rate=0.1, max_depth=3)
# 进阶：XGBoost / LightGBM——工业实现，正则更强、速度更快、支持早停
import xgboost as xgb
xgb_model = xgb.XGBClassifier(
    n_estimators=500, learning_rate=0.05, max_depth=4,
    subsample=0.8, colsample_bytree=0.8,        # 又见两重随机性
    early_stopping_rounds=50,                    # 验证集不再提升就停——防过拟合+省时间
    eval_set=[(X_val, y_val)],
)
```

**过拟合的诊断流程**。树模型的分数「训练高、验证低」时，按序检查四个旋钮：

```text
1. train vs CV 分差 > 10%？        → 过拟合确诊（差 2~3% 属正常噪声）
2. max_depth 降到 3~6 再看分差      → GBDT 第一旋钮
3. min_samples_leaf 提到 20~50      → 叶子粒度变粗，抑制记忆噪声
4. 加 subsample=0.8 / colsample=0.8 → 引入随机性，让树之间更独立
每次只动一个参数，用交叉验证对照——盲目同时调四个会让你不知道哪个有效
```

**三者怎么选**（表格数据的经验法则）：

```text
要求可解释/规则输出     → 单棵决策树（浅）
基线 + 稳健 + 少调参    → 随机森林（几乎不会太差）
冲性能 + 愿意调参       → GBDT（XGBoost/LightGBM）——Kaggle 表格赛常胜将军
样本极小(<1000)         → 先线性模型（逻辑回归），树模型容易过拟合
```

**调参地图**：三个模型各有一张「优先调的参数表」——调参前先知道动哪个旋钮：

```text
随机森林：n_estimators（加够）→ max_depth / min_samples_leaf（控过拟合）
GBDT：    learning_rate × n_estimators（两个联动：lr 减半则树数翻倍）
          max_depth（GBDT 通常 3~6，比森林浅！）+ subsample/colsample（引入随机性）
          早停（XGBoost 的 early_stopping_rounds）是免费的防过拟合
通用纪律：一次动一个参数；用交叉验证评估；先粗网格后细网格；
          树模型不缩放、不独热（序数即可）——特征篇的知识在这里省时间
```

## 跟做主线：三模型同场竞技

```python
# 建基准：接特征篇 Pipeline（树模型版预处理：不缩放，只处理缺失+编码）
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer

tree_pre = ColumnTransformer([
    ('num', SimpleImputer(strategy='median'), num_cols),
    ('cat', Pipeline([('impute', SimpleImputer(strategy='most_frequent')),
                      ('onehot', OneHotEncoder(handle_unknown='ignore'))]), cat_cols),
])

candidates = {
    '决策树':   DecisionTreeClassifier(max_depth=5, min_samples_leaf=50, random_state=42),
    '随机森林': RandomForestClassifier(n_estimators=300, max_depth=12,
                                     class_weight='balanced', n_jobs=-1, random_state=42),
    'GBDT(sk)': GradientBoostingClassifier(n_estimators=200, learning_rate=0.1,
                                          max_depth=3, random_state=42),
    'XGBoost': xgb.XGBClassifier(n_estimators=500, learning_rate=0.05, max_depth=4,
                                 subsample=0.8, colsample_bytree=0.8, random_state=42,
                                 eval_metric='aucpr'),
}

cv = StratifiedKFold(5, shuffle=True, random_state=42)
for name, clf in candidates.items():
    pipe = Pipeline([('pre', tree_pre), ('clf', clf)])
    scores = cross_val_score(pipe, X, y, cv=cv, scoring='average_precision')
    print(f'{name:10s} PR-AUC: {scores.mean():.3f} ± {scores.std():.3f}')
# 记录排名——通常 XGBoost ≈ GBDT > 随机森林 > 决策树，但差距未必大
```

```python
# 调参实验：GBDT 的学习率×树数联动
for lr, n in [(0.1, 100), (0.05, 200), (0.02, 500)]:
    gb = GradientBoostingClassifier(learning_rate=lr, n_estimators=n, max_depth=3, random_state=42)
    s = cross_val_score(Pipeline([('pre', tree_pre), ('clf', gb)]), X, y, cv=cv,
                        scoring='average_precision')
    print(f'lr={lr} n={n}: {s.mean():.3f}')
# 观察「小步慢走+多棵树」是否更稳——这是 GBDT 调参的第一课
```

竞技报告模板：三模型 CV 分数表 → 最优模型的特征重要性 Top10 → 每个特征的业务解释（接特征篇的验收习惯）→ 决定生产用哪个模型的理由。

## 常见坑

1. **坑 1：树模型也做缩放和独热**。树按「阈值切分」对量纲无感——StandardScaler 对树模型是白费功夫；独热让稀疏列稀释分裂点——序数/目标编码更优。
2. **坑 2：GBDT 用了森林的深度参数**。森林单树可深（12+），GBDT 单树必须浅（3~6）——GBDT 靠「多棵浅树叠加」工作，深树 = 过拟合直接爆炸。
3. **坑 3：只看特征重要性不验证因果**。importance 高 ≠ 该特征有业务意义（可能是泄漏代理）——Top 特征逐个过业务解释（评估篇的纪律）。
4. **坑 4：n_estimators 调过火**。GBDT 树数过多+无早停 = 训练集完美、验证集崩——GBDT 树数与学习率联动调，且配早停。
5. **坑 5：用测试集调参**。评估篇的坑在这里最常复发——「调参循环里偷偷用 test 分数挑模型」——调参只看交叉验证，test 最后碰一次。
6. **坑 6：XGBoost 版本 API 混用**。early_stopping_rounds 在 2.x 从构造参数移到 fit 的位置——报错先查版本差异，别死记参数。
7. **坑 7：森林的 n_estimators 纠结调参**。树数越多越稳（收益单调递减），调到「分数不再提升」即可——它不是过拟合旋钮。

## 小练习

1. 跑通三模型竞技主线，填写竞技报告（分数表+特征重要性+业务解释）。
2. 过拟合实验：决策树 max_depth 从 1 到 20 逐个训练，画「训练分数 vs 交叉验证分数」曲线——找到两条线张开的拐点。
3. 调参实验：GBDT 三组「学习率×树数」对比（主线代码）；再加 max_depth 2/3/4/6，记录分数与训练耗时——总结你的 GBDT 调参顺序。
4. 可解释性实验：对最优森林模型，用 permutation_importance（打乱单列看分数下降）对比内置 importance——两者结论不一致时说明什么？
5. 思考题：Bagging（并行降方差）与 Boosting（串行降偏差）是两种集成哲学——从「模型偏差大还是方差大」的诊断出发，写出你选哪种集成的判断流程。
6. 过拟合诊断实战：对竞技主线中分差最大的模型，按四旋钮流程（depth→leaf→subsample→colsample）逐个调整并记录 CV 分数变化——每步只动一个旋钮。

---
id: l-ml-project
slug: ml-project
title: 完整项目：从原始 CSV 到可交付模型
difficulty: 4
estMinutes: 100
tags: [机器学习, 实战项目]
summary: 把特征工程、评估、树模型串成一条流水线：数据体检→特征→基线→迭代→最终评估→交付物——用 Kaggle 泰坦尼克全流程走一遍，产出可复用的项目脚手架。
updated: 2026-11-29
resources:
  - id: r-titanic
    title: Kaggle · Titanic 数据集
    url: https://www.kaggle.com/competitions/titanic
    type: tool
    difficulty: 1
    note: 本篇主线数据（免费注册可下载）；也是全球最经典的入门赛题。
  - id: r-sklearn-pipeline
    title: scikit-learn · Pipeline 与 ColumnTransformer
    url: https://scikit-learn.org/stable/modules/compose.html
    type: doc
    difficulty: 3
    note: 本篇脚手架的工程基础——compose 模块权威文档。
---

> 一句话定义：真实 ML 项目 = 数据体检 → 特征工程 → 基线先行 → 迭代验证 → 最终评估 → 交付物（代码可复现 + 模型序列化 + 结果报告）——本篇把前三篇的零件组装成完整机器，产出你自己的项目脚手架。

## 概念讲解

**项目路线图**。开工前先看全程，避免「埋进代码忘了方向」：

```text
① 数据体检（30min）  大小/缺失/分布/泄漏嫌疑 —— 回答「这数据能不能用」
② 特征工程（60min）  缺失/编码/构造 —— 回答「信息怎么提取」
③ 基线先行（15min）  最笨模型跑通全流程 —— 回答「下限在哪」
④ 迭代验证（90min）  特征/模型交替改进，交叉验证对齐 —— 回答「每次改动值多少」
⑤ 最终评估（15min）  测试集只碰一次 —— 回答「最终成绩」
⑥ 交付物（30min）   可复现代码 + 序列化模型 + 结论报告 —— 回答「别人怎么接手」
```

**纪律一：基线先行**。任何「高级模型」都必须回答「比基线强多少」：

```python
# 基线族谱（从笨到聪明，全部先跑一遍）
# 1. 多数类基线：全预测存活率低的那类
# 2. 单特征基线：只按 Sex 分（泰坦尼克经典：女性存活率 ~74%）
# 3. 逻辑回归基线：全特征线性模型
# 意义：没有基线，「森林 0.78」是好是坏无从判断——基线定义「值得改进的起点」
```

**纪律二：每次改动都有对照**。项目不是堆代码，是管理「实验记录」：

```text
实验记录表（Excel/Markdown 都行，必须记）：
编号 | 改动内容 | CV PR-AUC/Acc | 相对上版 | 结论
001 | 基线（逻辑回归+原始特征）        | 0.791 | -        | 起点
002 | +称谓提取（Title from Name）     | 0.815 | +2.4%    | 有效，保留
003 | +家庭规模 FamilySize             | 0.817 | +0.2%    | 边际，保留
004 | 换随机森林                       | 0.812 | -0.5%    | 无效，回退
005 | GBDT + 早停                     | 0.822 | +0.5%    | 有效，保留
```

**纪律三：特征工程用 Pipeline 固化**。前三篇的知识在项目里兑现——全部预处理进 ColumnTransformer，任何实验自动防泄漏：

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.base import BaseEstimator, TransformerMixin

# 自定义特征构造器：写成 Transformer 才能进管道
class TitleExtractor(BaseEstimator, TransformerMixin):
    """从姓名提取称谓（泰坦尼克经典特征）"""
    def fit(self, X, y=None): return self
    def transform(self, X):
        return pd.DataFrame({'title': X['Name'].str.extract(r',\s*([^\.]+)\.')}).fillna('Rare')

pre = ColumnTransformer([
    ('num', Pipeline([('impute', SimpleImputer(strategy='median')),
                      ('scale', StandardScaler())]), ['Age', 'Fare']),
    ('cat', Pipeline([('impute', SimpleImputer(strategy='most_frequent')),
                      ('onehot', OneHotEncoder(handle_unknown='ignore'))]), ['Sex', 'Embarked', 'Pclass']),
])
```

**纪律四：最终评估只碰一次**。评估篇的三划分纪律是项目的最后防线——所有实验（调参/选特征/选模型）只在交叉验证里比较，测试集在「定版」那一刻用一次。

**数据集划分的三个细节**。train_test_split 人人会调，但三个细节决定划分质量——项目开工前先定好：

```python
# 细节 1：分层（stratify）——类别比例在划分后保持一致
#   泰坦尼克存活率 38%：不分层可能出现「测试集只有 30% 存活」的偏差
X_tr, X_te = train_test_split(train, test_size=0.2, stratify=train['Survived'], random_state=123)

# 细节 2：时间序列不能随机划分——按时间切！
#   预测「未来」的任务（销量/流失）：用前 80% 月份训练、后 20% 月份测试
#   随机划分会让模型「看到未来」→ 离线虚高、上线崩（泄漏的时间版）

# 细节 3：random_state 固定 + 记录——实验可复现
#   每个实验的划分种子写进实验记录表；换种子 = 换了一次「考卷」，
#   分数波动超过 ±1% 时结论不可信（这就是交叉验证存在的原因）
```

## 跟做主线：泰坦尼克全流程

```python
# ===== ① 数据体检 =====
train = pd.read_csv('train.csv')
print(train.info())                     # 891 行，12 列；Age/Cabin/Embarked 有缺失
print(train['Survived'].value_counts(normalize=True))   # 62% 未存活——轻度不平衡
# 泄漏嫌疑检查：有没有「事后才知道」的列？——没有（Ticket/Fare 都是登船前信息）✓

# ===== ② 特征工程（在 Pipeline 里做）=====
# 核心特征决策（写出业务解释，接特征篇的验收习惯）：
#   Sex 独热（决策天花板：女性优先上救生艇）
#   Pclass 序数（舱位=社会经济地位）
#   Title 从 Name 提取（称谓隐含年龄/地位/婚否）
#   FamilySize = SibSp + Parch + 1（家庭规模影响生还）
#   Fare 分箱（票价非线性影响）
#   Age 中位数填充 + 缺失标记

# ===== ③ 基线 =====
from sklearn.dummy import DummyClassifier
base = DummyClassifier(strategy='most_frequent')
# CV accuracy ≈ 0.616 —— 下限画好

# ===== ④ 迭代验证 =====
import xgboost as xgb
from sklearn.model_selection import cross_val_score, StratifiedKFold

model = Pipeline([('feat', TitleExtractor()), ('pre', pre),
                  ('clf', xgb.XGBClassifier(n_estimators=300, learning_rate=0.05,
                                            max_depth=3, subsample=0.8,
                                            colsample_bytree=0.8, random_state=42))])
cv = StratifiedKFold(5, shuffle=True, random_state=42)
scores = cross_val_score(model, train.drop(columns='Survived'), train['Survived'],
                         cv=cv, scoring='accuracy')
print(f'CV acc: {scores.mean():.3f} ± {scores.std():.3f}')   # 与实验记录表对齐

# ===== ⑤ 最终评估（只碰一次）=====
from sklearn.model_selection import train_test_split
X_tr, X_te = train_test_split(train, test_size=0.2, stratify=train['Survived'], random_state=123)
final = model.fit(X_tr.drop(columns='Survived'), X_tr['Survived'])
from sklearn.metrics import classification_report, confusion_matrix
print(classification_report(X_te['Survived'], final.predict(X_te.drop(columns='Survived'))))
print(confusion_matrix(X_te['Survived'], final.predict(X_te.drop(columns='Survived'))))
# 记录最终成绩 + 混淆矩阵解读（哪些人被错判：男性三等舱误判存活？）

# ===== ⑥ 交付物 =====
import joblib
joblib.dump(model, 'titanic-model.joblib')          # 整条管道（含预处理）序列化
# 预测脚本 predict.py：读 CSV → joblib.load → predict → 输出结果
# README.md：环境、复现命令（python train.py）、实验记录表、结论
```

```python
# predict.py —— 交付物的「使用方视角」
import joblib, pandas as pd

model = joblib.load('titanic-model.joblib')
new_data = pd.read_csv('new-passengers.csv')        # 原始格式！预处理在管道里自动跑
preds = model.predict(new_data)
pd.DataFrame({'PassengerId': new_data['PassengerId'],
              'Survived': preds}).to_csv('submission.csv', index=False)
# 关键：交付的模型自带全部预处理——使用方喂原始数据即可，不需要知道管道细节
```

项目自查清单（交付前过一遍）：

```text
□ 数据体检有记录（缺失/分布/泄漏嫌疑）
□ 每个特征有业务解释
□ 基线分数在实验表第一行
□ 实验记录表完整（每次改动的分数与结论）
□ 全部预处理在 Pipeline 中（自定义特征是 Transformer）
□ 最终评估只在定版时碰测试集一次
□ 模型已序列化且 predict.py 可独立运行
□ README 包含复现命令与结论
```

## 常见坑

1. **坑 1：直接上最复杂模型不管基线**。XGBoost 0.81 看着不错——基线可能就有 0.79，复杂度白付。基线先行定义「改进空间」。
2. **坑 2：notebook 里改特征不留痕**。实验记录表是项目的「git log」——没有它，三个月后没人（包括你）知道 0.82 是怎么来的。
3. **坑 3：测试集参与迭代**。「试一下测试集分数再回去调参」= 测试集污染——离线虚高、上线暴跌。定版前测试集封印。
4. **坑 4：交付裸模型不交付管道**。只存 clf 不存 pre——使用方无法复现预处理，模型事实上不可用。joblib 序列化整条 Pipeline。
5. **坑 5：特征构造忘了自定义 Transformer**。把 Title 提取写在管道外的 DataFrame 上——交叉验证时泄漏 + 部署时缺失。
6. **坑 6：结论报告只写分数**。业务要的不是「0.82」而是「这模型在什么场景能用/不能用」——报告写混淆矩阵的业务翻译（哪类人被误判、代价多少）。
7. **坑 7：模型文件覆盖式更新**。直接覆盖 joblib 出问题无法回退——模型文件带版本号/日期，与实验记录表对应，可追溯可回滚。

## 小练习

1. 跑通泰坦尼克六步主线，完成自查清单；把实验记录表填满（至少 5 个实验编号）。
2. 特征冲刺：把 CV 准确率从基线提升 ≥3 个百分点——每加一个特征记一行，写出「贡献最大的三个特征」与业务解释。
3. 交付演练：把模型+predict.py 打包给同学（或新目录），对方只按 README 操作完成预测——跑不通就是交付不合格，修到通为止。
4. 换数据集复用脚手架：把本篇流程搬到流失数据集（或 Kaggle 任一入门赛），记录「脚手架复用时改了哪些地方」——验证脚手架的通用性。
5. 思考题：「实验记录表」与软件工程课的「提交规范/CHANGELOG」是什么关系？为 ML 项目设计一份「实验提交规范」（编号规则、必填字段、结论格式）。
6. 划分方案审查：给「销量预测」（时间序列）设计正确的数据集划分，并解释为什么随机划分会让模型作弊——画一条时间轴标注训练/测试区间。

---
id: l-ml-features
slug: ml-features
title: 特征工程：数据决定上限
difficulty: 3
estMinutes: 85
tags: [机器学习, 特征工程, pandas]
summary: 缺失值处理、类别编码、数值缩放、特征构造四件套——「模型和特征哪个重要」的经典答案是「数据和特征决定上限，算法只是在逼近这个上限」。
updated: 2026-11-29
resources:
  - id: r-sklearn-preprocess
    title: scikit-learn · 预处理官方文档
    url: https://scikit-learn.org/stable/modules/preprocessing.html
    type: doc
    difficulty: 3
    note: 缩放/编码/缺失值的权威参考，本篇工具全部来自这个模块。
  - id: r-kaggle-features
    title: Kaggle · Feature Engineering 微课
    url: https://www.kaggle.com/learn/feature-engineering
    type: video
    difficulty: 2
    note: 交互式练习版特征工程课，与本篇主线互相印证。
---

> 一句话定义：特征工程把「原始数据」变成「模型能吃的、有信息量的数字」——缺失值不骗模型、类别变数值、量纲拉平、从已有列造出更有解释力的列；四个动作决定模型上限。

## 概念讲解

**为什么特征工程是上限**。同一个数据集：随机森林在原始特征上 78% 准确率，加两个构造特征（家庭规模、称谓提取）后 83%——**换了模型不如改特征**。算法是固定的拟合机器，特征是喂给它的世界观。

**准备数据集**。延续 AI 入门课的销售数据风格，本篇用「客户流失」数据集（Kaggle Telco Churn 的结构）：

```python
import pandas as pd
import numpy as np

df = pd.read_csv('churn.csv')
print(df.info())        # 先看全貌：列类型、缺失情况
print(df.describe())    # 数值列的分布概览
# 典型列：customerID, tenure(在网月数), MonthlyCharges, TotalCharges,
#         Contract(合同类型), InternetService, MonthlySpend...
```

**缺失值：先问为什么缺，再决定怎么补**。缺失模式本身就是信息：

```python
df.isna().sum()                          # 每列缺失数——第一步永远是数清楚
df['TotalCharges'].isna().sum()          # 例：11 个缺失

# 缺失的三种机制（决定处理策略）：
# MCAR 完全随机缺失 → 补中位数/均值影响小
# MAR 依赖其他变量  → 分组补（按 Contract 分组的中位数）
# MNAR 缺失本身有意义 → 补充 + 加「是否缺失」标记列！

# 策略 1：数值列分组中位数（比全局均值稳）
df['TotalCharges'] = df.groupby('Contract')['TotalCharges'] \
                       .transform(lambda s: s.fillna(s.median()))

# 策略 2：缺失即信号——加标记列
df['total_missing'] = df['TotalCharges'].isna().astype(int)
# 场景：银行风控里「收入缺失」的客户违约率显著偏高——缺失本身就是特征
```

新手最常犯的错是「直接 dropna 或全填均值」——先问「为什么缺」，MNAR 机制下均值填充会把最重要的信号抹掉。

**类别编码：文字变数字的三种姿势**：

```python
# 1. 序数编码：类别有天然顺序时
order = {'Month-to-month': 0, 'One year': 1, 'Two year': 2}
df['contract_ord'] = df['Contract'].map(order)

# 2. 独热编码（One-Hot）：无序类别 + 类别数少
df = pd.get_dummies(df, columns=['InternetService'], prefix='net')
# 产生 net_Fiber、net_DSL、net_No 三列 0/1 ——树模型友好，线性模型的标准姿势

# 3. 目标编码（Target Encoding）：高基数类别（城市/商品ID 数百个值）
# 用「该类别下目标均值」替代类别本身——注意必须用训练集统计，防数据泄漏！
#   fold 内交叉目标编码或 sklearn 的 TargetEncoder（1.3+）
```

编码选择的判断树：**有顺序 → 序数；无序且 ≤10 类 → 独热；无序且高基数 → 目标编码/嵌入**。独热对树模型的坑：类别一多，树的选择点被稀释——高基数场景树模型更适合目标编码。

**缩放：把量纲拉平**。age 范围 0~80，收入范围 0~500000——不加缩放，距离类模型（KNN/线性/SVM）全被大数值列绑架：

```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler

# StandardScaler：减均值除标准差 → 均值 0 方差 1（默认首选）
scaler = StandardScaler()
df[['tenure_s', 'charge_s']] = scaler.fit_transform(df[['tenure', 'MonthlyCharges']])
# ⚠️ 纪律：fit 只在训练集上做！测试集只 transform——防数据泄漏（下一篇展开）

# MinMaxScaler：压到 [0,1]——神经网络常用
# 树模型（决策树/森林/GBDT）不敏感——不用缩放，省一步
```

**特征构造：从已有列造信息**。收益最大的环节，全靠业务理解：

```python
# 例 1：比值特征——人均消费
df['avg_charge_per_month'] = df['TotalCharges'] / (df['tenure'] + 1)   # +1 防除零

# 例 2：分箱——连续值离散化，捕捉非线性
df['tenure_group'] = pd.cut(df['tenure'], bins=[0, 12, 24, 48, 100],
                            labels=['新客', '一年', '两年', '老客'])

# 例 3：组合特征——交互项
df['high_charge_short_tenure'] = ((df['MonthlyCharges'] > df['MonthlyCharges'].quantile(0.75)) &
                                  (df['tenure'] < 6)).astype(int)
# 业务直觉：「月费高但刚来」的客户最易流失——把直觉写进特征

# 例 4：从文本提取——customerID 没用，但姓名里的称谓（Kaggle 泰坦尼克经典）有信息
```

构造来源三类：**业务比值**（除法/差值）、**分箱**（连续→离散，非线性关系显式化）、**交叉组合**（两个特征相乘/同时满足）。构造的特征要有业务解释——「为什么这个特征该有用」说不出，模型学到的也可能是噪声。

**管道化：把预处理固化成代码**。散落在 notebook 里的预处理步骤，换数据就失控——sklearn 的 Pipeline 把整个流程固化：

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer

num_pipe = Pipeline([('impute', SimpleImputer(strategy='median')),
                     ('scale', StandardScaler())])
cat_pipe = Pipeline([('impute', SimpleImputer(strategy='most_frequent')),
                     ('onehot', pd.get_dummies.__class__ and OneHotEncoder(handle_unknown='ignore'))])

preprocess = ColumnTransformer([('num', num_pipe, num_cols),
                                ('cat', cat_pipe, cat_cols)])
# 用法：model = Pipeline([('pre', preprocess), ('clf', LogisticRegression())])
# fit/predict 全流程一行调用，预处理参数随交叉验证正确重算——防泄漏的工程化方案
```

Pipeline 是特征工程的「版本管理」：预处理与模型绑定、随训练重算、部署时整体序列化——下一篇评估篇的交叉验证全靠它保证正确性。

**文本特征速写：从字符串里挖信号**。业务数据里最常被浪费的是文本列——三个无 NLP 基础也能上手的挖掘套路：

```python
# 套路 1：规则提取（正则/切片）——结构化程度高的短文本
df['phone_valid'] = df['phone'].str.match(r'^1[3-9]\d{9}$').astype(int)   # 手机号合规
df['email_domain'] = df['email'].str.split('@').str[1]                     # 邮箱域名（企业 vs 个人）

# 套路 2：统计特征——长文本的轻量代理
df['bio_len'] = df['bio'].str.len()                 # 简介长度（活跃度的代理变量）
df['has_url'] = df['bio'].str.contains('http').astype(int)

# 套路 3：频次/聚合特征——把类别列变成统计量（防泄漏版要用交叉统计）
freq = df['city'].value_counts()                    # 城市出现频次
df['city_freq'] = df['city'].map(freq)
# 业务含义：小城市用户可能是「灰色地带」行为的高发区——让模型自己判断
```

文本挖掘的原则与特征构造相同：**每个提取特征都要有业务解释**——「简介里带链接的用户留存更高」讲得通就值得加；讲不通的高相关特征大概率是泄漏。

## 跟做主线：流失数据集的特征加工全流程

```python
# 完整执行一遍（建 features.py 组织代码）：
# 1. 缺失体检：isna().sum() → 分类三种机制 → 各列选定策略
# 2. 编码：Contract 序数、InternetService 独热、PaymentMethod 高基数→目标编码
# 3. 缩放：tenure/MonthlyCharges 标准化（记住 fit 在训练集）
# 4. 构造：avg_charge_per_month + tenure_group 分箱 + 高费新客交叉项
# 5. 管道化：ColumnTransformer 组装 → 输出 X（特征矩阵）
# 验收标准：X 无 NaN、无字符串列、形状打印 (7043, N)、每列有业务解释
```

**验收自检清单**（跑完逐项打勾）：

```text
□ 无 NaN 残留（X.isna().sum().sum() == 0）
□ 无 object 类型列（X.dtypes 全是数值）
□ 数值列量纲检查（std 都在同一量级，除非树模型）
□ 每个构造特征能说出业务解释
□ 预处理在 Pipeline 里（不在全局散落）
□ 训练/测试划分发生在缩放之前（泄漏检查）
```

## 常见坑

1. **坑 1：全局统计填充测试集**。scaler.fit 在全量数据上做 = 测试集信息泄漏进训练——fit/transform 严格按训练/测试分离（Pipeline 自动保证）。
2. **坑 2：dropna 一键了事**。丢掉 30% 样本 + 丢掉 MNAR 信号——先分析缺失机制再处理。
3. **坑 3：高基数独热爆炸**。1000 个城市 → 1000 列 → 稀疏矩阵 + 树模型选点稀释。高基数用目标编码或频次编码。
4. **坑 4：目标编码泄漏**。用全量数据算类别目标均值 = 把答案写进特征。fold 内统计或 sklearn TargetEncoder。
5. **坑 5：无中生有的「神奇特征」**。构造特征靠业务直觉，不靠碰运气穷举——穷举出来的高相关性特征大概率是泄漏（如「退款后流失率」）。
6. **坑 6：预处理不在管道里**。散落的 fillna/scale 在交叉验证时参数算错、部署时重现不了——一切进 Pipeline。
7. **坑 7：分箱边界拍脑袋**。bins 手写 [0,12,24,48] 没有依据——先用 describe/分位数看分布再定边界，或直接 qcut 按分位数切。

## 小练习

1. 跑通流失数据集五步主线，完成验收清单；记录每步之后样本数与列数的变化。
2. 缺失实验：对 TotalCharges 分别用「删除行/全局均值/分组中位数/中位数+标记列」四种策略，训练同一个模型对比——用数据理解「缺失处理影响结果」。
3. 编码实验：Contract 用序数 vs 独热训练对比；PaymentMethod（4 类）试目标编码 vs 独热，观察树模型的行为差异。
4. 特征构造挑战：给流失数据再设计 3 个业务特征（写出业务解释），加入后与基线对比准确率——每个特征单独加入，隔离贡献。
5. 思考题：「特征决定上限，模型逼近上限」——这句话对你判断「该花时间调参还是该花时间找数据/造特征」有什么指导？写出你的时间分配原则。
6. 文本挖掘实战：给流失数据集任选两个文本列（或自己造），分别用「规则提取」与「统计特征」各产出一个特征，写出业务解释后加入模型验证贡献。

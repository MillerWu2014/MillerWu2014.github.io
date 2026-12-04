---
title: "Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting"
date: 2021-08-16 14:20:00 +0800
article_type: 论文阅读
categories:
- deep learning
tags:
- Transformer
- MTSF
- Forecasting
- Informer
---

长序列时间序列预测( long sequence time-series forecasting，LSTF )对模型的预测能力提出了很高的要求，即能够高效地捕获输出和输入之间精确的长程依赖耦合。在Informer之前，已经有很多工作将Transformer应用到时间序列任务了，作者认为应用Transformer结构，有几个问题需要解决：( i ) self-attention的时间和空间复杂度都是  ，这里 $L$表示序列长度；( ii )encoder-decoder结构在解码时step-by-step，预测序列越长，预测时间也就越长。针对上面两个问题，Informer在Transformer基础上提出了三点改进：

1. **自注意力计算量太大**。标准自注意力需要计算序列中各位置之间的关系，序列长度为 \(L\) 时，时间和空间复杂度都是 \(O(L^2)\)，序列越长，开销越大。提出了**ProbSparse Self Attention**，筛选出重要的 Query 进行完整注意力计算，将复杂度降到 \(O(L\log L)\)。
2. **多层堆叠导致显存瓶颈，难以处理很长的输入**。标准 Transformer 堆叠 \(J\) 层时，注意力相关的总内存开销达到 \(O(JL^2)\)，限制了可输入的历史序列长度。
   **解决方法：自注意力蒸馏（Self-attention Distilling）**，通过卷积和池化，在层与层之间将序列长度减半，提取主要特征、减少冗余，从而降低内存开销。这里的“蒸馏”指特征压缩。
3. **逐步解码使长序列预测速度很慢。**传统自回归解码需要预测一个时间点，再预测下一个；预测范围越长，推理越慢，还会累积前面预测的误差。**解决方法—生成式解码器（Generative-style Decoder）**，一次前向计算直接输出整个未来序列，提高长序列预测速度，并避免逐步反馈预测值造成的误差累积。

## Informer结构

Informer采用了encoder-decoder的架构（如下图所示），Encoder从历史序列中提取长期依赖，Decoder利用未来特征，一次性预测未来多个时间点。

<img src="/assets/img/posts/Informer-Beyond-Efficient-Transformer/struct.png" alt="Informer 的 encoder-decoder 结构" style="zoom:50%;" />

### 输入表示

让模型同时知道“特征变量”和“时间”，每个时间点的输入由三类信息组成：（i）特征变量Embedding，把原始观测值映射到模型的特征空间。（ii）位置编码，表示该时间点在序列中的位置。（iii）时间特征Embedding，表示小时、星期、月份等时间信息，帮助模型识别周期规律。Encoder和Decoder都使用这种输入表示。

### Encoder

Encoder的目的是提取长期依赖，并逐层压缩序列。Encoder的核心是交替使用注意力模块和蒸馏操作：

1. ProbSparse 自注意力：筛选重要的 Query，捕捉历史序列中的长期依赖，降低长序列的计算开销。注意力模块中还包含前馈网络、残差连接和层归一化。
2. 自注意力蒸馏：通过 `一维卷积 → ELU 激活 → 最大池化` 压缩特征，使时间维度约减半。例如，序列长度可以从 \(L\) 变成 \(L/2\)，再变成 \(L/4\)。

可以设置多个编码器分支：主分支处理完整历史序列，其他分支处理较短的历史片段，并使用较少的层。各分支输出在时间维度上拼接，作为解码器读取的历史特征:

```mermaid
flowchart TB
    X["历史输入：96 个时间点"]

    subgraph A["主分支：完整历史"]
        direction TB
        A0["96 点 × d"]
        A1["ProbSparse 注意力层"]
        A2["蒸馏：96 → 48"]
        A3["ProbSparse 注意力层"]
        A4["蒸馏：48 → 24"]
        A5["ProbSparse 注意力层"]
        A6["特征 A：24 × d"]
        A0 --> A1 --> A2 --> A3 --> A4 --> A5 --> A6
    end

    subgraph B["第二分支：一半长度片段"]
        direction TB
        B0["48 点 × d"]
        B1["ProbSparse 注意力层"]
        B2["蒸馏：48 → 24"]
        B3["ProbSparse 注意力层"]
        B4["特征 B：24 × d"]
        B0 --> B1 --> B2 --> B3 --> B4
    end

    subgraph C["第三分支：四分之一长度片段"]
        direction TB
        C0["24 点 × d"]
        C1["ProbSparse 注意力层"]
        C2["特征 C：24 × d"]
        C0 --> C1 --> C2
    end

    X --> A0
    X --> B0
    X --> C0

    A6 --> CAT["沿时间维度拼接"]
    B4 --> CAT
    C2 --> CAT

    CAT --> H["编码器输出：72 × d"]
    H --> DEC["解码器通过交叉注意力读取"]
```

### Decoder

结合历史上下文，一次预测全部未来值.解码器输入由两部分拼接而成：\[ X_{\mathrm{dec}}=[X_{\mathrm{token}},\,X_{\mathrm{zero}}] \]，其中，\(X_{\mathrm{token}}\) 是预测区间之前的一段已知历史序列；\(X_{\mathrm{zero}}\) 是与预测长度相同的零占位序列。未来数值未知，但未来的时间戳特征是已知的，也会加入输入。解码器依次进行：

1. **带因果掩码的自注意力**，组织解码器输入中的上下文信息。
2. **交叉注意力**，以解码器表示为 Query，读取编码器输出的历史特征。
3. **前馈网络与最终线性投影**：生成各个未来时间点的预测值。

虽然使用了因果掩码，Informer 推理时仍然是**一次前向计算输出整个预测区间**，无需把上一步的预测值逐步送回模型。

## ProbSparse Self-attention

ProbSparse自注意力的核心是先找出少数“值得精细计算”的 Query，让它们与所有 Key 计算注意力；其余 Query 使用简单的上下文近似。

- **标准自注意力的时间复杂度**

输入序列经过线性投影，得到 \(Q,K,V\)。对第 \(i\) 个 Query：\[ s_{ij}=\frac{q_i k_j^\top}{\sqrt d}，p_{ij}=\frac{\exp(s_{ij})}{\sum_{\ell=1}^{L}\exp(s_{i\ell})} \]， \[ o_i=\sum_{j=1}^{L}p_{ij}v_j \]。每个 Query 都要与全部 \(L\) 个 Key 比较，共有 \(L^2\) 个分数，因此时间和注意力矩阵空间开销都是 \(O(L^2)\)。

- **并非每个 Query 都需要完整计算**

通过对注意力值分布分析，注意力分布具有长尾特征。可以把 Query 的注意力分布直观地分为两种：

| Query 的注意力分布 |  例子：对四个 Key 的权重  |        输出特点         |
| :----------------: | :-----------------------: | :---------------------: |
|      接近均匀      | \([0.25,0.25,0.25,0.25]\) | 接近所有 Value 的平均值 |
|      明显集中      | \([0.85,0.05,0.05,0.05]\) | 有选择地提取特定 Value  |

第一种即使完整计算，得到的也接近一个通用平均表示；第二种则体现了更强的选择性。所以 Informer 优先为**注意力分布明显偏离均匀分布的 Query**进行完整计算。这里的“重要”特指这一筛选标准，不是直接衡量某个时间点对预测结果的贡献。

- **如何衡量一个 Query 是否重要**

论文使用均匀分布与该 Query 注意力分布之间的 KL 散度：
$$
D_{\mathrm{KL}}(U\|p_i) = \log\sum_{j=1}^{L}e^{s_{ij}} -\frac{1}{L}\sum_{j=1}^{L}s_{ij} -\log L
$$
由于 \(-\log L\) 对所有 Query 都一样，排序时可以忽略，于是得到：
$$
 M(q_i,K)= \underbrace{\log\sum_{j=1}^{L}e^{s_{ij}}}_{\text{对高分数敏感}} - \underbrace{\frac{1}{L}\sum_{j=1}^{L}s_{ij}}_{\text{平均分数}} 
$$


**\(M\) 越大，说明该 Query 的注意力分布越偏离均匀分布，越值得保留。**注意方向是 \(D_{\mathrm{KL}}(U\|p_i)\)，即均匀分布在前。

- **计算M的遍历过程**

如果对每个 Query 都精确计算 \(M\)，依然需要 \(L^2\) 次比较，省不了计算。Informer 分两步解决：

1. 用更简单的 **max–mean 指标**近似：

$$
 \bar M(q_i,K) = \max_j s_{ij} -\frac{1}{L}\sum_{j=1}^{L}s_{ij} 
$$

它衡量的是**这个 Query 是否存在明显高于平均水平的匹配分数。**然后，**每个 Query 只随机抽样约 \(O(\log L)\) 个 Key 来估计指标**，避免完整计算所有配对。根据估计结果，选出：
$$
u=c\ln L
$$
$u$个分数最高的 Query，其中 \(c\) 是控制采样规模的常数因子。这是一种近似筛选，不能保证每次都找出精确指标下的同一组 Query。

## 自注意力蒸馏(Self-Attention Distilling)

Self-Attention Distilling（自注意力蒸馏）的作用，是在编码器的注意力层之间压缩时间维度，让后续层用更短的序列继续提取长期依赖。它与 ProbSparse 的分工是：

|    模块    |           减少的开销           | 是否缩短序列 |
| :--------: | :----------------------------: | :----------: |
| ProbSparse | 减少需要完整计算注意力的 Query |      否      |
| Distilling |    压缩传给下一层的特征序列    |      是      |

$$
X_{j+1}=\operatorname{MaxPool}\left(\operatorname{ELU}\left(\operatorname{Conv1d}\left([X_j]_{\mathrm{AB}}\right)\right)\right)
$$

其中，\([X_j]_{\mathrm{AB}}\) 是第 \(j\) 个注意力模块的输出。这里 \(L\) 是时间位置数，\(d\) 是特征维度。压缩的是时间位置数量，特征维度通常保持不变。

如果不蒸馏，三个注意力层都处理长度 \(L\)，注意力相关开销约为：\[ 3L\log L \]，加入蒸馏后，各层处理的长度近似为：\[ L,\quad \frac L2,\quad \frac L4 \]。于是开销变为：\[ L\log L +\frac L2\log\frac L2 +\frac L4\log\frac L4 \]。

## 结论

在论文测试的长序列预测任务中，兼顾了预测精度、内存开销和推理速度，尤其在预测范围较长时优势更明显。 但它并非在所有数据集和预测长度上都最好。

论文在电力变压器温度（ETT）、用电负荷（ECL）和天气等数据上，与 LSTM、DeepAR、ARIMA、Prophet、LogTrans、Reformer 等方法比较。以 **ETTh1 单变量预测**为例，MSE 越低越好：

|   预测未来长度    | Informer | LSTM（带注意力） | LogTrans |
| :---------------: | :------: | :--------------: | :------: |
| 168 小时（7 天）  |  0.183   |      0.236       |  0.207   |
| 336 小时（14 天） |  0.222   |      0.590       |  0.230   |
| 720 小时（30 天） |  0.269   |      0.683       |  0.273   |

可以看到，预测范围变长时，Informer 的误差增长相对缓慢。不过，与较强的 Transformer 对手 LogTrans 相比，部分场景的精度提升较小。

## 存在的问题

1. 现在采用ProbSparse 筛选的“重要性”，但是这个不一定与预测的重要性等同。注意力集中也有可能是噪声。而且对于一个未来的预测，可能要平均整合许多历史位置。
2. 该模型更加注重的是单个特征之间的时间依赖，并没有对特征之间交叉影响进行重点学习。
3. 模型在时间维度上并没有对周期进行明显建模，比如不同时间分辨率的周期：天、周、月等。而且并没有按照传统的方式对时间序列按照趋势、周期、残差的方式进行建模。

## 参考

[1] Haoyi Zhou, Shanghang Zhang, Jieqi Peng, Shuai Zhang, “,[Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting](https://arxiv.org/abs/2012.07436),” arXiv:2012.07436, *Dec. 2020.*
[2] GitHub 代码: [zhouhaoyi/Informer2020](https://github.com/zhouhaoyi/Informer2020)

---
layout: post
title: "模型量化：从基础概念到工程落地"
date: 2026-03-02 09:30:00 +0800
content_type: tech_notes
description: "从 QAT、PTQ 到量化粒度和校准方法，梳理精度、时延与显存之间的取舍。"
deepread: true
toc: true
tags: [AI, 大模型, 工程实践]
authorship: original
knowledge_points: [PTQ, QAT, 对称量化, 非对称量化, Per-Channel, GPTQ, AWQ, AIMET]
---

模型量化的工程价值，不在于“把模型变小”，而在于把推理系统从“能跑”推进到“可持续运行”：在给定显存、成本和 SLA 下，维持稳定吞吐与可接受精度。

## 1. 问题定义：量化到底在优化什么

量化本质上是在做有损表示压缩：

- 把连续浮点空间映射为离散码本；
- 通过 `scale / zero-point` 还原近似值；
- 用更小存储与更低带宽换取推理效率。

量化的对象包括权重（weight）、激活值（activation）和梯度（gradient）。通常权重更稳定，激活值更容易出现异常值（outlier）。

真实线上目标通常是四维联合优化：

- 精度（任务成功率）
- 时延（TTFT / p95）
- 吞吐（tokens/s）
- 成本（GPU 小时与显存占用）

### 图1：浮点表示背景

这张图帮助理解量化误差来源：指数与尾数截断并非等价损失，不同分布下误差传播路径不同。

<img src="/images/posts/2026-03-02-llm-quantization/image1.png" alt="浮点表示背景图" width="903" height="495" loading="lazy" />

## 2. 路线选择：QAT 与 PTQ 的工程边界

### QAT

QAT 在训练中模拟量化并调整参数，适合对精度极敏感、可接受再训练成本的场景。优点是可在训练阶段吸收量化噪声；缺点是周期长、资源重。

### PTQ

适合大多数线上首发版本。优势是快，通常几小时内可形成可部署结果。

PTQ 在训练完成后进行。动态量化不依赖预先准备的校准集，静态量化通常需要有代表性的样本来校准激活范围。

PTQ 内部建议分两段：

1. 动态量化快速摸底（确认比特可行区间）；
2. 校准量化精修（确认边界样本下的稳定性）。

## 3. 对称 / 非对称量化：不是“哪个好”，而是“哪个更匹配分布”

当分布接近零中心、双侧对称时，对称量化实现简洁且性能稳定；当分布偏正（例如 ReLU 后的激活值），非对称量化更能利用区间。

### 图2：映射区间对比

这张图体现的是区间利用效率差异。

<img src="/images/posts/2026-03-02-llm-quantization/image2.png" alt="对称与非对称量化对比图" width="1016" height="482" loading="lazy" />

### 图3：计算代价差异

非对称量化通常增加额外偏移相关计算，收益与代价要在吞吐测试里验证。

<img src="/images/posts/2026-03-02-llm-quantization/image3.png" alt="非对称量化计算代价示意" width="1368" height="914" loading="lazy" />

## 4. 粒度策略：精度稳定性的关键杠杆

- Per-Tensor：低成本但粗糙；
- Per-Channel：权重量化常用最优点；
- Per-Token：动态激活下更精细。

分块量化可以减小异常值对其他块的影响。在长上下文推理中，block-wise 往往比“盲目降比特”更能稳住质量。

### 图4：block-wise 量化

<img src="/images/posts/2026-03-02-llm-quantization/image4.png" alt="block-wise 量化示意图" width="1233" height="256" loading="lazy" />

## 5. 方案定位：QLoRA / GPTQ / AWQ

### QLoRA

QLoRA 将低比特权重量化与 LoRA 微调结合起来，NF4 + Double Quant 让“可训练性”和“可部署性”同时成立。

### 图5：NF4 / QLoRA

图中码本密度分布直接对应量化误差分配策略。

<img src="/images/posts/2026-03-02-llm-quantization/image5.png" alt="QLoRA 与 NF4 示意图" width="1200" height="675" loading="lazy" />

### GPTQ

适合离线部署链路：利用校准数据，逐个量化参数并补偿误差，优先保障部署后精度。

### AWQ

核心思想是“保护关键通道”。在低比特条件下，这通常比全局均匀处理更有效。

### GGUF 与生态

GGUF 在本地推理生态中承担分发与兼容角色。

### 图6：GGUF 图示

<img src="/images/posts/2026-03-02-llm-quantization/image6.png" alt="GGUF 相关图示" width="1440" height="645" loading="lazy" />

## 6. AIMET：把量化前移到可验证阶段

AIMET 的价值在于“先模拟，再部署”：

- 图插桩模拟量化行为；
- 校准样本搜索参数；
- 导出编码配置用于推理端复现。

### 图7：AIMET 流程

<img src="/images/posts/2026-03-02-llm-quantization/image7.png" alt="AIMET 量化流程图" width="1208" height="556" loading="lazy" />

## 7. 一套可复用的实验模板

先用 PTQ 确定可用的位宽区间，再定位误差集中的层，调整量化粒度。

建议固定以下实验矩阵：

- 比特：FP16 / INT8 / INT4
- 粒度：Tensor / Channel / Block
- 指标：TTFT、tokens/s、显存峰值、任务准确率

每轮实验至少保留同一批回归样本，避免“评测漂移”导致误判。

## 8. 结论

量化真正的产出不是“参数变小”，而是更可控的推理系统。只要把路线选择、粒度策略与评测体系统一起来，量化就能变成稳定的工程能力，而不是一次性的调参技巧。

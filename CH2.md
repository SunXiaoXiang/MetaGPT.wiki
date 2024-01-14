# LLM 发展时间线
## 简述
CBOW 提供了SSL 方法，Transformer 提高了硬件利用率，BERT证明了3.4B模型SSL就能有很好的效果，GPT3打通了100B以上的工程，Instruction Tuning 证明了137B FLAN模型加任务可以搞定零样本、泛化任意任务，InstructGPT打通了RLHF，合起来就是ChatGPT。

蒸馏（未知具体蒸馏方法）：GPT-3.5-TURBO（～20B）
MoE：GPT-4（111B * 16）

SSL（Self-Supervised Learning）-> SFT（Supervised FineTune）== IT( Instruction Tuning) -> RLHF

SSL: 使用自监督方式，如挖掉句子中间的词，预测它来训练，花费极高（流程99%+成本） ，方法出自2013年Mikolov的word2vec的CBOW方法

SFT（IT）：使用有监督方式，基于数十个不同任务的数据集，进行微调，激活模型能力，方法出自2021年Wei的Instruction Tuning方法

RLHF：对齐人类语言与偏好，说有信息量、有帮助、无毒无害的话，方法出自2022年OpenAI的InstructGPT方法（核心方法源自2011年的 Augmenting Reinforcement Learning with Human Feedback 与2017年的Proximal Policy Optimization Algorithms)

## 影响大语言模型LLM的六篇核型论文
1. 2013年 Tomas Mikolov etc. - word2vec ,CBOW(连续词袋模型) 起源
2. 2017年 Ashish Vaswani etc. Attention Is All You Need  ,Transformers是LLM核心的原子网络
3. 2018年 Jacob Devlin etc. BERT： Pre-training of Deep Bidirectional Transformers for Language Understanding ,BERT证明了3.4B模型 SSL 效果就很好
4. 2020年 Tom B.Brown etc. Language Models are Few-Shot Learners ,GPT3打通了大模型的训练流程
5. 2021年 Jason Wei etc. Finetuned Language Models Are Zero-Shot Learners, Instruction Tuning 将AI任务通用化
6. 2022年 Long Ouyang etc. Traning Language Models to Follow Instruction with Human Feedback,InstructGPT打通了RLHF，降低了“毒性”

提供RLHF的Pipeline 
1. colossal AI
2. deep speed TRAT
3. Llama-2 （也提供自己的RLHF）

## CBOW（连续词袋模型）：提供SSL方法
### LLM其中最关键的SFT起源（CBOW方法）
CBOW为单词嵌入的方法之一，将输入词汇向量化的全流程为，将输入的单词转为单词嵌入，然后通过降低维度的处理，最终将单词嵌入可视化在二维空间中。

Tomas Mikolov 在2013年提出了CBOW模型，并介绍了几种优化训练的方法，包括Hierarchical Softmax、 Negative Sampling 和Subsampling技术。

模型架构：
1. CBOW架构，通过上下文预测现有词汇
2. Skip-gram架构，通过现有词汇预测上下文

## Transformer ：LLM核心的原子网络
### 降低了模型学习复杂度
不同层类型的最大路径长度、每层复杂度以及顺序操作的最小数量。其中 ，n 表示序列长度，d表示维度，k表示卷积的核大小，r表示有限自注意力中领域的大小。

![[Pasted image 20240114220905.png]]

### Attention（注意力机制）：向量点乘和多头计算
Transformer 模型的注意力机制是一种用于在输入序列中建立相互依赖关系的机制。它允许模型在处理每个输入位置时关注其他位置的重要信息。
Attention 函数可以视作将查询和一组键值对映射到一个输出，其中查询（Q-Query）、键（K-Key）、值（V-Value）和输出都是向量。输出被计算为值的加权和，其中分配给每个值的权重由查询和相应键的兼容性函数计算

### Transformer模型架构

## BERT：成功证明3.4B的SSL模型高度有效
### BERT（Bidirectional Encode Representation from Transformer）
通过联合作用于所有层的左右上下文，BERT被设计用来预训练未标注文本的深度双向表示。只需要一个额外的输出层就可以对预先训练的BERT模型进行微调，从而为广泛的任务创建最先进的模型，例如：question answering 与 language inference问题，而无需对特定任务的体系结构进行实质性修改。其效果超过其他小网络，并证明了网络大就有更好的结果

## GPT-3 ：举一反三的大语言模型
GPT-3具有1750亿参数的自回归语言模型，更能有效利用上下文信息，对于特定下游任务，GPT-3无需进行任何梯度更新或微调，仅需通过与模型交互并提供少量范例即可。
GPT-3 打通了大模型的训练流程（工程落地）

## Instruction Tuning ：将AI 任务通用化
### instruction Tuning 结合了预训练-微调和提示范式的优点，通过微调进行监督，改善语言模型对推理时文本交互的响应能力。

## InstructGPT：打通RLHF
### InstructGPT通过PRO（近端策略优先算法）打通了RLHF（强化学习依据人类反馈优化语言模型），将模型毒性从40%降低到0.6%

## GPT-4 ：1.8万亿巨量参数，MoE模型架构，技术解码
### GPT-4 模型架构
GPT-4的大小是GPT-3的十倍以上，它在120层中总共有大约1.8万亿个参数，通过MoE（混合专家）模型来保持成本合理。GPT-4中使用了16个专家，每个专家在MLP中的参数约为1110亿。在每次前向传递中有两个这样的专家被调用。此外，模型中大约有550亿个参数被用作注意力机制的共享。每次前向传播推理（生成1个token）只使用大约2800亿个参数和大约560FTLOPS。

### GPT-4 数据集构成
1. 训练Token数量：使用了大约13万亿个token训练了GPT-4
2. 数据集特点：这不是13万亿个独特的token。由于高质量token的稀缺，数据集包含了多个Epoch（文本基础数据2个，代码基础数据4个）
3. 上下文长度：预训练阶段的上下文长度为8k，32k seqlen版本是基于预训练后的8k版本微调得到的
4. Batch Size 变化：Batch Size 在集群上逐日逐步增加，最终达到6000万
5. 模型特点：此Batch Size指的是每个750万token的专家模型的Batch Size，因为并非每个专家模型都会处理全部token

# 开源大模型MMLU评测榜单

## 关键大模型的MMLU
1. GPT-4：MMLU 86.4%
2. Flan-PALM2：MMLU 81.2%
3. LLAMA2:MMLU 68.9%

# 智能体的定义
## 智能体

智能体 =  LLM + 观察 + 思考 + 行动 + 记忆
多智能体 = 智能体 + 环境 + SOP + 评审 + 路由 + 订阅 + 经济 
![[Pasted image 20240114161127.png]]

记忆：分为五种类型，工作记忆、工具记忆、语义记忆、情节记忆和动作记忆。
规划：基本和写代码等价。以 Codeforces Rating 为例，GPT - 4 排名 后10%
神经：人脑有大量如视神经、听觉神经等小网络；智能体大概率也需要大量的小模型
工具：就是API，分为build something及use something
直觉：

## 智能体层次结构
1. AgentStore
2. MetaGPT
3. AgentOS

## Langchain 并不是一个最优的选择
1. 过度复杂。 655 class，2826 function；比实际复杂度高了一个数量级
2. 缺乏统一设计，明显违背“单一接口”原则，用户体验糟糕
3. 质量低：倾向于Notebook代替测试用例
	1. 维护成本高
	2. 可运行测试少


## MetaGPT
1. MetaGPT输入一句话的老板需求，输出用户故事/竞品分析/需求/数据结构/APIs/文件等
2. MetaGPT内部包含产品经理/架构师/项目经理/工程师，提供了一个软件公司的全过程与精心调配的SOP
	1. Code = SOP（Team）是核心哲学。将SOP具像化，并用于LLM构成的团队
# 热门智能体的案例
# 智能体的宏观机会
# AI Agent 与 Sy 1& Sy2

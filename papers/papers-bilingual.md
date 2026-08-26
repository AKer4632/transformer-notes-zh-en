# 官方论文清单 / Official Paper List（中英对照）

## 1. Attention Is All You Need (2017)
- **Vaswani et al., Google Brain** · arXiv:1706.03762
- **EN**: We propose the Transformer, a model architecture eschewing recurrence and instead relying entirely on an attention mechanism to draw global dependencies between input and output. It allows for significantly more parallelization and reaches new state-of-the-art translation quality.
- **中文**：提出 Transformer 架构，完全抛弃循环结构，仅依靠注意力机制建立输入输出之间的全局依赖关系。可大幅并行化，翻译质量达到当时最优。
- 链接: https://arxiv.org/abs/1706.03762

## 2. BERT: Pre-training of Deep Bidirectional Transformers (2018)
- **Devlin et al., Google** · arXiv:1810.04805
- **EN**: BERT uses a bidirectional Transformer encoder pretrained with masked language modeling. It obtains new state-of-the-art results on eleven NLP tasks.
- **中文**：BERT 使用双向 Transformer 编码器，以掩码语言模型（完形填空）预训练，在 11 项 NLP 任务上刷新纪录。
- 链接: https://arxiv.org/abs/1810.04805

## 3. Language Models are Few-Shot Learners — GPT-3 (2020)
- **Brown et al., OpenAI** · arXiv:2005.14165
- **EN**: Scaling autoregressive language models to 175B parameters yields strong few-shot performance without fine-tuning, demonstrating in-context learning.
- **中文**：将自回归语言模型扩展到 1750 亿参数，无需微调即可通过少量示例完成任务（上下文学习/少样本学习）。
- 链接: https://arxiv.org/abs/2005.14165

## 4. Training language models to follow instructions — InstructGPT (2022)
- **Ouyang et al., OpenAI** · arXiv:2203.02155
- **EN**: We use supervised fine-tuning and reinforcement learning from human feedback (RLHF) to align language models with user intent, greatly improving helpfulness.
- **中文**：使用监督微调与人类反馈强化学习（RLHF）让模型对齐人类意图，显著提升有用性与安全性。ChatGPT 的技术前身。
- 链接: https://arxiv.org/abs/2203.02155

## 5. FlashAttention (2022)
- **Dao et al., Stanford** · arXiv:2205.14135
- **EN**: An IO-aware exact attention algorithm using tiling to reduce memory reads/writes between GPU HBM and SRAM, achieving 2-4x speedup with linear memory in sequence length.
- **中文**：IO 感知的精确注意力算法，通过分块计算减少 GPU 高带宽显存与片上缓存之间的读写，速度提升 2-4 倍，显存随序列长度线性增长。
- 链接: https://arxiv.org/abs/2205.14135

## 6. LoRA: Low-Rank Adaptation (2021)
- **Hu et al., Microsoft** · arXiv:2106.09685
- **EN**: Freezes pretrained weights and injects trainable low-rank decomposition matrices, reducing fine-tuning parameters by 10,000x.
- **中文**：冻结预训练权重，注入可训练的低秩分解矩阵，微调参数量降低万倍，消费级显卡可微调大模型。
- 链接: https://arxiv.org/abs/2106.09685

## 7. LLaMA: Open and Efficient Foundation Language Models (2023)
- **Touvron et al., Meta** · arXiv:2302.13971
- **EN**: A family of open foundation models using RoPE, SwiGLU, RMSNorm and GQA (LLaMA-2 70B), trained on more tokens for better performance per parameter.
- **中文**：开源基座模型家族，采用 RoPE 旋转位置编码、SwiGLU 激活、RMSNorm 归一化和分组查询注意力，用更多数据换取同等参数下更强性能。开源生态基石。
- 链接: https://arxiv.org/abs/2302.13971

## 8. DPO: Direct Preference Optimization (2023)
- **Rafailov et al., Stanford** · arXiv:2305.18290
- **EN**: A stable, algorithmically simple alternative to RLHF that directly optimizes the policy from preference data, eliminating the need for an explicit reward model.
- **中文**：RLHF 的简化替代方案，直接从人类偏好数据优化策略，省去奖励模型与 PPO 强化学习环节，稳定易训，开源模型后训练主流。
- 链接: https://arxiv.org/abs/2305.18290

## 9. Mamba: Linear-Time Sequence Modeling (2023)
- **Gu & Dao** · arXiv:2312.00752
- **EN**: A selective state space model achieving Transformer-quality with linear time complexity and constant memory during generation.
- **中文**：选择性状态空间模型（SSM），以线性时间复杂度和常数显存达到 Transformer 级性能，是线性注意力路线的代表。
- 链接: https://arxiv.org/abs/2312.00752

## 10. An Image is Worth 16x16 Words — ViT (2020)
- **Dosovitskiy et al., Google** · arXiv:2010.11929
- **EN**: Images are split into patches and fed to a standard Transformer, matching or exceeding CNNs at scale — proving Transformers generalize across modalities.
- **中文**：将图像切分为 16×16 图块当作词元送入标准 Transformer，大规模下超越 CNN，证明 Transformer 是通用序列建模器。
- 链接: https://arxiv.org/abs/2010.11929

## 阅读顺序建议 / Suggested Order
1 → 2/3（选一）→ 10 → 5 → 7 → 4/8 → 6 → 9

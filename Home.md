Neural Networks and Deep Learning

Transformers and Attention Mechanism

Tokenization

Large Language Models

Pretraining		 --> Base Model
Finetuning --> SFT, RLFH --> Chat Model


Tasks to Fine-Tune

How to finetune a LLM

Preparing finetuning Dataset

Some concepts to understand before we fine-tune any LLM -

Quantization
Quantization is a process aimed at simplifying data representation by reducing precision – the number of bits used. Quantization is a technique utilized within large language models (LLMs) to convert weights and activation values of high precision data, usually 32-bit floating point (FP32) or 16-bit floating point (FP16), to a lower-precision data, like 8-bit integer (INT8). This helps in faster inference, efficiency, lower power consumption, compatibility.

Types of Quantization
Post-training Quantization (PTQ)
GPTQ, AWQ are classified as PTQ

Quantization-aware training (QAT)
QLoRA is classified as QAT

Supervised Fine-Tuning (SFT)
LoRA
QLoRA

Reinforcement Learning from Human Feedback(RLHF)
PPO
DPO

Parameter Efficient Finetuning
LoRA
QLoRA
Adaptors
Prompt Tuning
Prefix Tuning

Compute and Memory requirements

Training Arguments

Training

Conclusions

References
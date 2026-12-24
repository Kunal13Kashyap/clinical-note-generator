# Model Files

## Selected Model

Base model: Qwen2.5-1.5B-Instruct

Fine-tuning: QLoRA
LoRA rank: 8
LoRA alpha: 16

## GGUF Export

Filename: Qwen2.5-1.5B-Instruct.Q4_K_M.gguf

Quantization: Q4_K_M
Approximate size: 0.92 GB

The GGUF model is hosted separately because of GitHub file-size limitations.

Download link: To be added.

## Inference

Use llama.cpp to run the GGUF model.

The model expects a doctor-patient conversation and generates
a five-field clinical note in JSON format.

See the main README for evaluation results and limitations.

# Model Files

## Selected Model

- **Base model:** Qwen2.5-1.5B-Instruct
- **Fine-tuning method:** QLoRA (4-bit quantization with LoRA adapters)
- **LoRA rank:** 8
- **LoRA alpha:** 16
- **Training epochs:** 2
- **Learning rate:** 5e-5

The selected model is the fine-tuned Qwen2.5-1.5B-Instruct adapter.

## GGUF Export

- **Filename:** `Qwen2.5-1.5B-Instruct.Q4_K_M.gguf`
- **Format:** GGUF
- **Quantization:** Q4_K_M
- **Approximate size:** 0.92 GB
- **Inference runtime:** llama.cpp

The quantized GGUF model is hosted on Hugging Face because of GitHub's file-size limitations.

**Download:** [Qwen2.5-1.5B-Instruct.Q4_K_M.gguf](https://huggingface.co/kunal13kashyap/clinical-note-generator/blob/main/gguf/Qwen2.5-1.5B-Instruct.Q4_K_M.gguf)

**Hugging Face repository:** https://huggingface.co/kunal13kashyap/clinical-note-generator

## Inference

Use [llama.cpp](https://github.com/ggml-org/llama.cpp) to run the GGUF model.

The model accepts a doctor-patient conversation and generates a structured clinical note containing five string fields:

- `chief_complaint`
- `history`
- `medications`
- `assessment`
- `plan`

## Evaluation

The exported GGUF model was evaluated on 20 validation conversations.

- Raw JSON syntax validity: 95%
- Raw schema compliance: 90%
- Schema compliance after newline repair: 95%

These results measure structural output quality only. They do not establish clinical factual accuracy.

For the complete evaluation results, methodology, and limitations, see the main project README and `evaluation/evaluation_report.md`.

# Clinical Note Generator

An AI-powered clinical documentation prototype that converts doctor–patient conversations into structured clinical notes using a fine-tuned Large Language Model (LLM).

Built using Qwen2.5-1.5B-Instruct, QLoRA, Unsloth and the ACI-BENCH dataset.

## Model

**Hugging Face:** [kunal13kashyap/clinical-note-generator](https://huggingface.co/kunal13kashyap/clinical-note-generator)

**Quantized model:** [Download GGUF Q4_K_M](https://huggingface.co/kunal13kashyap/clinical-note-generator/blob/main/gguf/Qwen2.5-1.5B-Instruct.Q4_K_M.gguf)

## Overview

The system takes a short doctor–patient conversation and generates a structured JSON clinical note with five fields:

- `chief_complaint`
- `history`
- `medications`
- `assessment`
- `plan`

The model is instructed to preserve clinically relevant information, avoid inventing facts and use empty strings when information is unavailable.

## Architecture and workflow

1. Load and preprocess the public ACI-BENCH dataset.
2. Convert clinical notes into the required five-field JSON structure.
3. Load Qwen2.5-1.5B-Instruct.
4. Apply parameter-efficient QLoRA fine-tuning.
5. Evaluate the base and fine-tuned models on the same validation set.
6. Export the selected adapter as a quantized GGUF model.

## Dataset

| Split | Records |
|---|---:|
| Training | 67 |
| Validation | 20 |
| Test | 120 |

The test records were not used for training.

Dataset: ACI-BENCH.

## Fine-tuning configuration

| Parameter | Configuration |
|---|---|
| Base model | Qwen2.5-1.5B-Instruct |
| Method | QLoRA |
| Training quantization | 4-bit |
| LoRA rank | 8 |
| LoRA alpha | 16 |
| Epochs | 2 |
| Learning rate | 5e-5 |
| Maximum sequence length | 4608 |
| GPU environment | Kaggle GPU |

## Evaluation results

Recorded results on 20 validation examples:

| Metric | Base model | Fine-tuned model |
|---|---:|---:|
| Valid JSON | 95% | 90% |
| Five-field schema compliance | 40% | 85% |
| ROUGE-L | 0.1487 | 0.1813 |

Fine-tuning improved five-field schema compliance by 45 percentage points and ROUGE-L by 0.0326.

JSON validity decreased slightly, showing that fine-tuning did not improve every metric.

These are structural and text-similarity metrics, not clinical accuracy measurements.

Detailed evaluation evidence is available in the [`evaluation/`](./evaluation/) directory.

## Model download and inference

The quantized GGUF model is available from the Hugging Face repository.

Download the model and run it using llama.cpp:

```bash
llama-cli -m Qwen2.5-1.5B-Instruct.Q4_K_M.gguf -cnv
```

The model is intended to generate structured JSON clinical notes from conversation input.

## Tech stack

- Python
- PyTorch
- Hugging Face Transformers
- Unsloth
- PEFT / LoRA
- QLoRA
- GGUF
- llama.cpp
- Kaggle

## Repository structure

```text
clinical-note-generator/
├── evaluation/
│   ├── evaluation_report.md
│   └── gguf_evaluation_results.json
├── model/
│   └── README.md
├── notebooks/
│   └── clinical_note_finetuning.ipynb
├── README.md
└── requirements.txt
```

## Limitations and disclaimer

This is an experimental AI engineering project for educational and research purposes.

The evaluation does not establish clinical factual accuracy, clinical safety or suitability for real-world medical use. Generated notes require review by qualified healthcare professionals.

The model must not be used for autonomous diagnosis or treatment decisions.

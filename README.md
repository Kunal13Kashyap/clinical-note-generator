# Clinical Note Generator using Qwen2.5-1.5B

## Overview
An experimental clinical documentation assistant that converts doctor-patient conversations into structured clinical notes using a fine-tuned language model.

## Output Structure
The model generates five JSON fields:
- chief_complaint
- history
- medications
- assessment
- plan

## Model Details
- Base model: Qwen2.5-1.5B-Instruct
- Fine-tuning: QLoRA
- Training examples: 67
- Validation examples: 20
- LoRA rank: 8
- LoRA alpha: 16
- Epochs: 2
- Learning rate: 5e-5

Dataset: https://github.com/wyim/aci-bench

## Evaluation Results

| Metric | Base Model | Fine-tuned Model |
|---|---:|---:|
| Valid JSON | 95% | 90% |
| Five fields structurally correct | 40% | 85% |
| ROUGE-L | 0.1487 | 0.1813 |

## GGUF Export
- Format: GGUF
- Quantization: Q4_K_M
- Model size: 0.92 GB
- Runtime: llama.cpp

GGUF evaluation on 20 validation examples:
- Raw JSON syntax valid: 19/20
- Raw schema compliant: 18/20
- Schema compliant after newline repair: 19/20

## Limitations
- Small training dataset.
- Possible hallucinations and omissions.
- Structural correctness does not guarantee clinical accuracy.
- Further evaluation is required.

This is an experimental research prototype and is not intended for clinical use.

## Future Improvements
- Expand training data.
- Improve factual consistency.
- Reduce hallucinations.
- Implement constrained JSON decoding.
- Evaluate on independent datasets.

## Acknowledgements
- ACI-BENCH
- Qwen
- Unsloth
- llama.cpp

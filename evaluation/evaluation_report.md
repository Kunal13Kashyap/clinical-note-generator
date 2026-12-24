# Model Evaluation Report

## 1. Project Overview

The project fine-tunes Qwen2.5-1.5B-Instruct to convert doctor-patient
conversations into structured clinical notes containing five fields:

- chief_complaint
- history
- medications
- assessment
- plan

## 2. Dataset

- Dataset: ACI-BENCH
- Training examples: 67
- Validation examples: 20
- Test examples: Not used for training or model selection.

## 3. Fine-tuning

- Base model: Qwen2.5-1.5B-Instruct
- Method: QLoRA (4-bit quantization with LoRA adapters)
- LoRA rank: 8
- LoRA alpha: 16
- Epochs: 2
- Learning rate: 5e-5

## 4. Base Model vs Fine-tuned Model

| Metric | Base Model | Fine-tuned Model |
|---|---:|---:|
| Valid JSON (%) | 95.0 | 90.0 |
| All five fields structurally correct (%) | 40.0 | 85.0 |
| ROUGE-L | 0.1487 | 0.1813 |

The fine-tuned model improved structural completeness and ROUGE-L,
although its raw JSON validity was slightly lower.

## 5. GGUF Export

- Format: GGUF
- Quantization: Q4_K_M
- File size: Approximately 0.92 GB
- Inference runtime: llama.cpp

## 6. GGUF Structural Evaluation

Evaluated on 20 validation conversations.

- Raw JSON syntax valid: 19/20 (95%)
- Raw schema compliant: 18/20 (90%)
- Schema compliant after newline repair: 19/20 (95%)

Observed issues:
- One response contained literal newlines inside a JSON string.
- One response used an object for history and an array for plan instead
  of the required string values.

## 7. Limitations

- The dataset is small, with only 67 training examples.
- Structural validity does not establish clinical factual accuracy.
- Some generated outputs contained unsupported clinical details or
  omitted relevant information.
- The GGUF results are structural checks, not a full clinical accuracy
  evaluation.
- The model is a research prototype and is not suitable for clinical
  deployment or independent medical decision-making.

## 8. Conclusion

QLoRA fine-tuning improved the model's ability to produce the required
five-field structure and increased ROUGE-L on the validation set.
The quantized GGUF model was successfully exported and tested using
llama.cpp. Further work is required to improve factual consistency,
hallucination control, and reliable JSON generation.
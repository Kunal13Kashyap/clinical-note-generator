# Model Evaluation Report

## 1. Project Overview

The project fine-tunes Qwen2.5-1.5B-Instruct to convert doctor-patient conversations into structured clinical notes containing five fields:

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

Both models were evaluated on 20 validation conversations.

### Overall Structural Evaluation

| Metric | Base Model | Fine-tuned Model |
|---|---:|---:|
| Valid JSON (%) | 100.0 | 75.0 |
| All five fields structurally correct (%) | 40.0 | 70.0 |

### Field-wise Schema Evaluation

Percentage of validation outputs in which each field existed and had a string value:

| Field | Base Model (%) | Fine-tuned Model (%) |
|---|---:|---:|
| chief_complaint | 95.0 | 75.0 |
| history | 65.0 | 70.0 |
| medications | 65.0 | 70.0 |
| assessment | 65.0 | 70.0 |
| plan | 50.0 | 70.0 |

### Observations

- The fine-tuned model improved overall five-field structural completeness from 40% to 70%.
- Performance improved in history, medications, assessment, and plan.
- Chief complaint performance decreased from 95% to 75%.
- Valid JSON generation decreased from 100% to 75%.

These results indicate that fine-tuning improved field-level structural completeness but introduced a regression in JSON validity. Therefore, the results represent a mixed outcome rather than an overall improvement.

## 5. GGUF Export

- Format: GGUF
- Quantization: Q4_K_M
- File size: Approximately 0.92 GB
- Inference runtime: llama.cpp

## 6. GGUF Structural Evaluation

The exported GGUF model was evaluated on 20 validation conversations.

- Raw JSON syntax valid: 19/20 (95%)
- Raw schema compliant: 18/20 (90%)
- Schema compliant after newline repair: 19/20 (95%)

Observed issues:

- One response contained literal newlines inside a JSON string.
- One response used an object for history and an array for plan instead of the required string values.

The newline repair improved schema compliance, but it does not eliminate the need for more reliable structured output generation.

## 7. Limitations

- The dataset is small, with only 67 training examples.
- Evaluation was performed on only 20 validation examples.
- Structural validity does not establish clinical factual accuracy.
- Some generated outputs contained unsupported clinical details or omitted relevant information.
- JSON validity and field-level schema compliance remain areas for improvement.
- The GGUF results are structural checks, not a full clinical accuracy evaluation.
- The model is a research prototype and is not suitable for clinical deployment or independent medical decision-making.

## 8. Conclusion

QLoRA fine-tuning improved the model's ability to populate all five required fields, increasing overall structural completeness from 40% to 70%. However, valid JSON generation decreased from 100% to 75%, showing that improvements in field-level structure did not translate into more reliable JSON output.

The quantized GGUF model was successfully exported and tested using llama.cpp. Further work is required to improve JSON reliability, factual consistency, hallucination control, and the preservation of clinically relevant information.

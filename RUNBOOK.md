# Execution Runbook (Manual Steps Requiring Your Intervention)

This repository is pre-populated with schemas, curated training data, evaluation templates, and reporting files.

## 1) Launch LlamaFactory UI

1. Activate your environment where LlamaFactory is installed.
2. Run:

```powershell
llamafactory-cli webui
```

3. Open the local Gradio URL.

## 2) Baseline Evaluation (Base Model)

1. Load base model: `Llama-3.2-3B-Instruct`.
2. Go to inference tab.
3. Use prompt from `eval/baseline_responses.md`.
4. For each of the 20 inputs in `eval/heldout_set.md`, run inference and paste raw output into:
   - `eval/baseline_responses.md`
5. Score each response in:
   - `eval/baseline_scores.csv`

Scoring columns:
- `is_valid_json`: TRUE/FALSE
- `has_all_required_keys`: TRUE/FALSE
- `key_accuracy`: fraction [0,1]
- `value_accuracy`: fraction [0,1]

## 3) Fine-Tuning (LoRA)

1. Go to fine-tune tab.
2. Configure using `training_config.md`.
3. Dataset path: `data/curated_train.jsonl`.
4. Before starting, capture screenshot:
   - `screenshots/training_config.png`
5. Start training.
6. After completion, capture loss curve screenshot:
   - `screenshots/loss_curve.png`
7. Add observations to `training_config.md` (smooth decrease / plateau / overfitting indicators).

## 4) Post Fine-Tuning Evaluation

1. Load fine-tuned adapter/model in inference tab.
2. Use the exact same prompt and exact same 20 held-out documents.
3. Paste raw outputs into:
   - `eval/finetuned_responses.md`
4. Score in:
   - `eval/finetuned_scores.csv`

## 5) Compute Before/After Metrics

1. Fill aggregate values in:
   - `eval/before_vs_after.md`
   - `eval/summary.md`

## 6) Failure Analysis

1. Select 5 failed fine-tuned examples.
2. Fill:
   - `eval/failures/failure_01.md`
   - `eval/failures/failure_02.md`
   - `eval/failures/failure_03.md`
   - `eval/failures/failure_04.md`
   - `eval/failures/failure_05.md`

Each file must include:
- source text
- expected JSON
- actual model output
- what failed
- why likely failed
- data-centric fix in training set

## 7) Prompt Engineering Ablation

1. Choose 3 worst baseline documents.
2. Run at least 3 prompt variants (already drafted in `prompts/prompt_iterations.md`).
3. Record results in:
   - `prompts/prompt_eval.md`
4. Update the comparative section in `report.md` if needed.

## 8) Final Validation Checklist

- `data/curated_train.jsonl` has exactly 80 lines.
- Schema consistency preserved in all outputs.
- Baseline and fine-tuned evaluations use same prompt + same held-out set.
- Summary metrics match CSV values.
- Both screenshot files are real UI captures, not placeholders.

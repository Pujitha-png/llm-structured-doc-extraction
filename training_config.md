# Training Configuration (LlamaFactory LoRA)

- Base model: Llama-3.2-3B-Instruct
- Dataset: data/curated_train.jsonl
- Fine-tuning method: LoRA

## Selected Hyperparameters

1. LoRA rank: 16
Reason: balanced capacity for 80 examples and mixed schemas.

2. LoRA alpha: 32
Reason: standard 2x rank scaling for stable update magnitude.

3. Learning rate: 2e-4
Reason: typical LoRA SFT range with moderate adaptation speed.

4. Epochs: 3
Reason: enough to learn JSON constraints while limiting overfitting risk.

5. Batch size: highest stable in local RAM (target 4; fallback 2)
Reason: maximize throughput without OOM.

6. Max sequence length: 2048
Reason: supports OCR-like long multi-line text and JSON target.

## Required Screenshots
- screenshots/training_config.png
- screenshots/loss_curve.png

## Run Notes
- Run status: Pending user execution in LlamaFactory web UI.
- Fill loss-curve observations after training completes.

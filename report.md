# Structured Extraction Fine-Tuning Report

This project targets reliable machine-parseable JSON extraction for invoices and purchase orders using LoRA SFT on Llama 3.2.

## Prompting vs. Fine-Tuning (300 words)
Prompt engineering and fine-tuning solve different reliability problems in document extraction. Prompting is fast, cheap, and useful for early prototyping. A stricter prompt can reduce obvious format errors such as markdown fences, explanatory preambles, or schema drift. For a small, known set of templates, prompt-only optimization can temporarily achieve acceptable parseability.

But prompt-only systems usually degrade as document variety grows. Invoices and purchase orders differ in column order, field labels, missing values, and line-item complexity. A base model may follow rigid instructions in one sample, then revert to prose or wrong keys on another. In production, that inconsistency creates parser failures and manual handling overhead. This is where fine-tuning has a structural advantage: it converts formatting and schema compliance from an instruction-time suggestion into a learned default behavior.

With curated supervised examples, the model repeatedly sees the same key contract, numeric typing, null-handling for missing optional fields, and nested array structure. Over many examples, the model internalizes these constraints and becomes more stable under layout changes. Fine-tuning also reduces repeated prompt complexity at inference time, which simplifies integrations and lowers latency/cost from long prompts.

Prompting still remains valuable after fine-tuning. It acts as a guardrail layer for response style and task framing, and it can patch edge cases quickly without retraining. In practice, the strongest production approach is staged: start with prompt engineering to validate feasibility and failure modes, then invest in fine-tuning once the schema is stable and parse reliability becomes a hard requirement. If business impact depends on deterministic machine parsing, fine-tuning is usually the better long-term choice; prompting alone is best for short-lived pilots, low-volume workflows, or rapidly changing extraction targets.

## Final Metrics
- Baseline parse success rate: TBD
- Post fine-tuning parse success rate: TBD
- Improvement delta: TBD

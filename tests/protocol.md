# Evaluation protocol
Compare A: Qwen4 without skill; B: Qwen4 with skill; C: Gemma without skill; D: Gemma with skill. Use identical input, task, language, output format and comparable decoding settings where possible. Record model, quantization, context, prompt, skill version, elapsed time and tool usage. Fresh sessions; no access to other outputs or answer key. Use both the original presentation and unseen texts; known examples measure regression, not generalization. Repeat runs if feasible.

## Scoring
Human or independent reviewer labels each original error and acceptable alternatives before evaluation. Record TP (corrected errors), FN (missed errors), FP (unjustified harmful edits), new errors, semantic changes and optional style improvements separately. Precision = TP/(TP+FP); recall = TP/(TP+FN); F1 = harmonic mean. If denominator is zero, report N/A. Report meaning preservation and artifact integrity separately; critical semantic changes fail acceptance regardless of F1. Blind stylistic review on a 1–5 scale with anchors: 1 unreadable, 3 understandable but noticeably awkward, 5 natural professional prose. Report per language, not only pooled results. Do not claim benchmark validity from a small sample.

## Starter test
Use inputs.md without reading answer-key.md. Some inputs are already correct; preserve them. Accept equivalent valid corrections. Add unseen examples and human-reviewed authentic texts before drawing conclusions. Keep evaluation materials outside routine skill context.

## v3 additions
Test activation: ordinary drafting and ordinary proofreading must not activate; explicit named invocation must activate. Check ledger coverage and semantic preservation. Compare V1 with and without skill under matched settings; use unseen texts for generalization. Keep known regression examples separate. Record actual inference time, tokens, tool usage, model and quantization. No answer-key access during execution.

# Improving Qwen4-35B-A3B language quality with Hermes Skills

## Motivation
The original architecture envisaged Qwen4 for agentic creation and Gemma 4 for linguistic editing. This exploratory case study asks whether structured procedural guidance can improve the existing model without adding another LLM.

## Environment and method
Qwen4-35B-A3B UD-Q6_K, llama.cpp SYCL, Intel Arc Pro B70 (32 GB VRAM), Ryzen 9 7900, 32 GB DDR5, configured context 139,264 tokens, MTP, Hermes Agent. Two 23-slide Agentic AI presentations (German and English) were generated, then subjected to two conventional self-correction passes (V2 and V3). The v3.0 skill was applied to V3 to produce V4-LQA. Six targeted German refinements were requested separately for V5.

## Observations
The V4 agent report records 31 changes: 24 German linguistic changes, five English linguistic changes and two build metadata changes. It reports coverage of 46 slides, 46 speaker notes and 170 diagram text segments. These counts describe the reported workflow, not an independently measured accuracy score.

| Before | After |
|---|---|
| Ein agentisches KI-System wahrnimmt seine Umgebung | Ein agentisches KI-System nimmt seine Umgebung wahr |
| die kleinste Autonomie wählen | das geringste erforderliche Maß an Autonomie wählen |
| sandboxete Ausführung | Ausführung in einer Sandbox |
| Erholung nach Fehlern | Wiederherstellung nach Fehlern |
| Piloten (project context) | Pilotprojekte |

The skill uses eight stages: inventory, structural diagnosis, lexical diagnosis, rule and meaning gate, controlled edits, fresh review, regression, delivery. The report describes a semantic gate rejecting removal of the method name Reflexion. Known regression patterns caught persistent errors. The review was performed in the same context, and the reported structural pass emphasized geometry rather than the required sentence-level syntax. Therefore full protocol compliance is not established.

## Interpretation and limitations
The experiment suggests that procedural guidance can improve capability utilization. It does not isolate the effect of the skill from additional inference, prior feedback or repeated editing. The regression library includes known errors from this case. No independent Gemma comparison, blinded assessment, or unseen-document benchmark has been completed. The final targeted refinements were not autonomous skill results. The source presentations and raw reports are not included in this initial package. The case study is an account of observed results, not a reproducible benchmark or proof of model superiority.

## Next steps
Compare Qwen4 and Gemma 4 with and without the skill on matched unseen inputs, fresh contexts and comparable review budgets. Measure precision, recall, new errors, semantic preservation, stylistic quality, tokens and time. See `../tests/protocol.md`. Test manual-only activation separately.

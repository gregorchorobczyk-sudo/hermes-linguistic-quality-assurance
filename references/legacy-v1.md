---
name: linguistic-quality-assurance
description: Systematic proofreading and native-level language quality assurance for German, English and Polish texts, including presentations, notes and diagram labels.
---

# Linguistic Quality Assurance

## Purpose and scope
Use this skill when creating, proofreading or polishing professional texts in German, English or Polish. Apply the relevant language rules, not all rules indiscriminately. The user's requested register and terminology take precedence over stylistic defaults. For proofreading, preserve meaning, facts, citations, numbers, technical terminology, structure and design. Flag ambiguous meaning rather than guessing. Do not silently correct factual claims. Do not translate unless requested. Use external models only if authorized.

## Universal rules
- Read each sentence as a whole; check grammatical dependencies, agreement, punctuation, spelling and word order.
- Check whether a native speaker would naturally use the expression in this context. Avoid literal translations, false friends, invented words and unnecessary language mixing.
- Prefer precise, concise, idiomatic expressions. Preserve established technical terms (LLM, RAG, MCP, API, Agentic AI) when appropriate. Do not mechanically replace every loanword.
- Keep terminology, register, capitalization and regional spelling consistent. Distinguish prose from intentional fragments in headings and labels.
- Inspect Unicode anomalies, mojibake and unexpected scripts; preserve legitimate quotations, names and multilingual examples.
- Do not equate absence of known error strings with correctness. Examples below are diagnostic patterns, not an exhaustive replacement dictionary.

## German (de-DE)
- Main clauses normally place the finite verb second; subordinate clauses introduced by weil, dass, obwohl generally place it at the end. Questions and imperatives have their own patterns.
- Check separable verbs: 'Das System nimmt seine Umgebung wahr.' In subordinate clauses: 'weil das System seine Umgebung wahrnimmt'.
- Check subject–verb agreement, gender, case government, articles and adjective endings: 'mit einem zuverlässigen Agenten', 'für einen zuverlässigen Agenten'.
- Capitalize nouns and nominalizations. Check compounds and hyphenation: 'Designaufgabe', 'KI-System', 'CRM- und Bestellsysteme', 'rollenspezifisch'.
- Check commas in subordinate clauses and required infinitive constructions; distinguish das/dass and seit/seid.
- Prefer natural German collocations: 'eine Entscheidung treffen', 'Maßnahmen ergreifen', 'Fehler beheben'. Avoid unnecessary nominal chains and literal English syntax.
- Use established technical terms consistently; choose 'Fehlerbehandlung' or 'Wiederherstellung nach einem Fehler' according to actual meaning. Do not conflate determinism with deterministic controls.
- Prefer clear professional German over gratuitous Anglicisms; keep accepted terms such as Tool Calling when useful to the audience.

## English (en)
- Maintain the chosen US or UK spelling convention. Check subject–verb agreement, tense, articles, countability, pronoun antecedents and prepositions.
- Check parallelism in lists, consistent verb forms and modifiers; avoid dangling participles and ambiguous references.
- Prefer idiomatic collocations: 'make a decision', 'conduct an evaluation', 'reach a goal', 'recover from an error'.
- Use articles with singular countable nouns where required: 'a single agent', not 'the single-agent' when referring generically to one agent.
- Distinguish attributive compounds ('single-agent architecture') from noun phrases ('a single agent').
- Avoid overly literal or informal wording in professional prose; preserve appropriate technical vocabulary. Use active voice when it improves clarity, not as an absolute rule.

## Polish (pl-PL)
- Check case government and inflection: 'korzystać z narzędzia' (genitive), 'zarządzać systemem' (instrumental), 'przyglądać się wynikom' (dative).
- Check gender, number and case agreement between nouns, adjectives, pronouns and verbs. Pay attention to masculine-personal plural forms and numeral constructions.
- Distinguish imperfective and perfective aspect: 'sprawdzać' (ongoing/repeated) versus 'sprawdzić' (completed). Preserve intended temporal meaning.
- Use natural Polish word order and information structure rather than copying English or German syntax. Avoid unnecessary explicit personal pronouns.
- Check diacritics (ą, ć, ę, ł, ń, ó, ś, ź, ż), punctuation, spelling of nie, and capitalization. Do not strip diacritics from ordinary prose.
- Prefer natural collocations: 'podjąć decyzję', 'przeprowadzić analizę', 'wyciągnąć wnioski', 'osiągnąć cel'. Avoid calques such as 'adresować problem' where 'rozwiązać problem' or 'zająć się problemem' better matches meaning.
- Keep established technical terms where useful; introduce Polish equivalents consistently. Avoid awkward inflection of foreign abbreviations; use a supporting noun if needed.

## Regression examples from agentic AI presentations
| Language | Problematic expression | Suggested correction |
|---|---|---|
| DE | Ein agentisches KI-System wahrnimmt seine Umgebung. | Ein agentisches KI-System nimmt seine Umgebung wahr. |
| DE | ohne ständisches Prompting | ohne kontinuierliches Prompting |
| DE | von Code orchestrieren (passive label) | durch Code orchestriert |
| DE | Code-steuert (adjectival label) | codegesteuert |
| DE | sandboxete Ausführung | Ausführung in einer Sandbox |
| DE | leichter zu auditen | leichter zu auditieren |
| DE | Fehlerpropagierung | Fehlerfortpflanzung |
| DE | rollspezifische Werkzeug-Rechte | rollenspezifische Werkzeugberechtigungen |
| DE | Governance ist Design-Aufgabe. | Governance ist eine Designaufgabe. |
| DE | Regel: 最小 Autonomie | Regel: minimale Autonomie |
| DE | betonEN / firmenwissen | betonen / Firmenwissen |
| DE | sprachliches Learning-Signal | sprachliches Lernsignal |
| DE | die kleinste Autonomie wählen | das geringste erforderliche Maß an Autonomie wählen |
| EN | Pick the smallest autonomy. | Choose the minimum level of autonomy. |
| EN | standardized hookup of tools and data | standardized integration of tools and data |
| EN | Don't overstay. (speaker instruction) | Keep this section brief. |
| EN | cost and latency expansion | increases in cost and latency |
| PL | dokonać decyzji | podjąć decyzję |
| PL | korzystać z narzędziem | korzystać z narzędzia |
| PL | zarządzać systemu | zarządzać systemem |

Polish examples are illustrative, not observed Qwen4 errors. All corrections are context-dependent; do not perform blind global replacements.

## Execution protocol
1. Inventory all text surfaces: body, headings, tables, captions, notes, charts, diagrams, embedded images and other visible text. Identify language and register per segment. Record inaccessible surfaces.
2. Diagnose independently: read original text segment by segment, identify errors and distinguish mandatory corrections from optional stylistic improvements. Use fresh context or a separate review invocation if available; otherwise disclose that the review is not independent.
3. Correct: preserve intended meaning and technical claims. Use minimal edits for correctness and targeted rewrites for idiomatic quality. Maintain a change log with location, original, replacement and reason.
4. Reintegrate: preserve formatting and structure. If diagram labels are rasterized, edit the original diagram source and render again where possible. If source is unavailable, flag the limitation rather than claiming correction. Never overwrite originals unless explicitly authorized.
5. Re-read the complete final text, not just changed strings. Check all language rules again and inspect for new errors or semantic drift. Verify text actually present in the final artifact. For slides, render and inspect for clipping, overflow and readability if tools permit. Pixel metrics alone do not prove visual or linguistic quality.
6. Report separately: changes implemented, residual language findings, meaning preservation, visual/structural checks, unverified surfaces and limitations. Do not claim native-level quality or zero errors merely because automated checks pass.

## Evaluation and maintenance
For controlled comparisons, use identical source documents, instructions and acceptance criteria; record model, quantization, skill version, elapsed time and review method. Compare independently reviewed error counts by severity and category, including newly introduced errors. Do not use the model's own QA report as ground truth. Add recurring, verified error patterns to this skill only after review; distinguish language rules from preferences and task-specific terminology.

## Reference resources (consult when available)
- German: Rat für deutsche Rechtschreibung (rechtschreibrat.com), Duden (duden.de), IDS grammis (grammis.ids-mannheim.de).
- English: Cambridge Dictionary (dictionary.cambridge.org), Oxford Learner's Dictionaries (oxfordlearnersdictionaries.com).
- Polish: Rada Języka Polskiego (rjp.pan.pl), Wielki słownik języka polskiego PAN (wsjp.pl), PWN (sjp.pwn.pl). Use current orthographic rules for the document date.

These are suggested reference resources, not a claim that they were consulted for this skill. If offline, apply the rules above and flag uncertain cases.

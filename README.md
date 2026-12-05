# Hermes Linguistic Quality Assurance

![Version](https://img.shields.io/badge/version-3.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-experimental-orange)

A multilingual linguistic quality assurance skill for Hermes Agent.
Supports German, English and Polish through structured validation
procedures, language-specific rules and regression checks.

## Why I built this

While working with a locally hosted Qwen4-35B-A3B model through
Hermes Agent, I noticed that certain linguistic errors persisted
even after multiple self-correction attempts.

My initial plan was to use Gemma 4 as a dedicated language editor
alongside Qwen4. Before adding another model, however, I wanted
to find out whether a structured validation procedure could
improve the results of the existing model.

I developed this skill to test that approach.

The initial results were encouraging enough to share the skill
with the Hermes community.

## What the skill does

The skill provides Hermes with:

- Language-specific grammar and style references
- Technical terminology in German, English and Polish
- Context-sensitive rules and counterexamples
- A structured linguistic validation workflow
- Semantic preservation checks
- Regression checks for previously observed errors
- Correction and validation reports

It is intended as a separate quality assurance stage after
content creation, not as part of every ordinary writing task.

The skill is designed for explicit user invocation only.

## How it works

The same language model performs content generation and
linguistic validation. No second model is required by the
workflow.

```mermaid
flowchart TD
    A[Generated Document] --> B[Explicit Skill Invocation]
    B --> C[Content Inventory]
    C --> D[Structural and Lexical Validation]
    E[Language Rules and References] --> D
    D --> F[Rule and Meaning Gate]
    F --> G[Controlled Corrections]
    G --> H[Fresh Review]
    H --> I[Regression and Integrity Checks]
    I --> J[Corrected Document and QA Report]
```

The Meaning Gate instructs the agent to check that linguistic
corrections do not change technical statements, numerical
values, references or the intended meaning.

Original documents should remain unchanged. Corrections are
saved as new versions.

## Initial results

I tested the skill on German and English versions of an
Agentic AI Masterclass presentation, each containing 23 slides,
technical diagrams, scientific references and speaker notes.

| Version | Method |
|---------|--------|
| V1 | Initial generation |
| V2 | First self-correction |
| V3 | Second self-correction |
| V4 | Skill-guided validation |
| V5 | Targeted final refinement of the German version |

The V4 correction report documented 29 linguistic changes
and two metadata adjustments.

Several linguistic issues had survived both previous
self-correction attempts.

### Selected examples

| Before | After |
|--------|-------|
| Ein agentisches KI-System wahrnimmt seine Umgebung | Ein agentisches KI-System nimmt seine Umgebung wahr |
| die kleinste Autonomie wählen | das geringste erforderliche Maß an Autonomie wählen |
| sandboxete Ausführung | Ausführung in einer Sandbox |
| Erholung nach Fehlern | Wiederherstellung nach Fehlern |
| Piloten | Pilotprojekte |

These examples include grammatical errors, terminology issues
and stylistic improvements.

No additional language model was used during the
skill-guided correction.

See the [full case study](docs/CASE-STUDY-QWEN4.md)
for further details.

## Tested environment

| Component | Configuration |
|-----------|---------------|
| Agent | Hermes Agent |
| Model | Qwen4-35B-A3B |
| Quantization | UD-Q6_K |
| Backend | llama.cpp / SYCL |
| GPU | Intel Arc Pro B70, 32 GB |
| CPU | AMD Ryzen 9 7900 |
| RAM | 32 GB DDR5 |
| Context | 139,264 tokens |
| Speculative decoding | MTP |

The skill itself is not tied to this hardware configuration.
Its effectiveness with other models remains to be evaluated.

## Installation

Clone the repository:

```bash
git clone https://github.com/gregorchorobczyk-sudo/hermes-linguistic-quality-assurance.git
```

Copy the skill into the active skill directory of your
Hermes Agent installation using the directory name
`linguistic-quality-assurance`.

Keep `SKILL.md` and the `references/` directory together,
preserving their relative paths.

If an earlier version is installed, back it up outside
the active skill directory before replacing it.

Verify that Hermes recognizes the skill and that ordinary
writing requests do not activate it automatically.

The installation path and activation behavior depend on
your Hermes configuration.

## Usage

Explicitly ask Hermes to activate the skill.

**English**

> Activate the Linguistic Quality Assurance Skill v3.0 and
> apply it to the attached document.

**German**

> Aktiviere den Linguistic Quality Assurance Skill v3.0 und
> wende ihn vollständig auf das Dokument an.

**Polish**

> Aktywuj Linguistic Quality Assurance Skill v3.0 i zastosuj
> go do załączonego dokumentu.

For document editing, I recommend explicitly requesting a
new output version and a correction report.

## Repository structure

```text
SKILL.md       Main instructions and validation procedure
references/    Language rules, terminology and regression patterns
tests/         Test inputs, answer key and evaluation protocol
docs/          Case study and release documentation
```

## Limitations

This is an experimental skill, not a validated grammar engine.

The initial evaluation was sequential, and some of the
previously observed errors were incorporated into the skill.
The results therefore demonstrate improvements on the tested
documents, not generalization to unseen content.

The fresh review stage uses the same model and does not
constitute independent validation.

German and English were evaluated in the initial case study.
Polish reference modules are included but have not yet
undergone an equivalent evaluation.

A controlled comparison with Gemma 4 has not been performed.
The current results do not establish that the skill can
generally replace a specialized language model.

The workflow avoids the need for a second model instance,
but requires additional inference time and context.

Explicit activation and non-destructive editing are
instruction-level requirements. Their enforcement depends
on the agent and its configuration.

## Next steps

The next experiment will compare:

- Qwen4 without the skill
- Qwen4 with the skill
- Gemma 4 without the skill
- Gemma 4 with the skill

The comparison should use identical, previously unseen
test inputs and comparable inference budgets.

Relevant metrics include error detection precision and recall,
newly introduced errors, semantic preservation and inference cost.

See the [evaluation protocol](tests/protocol.md).

## Contributing

Feedback, independent test results, language-specific
corrections and additional regression examples are welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

This project originated from my practical work with local
language models and Hermes Agent. The skill and its documentation
were developed with AI assistance through iterative testing
and human-directed review.

This is an independent community project and is not officially
affiliated with Nous Research or the Qwen team.

## License

[MIT License](LICENSE)

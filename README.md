# Hermes Linguistic Quality Assurance

![Version](https://img.shields.io/badge/version-3.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Languages](https://img.shields.io/badge/languages-DE%20%7C%20EN%20%7C%20PL-blue)
![Hermes](https://img.shields.io/badge/agent-Hermes-purple)
![Qwen4](https://img.shields.io/badge/tested%20with-Qwen4--35B--A3B-blue)

## Overview

A structured, multilingual linguistic quality assurance skill
for Hermes Agent, designed to improve the grammatical accuracy,
idiomatic expression, terminology and stylistic quality of
LLM-generated content.

Instead of introducing an additional language model for
linguistic correction, this project explores how procedural
memory, structured reference knowledge and systematic validation
can improve the utilization of an existing model's capabilities.

> Model capability does not necessarily equal capability utilization.

The skill was initially evaluated with a locally hosted
Qwen4-35B-A3B model.

## Motivation

Local AI systems frequently operate under hardware constraints.

A common approach to improving linguistic quality is to introduce
a second, specialized language model responsible for grammar
and stylistic correction.

This project investigates an alternative:

**Can structured procedural knowledge reduce the need for
additional model specialization?**

The initial experiment demonstrated that several persistent
linguistic errors could be resolved through a dedicated Hermes
skill, without introducing a second language model.

## Key Features

- Multilingual linguistic validation
- German, English and Polish reference modules
- Explicit user-controlled activation
- Eight-stage validation workflow
- Language-specific grammatical rules and counterexamples
- Context-sensitive error detection
- Technical terminology management
- Semantic preservation through a Meaning Gate
- Linguistic regression testing
- Document integrity validation
- Auditable correction and coverage reports
- No additional language model required
- No automatic modification of the skill

## Supported Languages

| Language | Code | Evaluation status |
|----------|------|-------------------|
| German | DE | Initial case study completed |
| English | EN | Initial case study completed |
| Polish | PL | Reference module available; further evaluation required |

Mixed-language documents are supported through
language-specific segment routing.

## Architecture

The skill separates content generation from linguistic
quality assurance.

```mermaid
flowchart TD
    A[User Request] --> B[Hermes Agent]
    B --> C[Primary Language Model]
    C --> D[Generated Artifact]
    D --> E[Explicit Skill Invocation]
    F[Linguistic Reference Modules] --> E
    G[Procedural Knowledge] --> E
    H[Regression Rules] --> E
    E --> I[Structured Linguistic Validation]
    I --> J[Corrected Artifact]
    I --> K[Quality Assurance Report]
```

The primary language model remains responsible for both
content generation and linguistic validation.

The skill provides the procedural framework necessary
to perform validation systematically.

## Validation Pipeline

```mermaid
flowchart TD
    A[1. Content Inventory]
    A --> B[2. Structural Validation]
    B --> C[3. Lexical Validation]
    C --> D[4. Rule and Meaning Gate]
    D --> E[5. Controlled Corrections]
    E --> F[6. Fresh Review]
    F --> G[7. Regression and Integrity Tests]
    G --> H[8. Final Delivery and QA Report]
```

### Meaning Gate

Linguistic improvements must not unintentionally alter:

- Technical statements
- Factual information
- Numerical values
- Citations and references
- Terminology
- Modality and uncertainty
- Document structure
- Intended meaning

The skill distinguishes grammatical errors from stylistic
preferences and factual concerns.

## Initial Case Study: Qwen4-35B-A3B

The initial evaluation involved two independently generated
Agentic AI Masterclass presentations in German and English.

Each presentation contained 23 slides, technical diagrams,
scientific references and speaker notes.

Two conventional self-correction iterations improved the
presentations but failed to eliminate several persistent
linguistic errors.

The introduction of the Linguistic Quality Assurance Skill
resulted in 31 documented corrections, including linguistic
improvements and metadata adjustments.

### Experimental Progression

| Version | Method |
|---------|--------|
| V1 | Autonomous content generation |
| V2 | First conventional self-correction |
| V3 | Second conventional self-correction |
| V4 | Skill-guided linguistic validation |
| V5 | Targeted final refinement of the German presentation |

### Selected Correction Examples

| Before | After |
|--------|-------|
| Ein agentisches KI-System wahrnimmt seine Umgebung | Ein agentisches KI-System nimmt seine Umgebung wahr |
| die kleinste Autonomie wählen | das geringste erforderliche Maß an Autonomie wählen |
| sandboxete Ausführung | Ausführung in einer Sandbox |
| Erholung nach Fehlern | Wiederherstellung nach Fehlern |
| Piloten | Pilotprojekte |

Several of these errors had survived previous
self-correction iterations.

No additional language model was used during the
skill-guided validation.

Read the full [Qwen4 Case Study](docs/CASE-STUDY-QWEN4.md).

## Local Inference Environment

| Component | Configuration |
|-----------|---------------|
| Agent framework | Hermes Agent |
| Language model | Qwen4-35B-A3B |
| Quantization | UD-Q6_K |
| Inference backend | llama.cpp / SYCL |
| GPU | Intel Arc Pro B70 |
| VRAM | 32 GB |
| CPU | AMD Ryzen 9 7900 |
| System RAM | 32 GB DDR5 |
| Context window | 139,264 tokens |
| Speculative decoding | MTP |

The skill is designed to be model-independent.
Compatibility and effectiveness with other models
remain subject to further evaluation.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/gregorchorobczyk-sudo/hermes-linguistic-quality-assurance.git
```

### 2. Install the skill

Locate the active skill directory of your Hermes Agent
installation.

Install the repository's skill files under the canonical
skill name:

```text
linguistic-quality-assurance
```

Preserve the relative directory structure, particularly
the `references/` directory.

If an earlier version exists, back it up outside the
active skill discovery directory before replacing it.

The exact installation location depends on your
Hermes Agent configuration.

### 3. Verify activation behavior

Confirm that Hermes recognizes the skill and that
ordinary drafting, translation and proofreading
requests do not activate it automatically.

Where supported, configure manual-only skill routing.

The skill's instructions define an explicit activation
gate, but host-level enforcement must be verified
on each installation.

## Usage

The skill is intentionally designed for explicit
invocation only.

### English

```text
Activate the Linguistic Quality Assurance Skill v3.0
and apply it to the attached document.
```

### German

```text
Aktiviere den Linguistic Quality Assurance Skill v3.0
und wende ihn vollständig auf das Dokument an.
```

### Polish

```text
Aktywuj Linguistic Quality Assurance Skill v3.0
i zastosuj go do załączonego dokumentu.
```

### Advanced Example

```text
Activate the Linguistic Quality Assurance Skill v3.0.

Execute all eight validation stages.

Preserve the original technical meaning, factual
statements, citations and document structure.

Do not use additional language models.

Save the corrected artifact as a new version and
provide a complete correction and validation report.
```

## Repository Structure

```text
hermes-linguistic-quality-assurance/
├── SKILL.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── references/
│   ├── universal.md
│   ├── german.md
│   ├── english.md
│   ├── polish.md
│   ├── terminology.md
│   ├── workflow.md
│   ├── validation.md
│   ├── artifacts.md
│   ├── error-library.md
│   ├── regression-v3.md
│   ├── resources.md
│   └── legacy-v1.md
├── tests/
│   ├── protocol.md
│   ├── inputs.md
│   └── answer-key.md
└── docs/
    ├── CASE-STUDY-QWEN4.md
    ├── RELEASE-NOTES.md
    └── ORIGINAL-SHA256.txt
```

## Design Principles

### Explicit Activation

Linguistic validation is a separate, user-controlled
quality assurance stage.

The skill must not interfere with ordinary content
generation or creative workflows.

### Semantic Integrity

Corrections must preserve the intended meaning and
technical accuracy of the original artifact.

### Non-Destructive Editing

Original documents must remain unchanged.
Corrected artifacts are saved as new versions.

### Transparency

The agent reports actual corrections, validation coverage,
remaining issues and model or tool usage.

### Maintainability

Linguistic rules, terminology and validation procedures
are stored in human-readable Markdown files.

Proposed improvements require review rather than
automatic modification of the skill.

### Resource Efficiency

The workflow does not require additional model weights
or a second dedicated inference instance.

Additional inference time and context consumption
are still required for validation.

## Evaluation and Research Roadmap

A controlled comparison is planned:

| Configuration | Status |
|---------------|--------|
| Qwen4 without Skill | Initial observations available |
| Qwen4 with Skill | Initial case study completed |
| Gemma 4 without Skill | Planned |
| Gemma 4 with Skill | Planned |
| Other local language models | Planned |

Future evaluation metrics include:

- Error detection precision and recall
- F1 score
- Newly introduced errors
- Semantic preservation
- Idiomatic language quality
- Generalization to unseen documents
- Token consumption
- Inference time
- Hardware resource requirements

See the [Evaluation Protocol](tests/protocol.md).

The test answer key must remain inaccessible to the
model during evaluation.

## Limitations

This project is experimental.

The initial case study is not a standardized scientific
benchmark. The evaluation was sequential, and the skill
incorporated error patterns observed during earlier
correction iterations.

Consequently, the current results demonstrate practical
improvement but do not establish generalization to
unseen documents.

The project does not claim that Qwen4 with this skill
is universally superior to Gemma 4 or other specialized
language models.

The skill is not a substitute for professional linguistic
review where accuracy is critical.

Host-level activation behavior and cross-model
compatibility require independent verification.

The original package checksums document the initial
skill distribution. Public documentation may evolve
independently of the tested validation logic.

## Contributing

Contributions are welcome, particularly in the areas of:

- Language-specific grammatical rules
- Context-sensitive counterexamples
- Technical terminology
- Independent evaluation datasets
- Cross-model compatibility
- Linguistic regression tests
- Hermes Agent integration

Please distinguish verified linguistic errors from
stylistic preferences and provide contextual examples
when proposing new rules.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Related Project

[Hermes Agent by Nous Research](https://github.com/NousResearch/hermes-agent)

This is an independent community project and is not
officially affiliated with Nous Research or the Qwen team.

## Development

This project was developed through iterative,
AI-assisted experimentation and human-directed
quality assessment.

## License

Released under the [MIT License](LICENSE).

## Final Thought

> Before adding another model, it may be worth asking
> whether the existing model needs more capability,
> or simply a better procedure for applying the
> capability it already has.

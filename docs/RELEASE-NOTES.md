# v3.0.0 — Rule-Guided Linguistic Validation

Experimental first public release. The original 17 Markdown files are preserved byte-for-byte, including the original README, reference modules and starter tests. Additional documentation is provided in this directory. The repository's existing MIT LICENSE should be retained.

## Installation and use
Copy the original skill files into the actual Hermes skill directory under `linguistic-quality-assurance`. Back up any existing version outside active skill discovery. Confirm registration using your installed Hermes version. Keep evaluation answer keys outside the active model context. Do not copy repository documentation into the runtime skill if it is not needed.

Explicit invocation: “Run the Linguistic Quality Assurance skill v3.0 on this document. Preserve meaning, citations and layout, save a new version, and report actual validation coverage.”

Manual-only activation is an instruction, not a proven host-level enforcement mechanism. Test ordinary drafting and proofreading as negative controls. Do not grant extra tools or network access solely for this skill.

## Limitations
The skill is prompt-based guidance, not a deterministic grammar checker. It can miss errors or introduce new ones. Review outputs before publication. No controlled comparison with Gemma 4 has been completed. Polish support is not yet evaluated on comparable documents. The reference links are suggested authorities, not independently verified citations. The included starter tests are illustrative, not a validated benchmark. The historical legacy module is retained for provenance, not runtime use.

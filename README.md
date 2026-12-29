# ai-security-skills

> **For authorized security testing and defensive research only. Do not use against systems you do not own or have explicit permission to test.**

AI security skills, prompts and workflows for authorized testing and defensive research.

This repository collects AI security skills, prompts, and workflows — including a code auditing skill — that help practitioners review code, reason about vulnerabilities, and document defensive findings in a structured, reviewable way.

## What each skill should specify

Every skill in this repository should clearly state:

- **Purpose** — what the skill is for and what problem it helps solve.
- **Inputs / outputs** — what it takes in (for example, source code, configuration, or logs) and what it produces (for example, findings, summaries, or remediation notes).
- **Authorization boundary** — the scope in which it may be used, limited to systems you own or have explicit permission to test.
- **Human review requirement** — what a person must verify before acting on the output. AI-generated findings are drafts, not conclusions, and must be reviewed by a qualified human.

## Repository layout

- `skills/` — individual, self-contained AI security skills, such as the code auditing skill, each with its purpose, inputs/outputs, authorization boundary, and human review requirement.
- `prompts/` — reusable prompts for security review, threat modeling, and defensive analysis.
- `workflows/` — step-by-step workflows that combine skills and prompts for authorized testing and defensive research.
- `examples/` — sanitized, synthetic examples showing how a skill or workflow is used, with no real target information.

## Content rules

- No credentials, secrets, tokens, or keys are included in this repository.
- No real target information is included; examples must be sanitized or synthetic.
- No unreviewed download-and-execute logic is included. Anything that fetches or runs external code must be reviewed by a human first and documented explicitly.

## License

MIT — see [LICENSE](LICENSE) for details.

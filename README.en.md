[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Duzey** · Program: Cohort 4 (LSY-04) (`LSY04-E18`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Prompt & Workflow Regression Testing Skill

A local regression-testing harness for iterating on LLM prompts, model swaps, or tool-calling workflows. Given repeated run records across frozen task suites (`assets/`, `examples/from-raw/`), it grades answer correctness, tool-parameter validity, honest failure reporting, variability across repeats, latency, and cost to determine whether a candidate version justifies replacing the baseline.

## Key Highlights

- Grades frozen task suites locally across multiple prompt/workflow versions without embedding live LLM calls in the scorer.
- Tracks answer accuracy, tool-call schema conformance, repeat-run variance, latency, and token/cost deltas.
- Ships with prompt fixtures (`assets/prompt-v1..v3.txt`, negative controls), raw-run replay examples, and pytest suite.

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `assets/`
- `examples/`
- `references/`
- `scripts/`
- `tests/`
- `.gitattributes`
- `.gitignore`
- `LICENSE`
- `pyproject.toml`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`
- `start.py`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Caller-supplied JSONL run logs and frozen task-suite definitions (`examples/from-raw/` and `assets/` contain reproducible fixtures).
- **Assumptions**: User-defined rubric checks and repeated sample sizes sufficiently reflect operational quality and variance on the target workflow.
- **Parameters**: Task-suite rules, minimum repeat count, regression tolerance thresholds, and cost/latency comparison metrics.
- **Limitations**: Evaluates supplied execution records only; cannot catch regressions outside the frozen task suite or guarantee behavior on unseen edge inputs.
- **Risk Boundary**: Engineering evaluation utility for AI research workflows; passing local regressions does not certify downstream financial or trading correctness.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Duzey** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).

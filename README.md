# Customer Research Skill

`customer-research` is a Codex skill for researching a company or target account from two complementary angles:

- a sales and account-planning view
- a business and strategy view

It is designed for requests such as customer research, account planning, stakeholder mapping, internal collaboration mapping, upstream/downstream ecosystem analysis, sales breakthrough planning, and role-specific discovery question preparation.

## What It Produces

When the user asks for a broad customer research deliverable, the skill defaults to a complete package:

1. A sales-oriented account report
2. A business and strategy report
3. A comparison of the two perspectives
4. A set of breakthrough entry points
5. Role-specific discovery questions after the main analysis

When the user asks for a narrower output, the skill can also scope down to only one part, such as:

- only the sales report
- only the strategy report
- only stakeholder or collaboration mapping
- only upstream/downstream mapping
- only breakthrough entry points
- only role-specific questions

## Good Trigger Examples

Chinese:

- `做客户调研`
- `写客户报告`
- `梳理经营挑战`
- `梳理协作链条`
- `梳理上下游`
- `找销售切入点`
- `准备客户拜访问题`

English:

- `research this customer`
- `prepare an account plan`
- `map stakeholders`
- `analyze this company's operating challenges`
- `draft discovery questions for the CIO`

## Research Style

The skill is built around a few strict rules:

- separate public facts, inference, and items to validate
- use absolute dates for time-sensitive information
- avoid guessing when reliable public data is unavailable
- ground key claims in sources
- focus on business meaning and next actions, not just background description

## Repository Layout

```text
customer-research-skill/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── output-spec.md
    ├── research-standards.md
    ├── role-question-patterns.md
    └── sales-method-playbook.md
```

## Install

Place this folder in your Codex skills directory, typically:

```bash
~/.codex/skills/customer-research
```

If you already have a local skills workflow, copy or sync the repository contents into the folder where Codex discovers your skills.

## Use

Example prompts:

```text
Use $customer-research to research this company and produce both reports.
```

```text
Use $customer-research to map this customer's stakeholders and identify sales breakthrough entry points.
```

```text
Use $customer-research to prepare discovery questions for a COO and CIO meeting.
```

## Notes

- The machine-readable skill definition lives in [SKILL.md](./SKILL.md).
- The reference files in [`references/`](./references/) hold reusable research, reporting, and questioning patterns.
- This repository README is for human readers on GitHub; the skill behavior itself is defined by the skill files.

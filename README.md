# Claude Skills

A collection of custom skills for [Claude Code](https://claude.com/claude-code) — Anthropic's CLI for Claude.

## Available Skills

| Skill | Description |
|---|---|
| [vcf-research](vcf-research/) | Research VMware Cloud Foundation 9 and its ecosystem (vSphere 9, vSAN 9, NSX 9, VKS, VCFA, VCF Operations) using Broadcom TechDocs and trusted community blogs |
| [excalidash-diagrams](excalidash-diagrams/) | Compose architecture, topology, equipment faceplate, cabling and rack diagrams in ExcaliDash with readable styles, parameterized recipes, PNG/SVG exports and PowerPoint refresh workflows |

## What Are Skills?

Skills are reusable prompt packages (`.skill` files) that extend Claude Code with domain-specific knowledge and workflows. Each skill lives in its own directory and contains:

- `SKILL.md` — The skill definition (trigger conditions, instructions, and context)
- `references/` — Supporting materials (source catalogs, templates, examples)

## Installation

To use a skill, install it in Claude Code:

```
claude install-skill /path/to/skill-directory
```

Or reference it directly from this repo.

## Adding a New Skill

1. Create a new directory named after your skill
2. Add a `SKILL.md` with frontmatter (`name`, `description`) and instructions
3. Optionally add a `references/` folder for supporting files
4. Submit a PR or push to `main`

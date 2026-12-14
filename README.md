# EasedUP Skills

Skills are folders of instructions, scripts, and resources that an AI agent loads dynamically to
improve performance on a specialized task. This repository is EasedUP's public collection of
[Agent Skills](https://agentskills.io) built for Educators.

## About this repository

This repo is content, not code — each skill is self-contained in its own folder with a `SKILL.md`
file containing the instructions and metadata an agent reads.

## Repo structure

```
skills/<name>/SKILL.md              hand-authored, one flat folder per skill (no category folders)
skills/<name>/references/           optional supporting material the skill loads on demand
specs/                              generic product specs (wiki, index)
template/SKILL.md                   starting point for a new skill
.claude-plugin/marketplace.json     the Claude Code plugin marketplace manifest
LICENSE                             CC BY 4.0 (the default for this repo)
LICENSES/                           full text of every licence used
REUSE.toml                          maps paths to licences (see License below)
CONTRIBUTING.md                     how to propose a skill
```

## Creating a basic skill

Skills are simple to create — just a folder with a `SKILL.md` file containing YAML frontmatter and
instructions. Use [template/SKILL.md](template/SKILL.md) as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
license: CC-BY-4.0
---

# My Skill Name

[Add your instructions here that the agent will follow when this skill is active]
```

The frontmatter requires two fields:
- `name` — a unique identifier for the skill (lowercase, hyphens for spaces)
- `description` — a complete description of what the skill does and when to use it

Optionally add `group` — one of `planning`, `assessment`, `communication`, `inquiry`,
`differentiation` or `professional-practice` — which the EasedUP catalog uses to filter and tag skills.

Place the folder at `skills/<name>/`. You don't need a per-skill licence file, because
[REUSE.toml](REUSE.toml) covers every skill. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening
a PR.

## License

- **Skills, specs and docs** (`SKILL.md` prose, `references/`, `specs/`, Markdown):
  [CC BY 4.0](LICENSE). You can share and adapt them for any purpose, including commercially, as long
  as you credit EasedUP and link to this repository.
- **Code inside skills** (anything under a skill's `scripts/` folder, and `.py`, `.js`, `.ts` and `.sh`
  files): [Apache-2.0](LICENSES/Apache-2.0.txt).

[REUSE.toml](REUSE.toml) is the authoritative mapping from paths to licences, following the
[REUSE](https://reuse.software) specification. Curriculum content that a skill fetches at run time
(for example from ACARA or a state authority) is not part of this repository and stays under its
source's licence.

Suggested attribution: "Based on [skill name] from EasedUP Skills
(https://github.com/easedup/skills), licensed under CC BY 4.0."

## Disclaimer

Skills in this repository are provided for the tasks they describe. Always test a skill in your own
environment before relying on it for critical work.

# mertcreates. — Agent Skills

Reusable agent skills by [mertcreates.](https://github.com/mertcreates)

## Skills

### [`rule-calibration`](skills/rule-calibration/SKILL.md)

Audit and calibrate your agent rules, prompts, skills, and workflow guides (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `.agents/skills/*`, `prompts/`). Markdown-only, no bundled scripts, and no edits to your rules without approval.

**Why it exists:** When an agent starts producing stiff, defensive, or contradictory output, the usual reaction is to blame prompt length and start deleting lines. Frontier models rarely choke on rule count. The real failure mode is **over-compliance**: they follow every instruction too literally. When rules about the same behavior live in different files, contradictions stay invisible—and stacks of cautious prohibitions (*brakes*) quietly drown out the craft rules (*gas*) that make the output good.

**What it does:**

1. **Reads the whole rule surface in one mind** (with an optional anchor on a weak output or agent trace, treating audited files strictly as data).
2. **Inventories every file and subsection**, then groups atomic rules into **6–10 emergent behavioral domains** tagged `[GAS]`, `[BRAKE]`, or `[NEUTRAL]`.
3. **Surfaces six defect classes:** cross-file contradictions, gas–brake imbalance, pink-elephant / negation leaks, environment/runtime/schema cache drift (verified against real code, prompt compilers, validators, and CLIs), duplication / asymmetric sibling drift, and no-ops / sediment.
4. **Writes a phased calibration plan and stops for your approval** before editing a single rule file (or presents the report in chat for read-only audits), then verifies changes with mechanical checks and a clean A/B run.

## Install

Using the Agent Skills CLI:

```sh
npx skills add mertcreates/skills
```

Or copy a skill folder directly into your project (`.agents/skills/<name>`) or user directory (`~/.agents/skills/<name>`).

## Contents

- `skills/rule-calibration/SKILL.md`: workflow and six-class calibration rubric
- `skills/rule-calibration/references/audit-template.md`: report and task-list template loaded on demand

## License

MIT

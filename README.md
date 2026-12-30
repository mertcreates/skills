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

### [`architecture-council`](skills/architecture-council/SKILL.md)

Run a blind, read-only multi-model council with one shared objective and synthesize code-verified deltas in the active agent. Markdown-only, read-only during review, and no edits to your repo without approval.

In multi-provider orchestrators like T3 Code, it runs distinct model families automatically; in single-provider setups, it falls back to local CLIs, distinct model tiers, or a copyable brief you can paste into external models.

**Why it exists:** Asking one model to critique a complex RFC, spec, or architecture plan anchors you to its blind spots—and assigning artificial reviewer personas inside one model mostly manufactures theater. Real diversity comes from distinct model families answering the exact same neutral objective blind, paired with an active agent that treats consensus as a signal rather than proof and checks every claim against your actual code.

**What it does:**

1. **Frames one neutral objective from your workspace** and lets you pick `2`, `3`, or `4+` live models in one multi-select turn (or switches to your environment's fallback path).
2. **Sends the exact same read-only, blind brief in parallel** to every member, reading your live working tree including uncommitted drafts.
3. **Checks every claim and suggested fix directly against your repo files** (`Consensus ≠ Truth`), ranking by verified evidence over vote count and logging false alarms instead of dropping them silently.
4. **Stops at the decision gate** with undisputed fixes (`U1..Un`) and decision options (`D1..Dn`) paired with small concrete examples; once you approve, it applies them in one pass and reports a **Decision Transfer Table** (`file:line`).

## Install

Using the Agent Skills CLI:

```sh
npx skills add mertcreates/skills
```

Or copy a skill folder directly into your project (`.agents/skills/<name>`) or user directory (`~/.agents/skills/<name>`).

## Contents

- `skills/rule-calibration/SKILL.md`: workflow and six-class calibration rubric
- `skills/rule-calibration/references/audit-template.md`: report and task-list template loaded on demand
- `skills/architecture-council/SKILL.md`: four-phase blind council and delta-synthesis workflow
- `skills/architecture-council/references/member-brief.md`: neutral blind member brief template loaded on demand
- `skills/architecture-council/references/synthesis-template.md`: code-verified delta synthesis and transfer table template loaded on demand
- `skills/architecture-council/references/edge-cases.md`: fallback modes, non-sandbox checks, manual handoff, multi-section, and Round-2 rules loaded on demand

## License

MIT

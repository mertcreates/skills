# Audit Report Template (`rule-audit-tasks.md`)

Use this structure when writing the persistent calibration file (or chat-only report) in Phase 4. Adapt headings and prose to the user's conversation language, and follow the repository's own typography and style rules (for example, punctuation or heading-case conventions if the repo enforces them).

```markdown
# Rule Calibration Inventory, Categorization & Contradiction Map

Brief 2-line scope summary: which corpus was audited, why, and the guiding principle
(diagnose before trimming; weigh over-compliance, competing signals, missing guidance, and context pressure by evidence).

## Observed Evidence Anchor *(omit section if no output/trace was supplied)*

- **Source:** `<output path or thread link>`
- **Observed symptoms:**
  - `<concrete failure 1>`
  - `<concrete failure 2>`

---

## Step 1 · Audited File & Subsection Inventory

Group by role/layer (e.g. Core Prompt/Rule Files vs. Skills, Launchers & Reference Docs). List every file and its real subsections:

- [ ] **1. [<filename>](relative/path.md)** *(scope / loaded by which roles)*
  - `<section 1>`
  - `<section 2>`

---

## Step 2 · Behavioral Categorization (`GAS / BRAKE / NEUTRAL`)

Legend:
- `[GAS]` — Drives energy, curiosity, depth, or initiative.
- `[BRAKE]` — Restricts, guards, or narrows behavior.
- `[NEUTRAL]` — Structural contract, format, CLI, or schema spec.

### Domain 1 (`D1`) · <Behavioral Domain Name>
- `[GAS]` `file.md §section`: <concise atomic rule>
- `[BRAKE]` `other.md §section`: <concise atomic rule>
- `[NEUTRAL]` `tasks.md §section`: <concise atomic rule>

*(Repeat for all 6–10 emergent behavioral domains, grouped strictly by behavior rather than filename.)*

---

## Step 3 · Contradiction, Imbalance & Drift Map (`C1..Cn`)

Defect classes: `Contradiction`, `Gas-Brake`, `Pink-Elephant`, `Cache-Drift`, `Duplication`, `No-op/Sediment`.
Evidence tiers: `Verified` (code/CLI/schema proven), `Structural` (competing signals present), `Hypothesis` (behavioral risk to test via traces or A/B).

*(Replace the two illustrative examples below with real repo findings.)*

| ID | Class | Evidence | Domains | Colliding Files | Concrete Issue & Recommended Root Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`C1`** | `Contradiction` | `Structural` | `D1`, `D4` | `AGENTS.md §Style` ↔ `skills/review/SKILL.md §Tone` | `AGENTS.md` asks for direct, curiosity-led titles while `review/SKILL.md` flags any title that does not summarize every subsection, causing reviewers to flatten strong headlines. Align `review/SKILL.md` to explicitly preserve curiosity-led titles. |
| **`C2`** | `Cache-Drift` | `Verified` | `D3` | `docs/workflow.md §CLI` ↔ `scripts/render.py` | Workflow doc tells agents to run `python -S scripts/render.py`, which disables `site-packages` and breaks third-party imports in `render.py`. Remove `-S` for commands that depend on installed packages. |

---

## Step 4 · Phased Calibration Plan

- [ ] **Phase 1 · Critical Contradictions & Verified Cache Drift (`C1`, `C2`, ...):** <1-line summary>
- [ ] **Phase 2 · Gas–Brake & Voice Alignment (`C...`):** <1-line summary>
- [ ] **Phase 3 · Deduplication & Sediment Cleanup (`C...`):** <1-line summary>
- [ ] **Phase 4 · Clean A/B Verification:** Run existing mechanical checks + one fresh, uncontaminated A/B comparison on an existing challenging benchmark item.
```

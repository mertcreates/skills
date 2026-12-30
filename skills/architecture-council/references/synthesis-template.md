# Architecture Council — Delta Synthesis & Transfer Template

Load this template in Phase 3 (and Section 6 in Phase 4 when updating repo artifacts). Write the report in the **user's conversation language**, keeping findings deduplicated and grounded in verified citations (`file:line` for repo files, or inline section/quote/diff-hunk references for greenfield briefs).

Template guidance before writing:
- Move refuted-only claims to Section 3 (`Filtered False Alarms`) rather than keeping them in Section 1 or 2.
- Omit any empty section (Sections 1–5) instead of printing empty boilerplate. Only use the clean-pass format when at least `1` member completed and zero actionable defects, undisputed fixes, decisions, or open `Unverified` claims remain: present the header, an honest summary (`"No concrete defects reported by members"` + scope checked), and Section 3 if any alarms were refuted.
- In single-family fallback mode, label convergent findings in Section 1 as `same-family repetition` rather than independent cross-family consensus.
- List every genuine unresolved trade-off in Section 5; if many survive, group tightly coupled choices or split the decision turn rather than dropping or auto-resolving any.

```markdown
# Architecture Council Delta Synthesis (<SESSION_OR_SECTION_LABEL>)

**Shared Objective:** <SHARED_OBJECTIVE>
**Council:** <Member 1 (Provider · Model)> | <Member 2 (Provider · Model)> | ...
**Mode:** <Cross-family | Single-family fallback (<tiers | blind variance>)> · <Orchestrator | Local CLI | Manual handoff> [· <Inherited context | Prompt-only read-only>] [· Reduced roster: <dropped seat & reason>]
**Status tags:** `Verified` (confirmed in code/spec/draft) · `Trade-off` (real design choice) · `Unverified` (factual/runtime/external claim needing an external or runtime check) · `Refuted` (disproved by actual files/draft)

---

## 1. Consensus & Shared Trade-offs

Deduplicated findings or real architectural trade-offs raised by multiple members and checked against actual artifacts. Cite `file:line` (or inline section/diff-hunk reference) and note which members converged (in single-family mode, tag as `same-family repetition`).

- **`[CRITICAL | MEDIUM | LOW]` <Short title>** (`Verified`, caught by <Members>) — <Concrete mechanism, citation, and—if `Unverified`—what check settles it; reference `U#` or `D#` below>.

---

## 2. Divergence & Single-Member Catch Matrix

Rank by verified evidence strength (a `Verified` single-member catch outweighs an unverified majority concern).

| Topic | Member 1 (<Model>) | Member 2 (<Model>) | ... | Verification & Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| <Topic> | <Stance / catch> | <Stance / silent> | ... | **`Verified`** (`file:line` or section ref) — <Impact & trade-off; reference `U#` or `D#`> |

---

## 3. Filtered False Alarms

Brief transparency log of claims disproved by real files or the authoritative draft so nothing disappears silently.

- **<Member> · <Claim summary>** → `Refuted` by `file:line` (or inline section/quote) (<1-line factual correction>).

---

## 4. Undisputed Fixes *(for approval)*

Verified, unambiguous, zero-trade-off fixes ready for selective or full approval. Give each substantive fix an ID (`U1..Un`) with severity and citation; group minor mechanical cleanups (typos, stale paths, missing cross-references) under one compact ID when helpful. Apply only after explicit user approval.

- **`U1` `[CRITICAL | MEDIUM]`** (`file:line` or section ref): <Concrete verified fix>.
- **`U2` `[LOW]`** (`file:line` or section ref): <Compact mechanical cleanup>.

---

## 5. Decisions Needed

Crisp decisions requiring user judgment.

### D1. <Decision question>
- **Option A — <Label> (Recommended):** <1-line rationale>. *Example:* <1–2 sentence concrete scenario or tiny interface/state snippet>.
- **Option B — <Label>:** <1-line rationale>. *Example:* <1–2 sentence concrete scenario or tiny interface/state snippet>.
```

---

## 6. Decision Transfer Table *(Phase 4 — After Applying Approved Decisions & Fixes)*

Present this table after landing approved `D#` decisions and `U#` fixes and running post-edit checks.

```markdown
## Decision Transfer Verification

| Approved Decision / Fix | Applied At | Post-Edit Check |
| :--- | :--- | :--- |
| **D1 · <Chosen option>** | `path/to/spec.md:42-58`, `path/to/plan.md:110` | Verified (`<lint / link / test / stale-term scan result>`) |
| **U1 · <Applied fix>** | `path/to/spec.md:14` | Verified (`<check result>`) |
```

# Architecture Council — Edge Cases, Fallbacks & Advanced Modes

Load this reference only when the active run encounters one of the branches below.

## 1. Non-Multi-Family & Local / Manual Fallbacks

- **Single-family or single-provider harness** (including a multi-provider orchestrator where only one model family is active): disclose the limitation plainly rather than labeling same-family runs cross-family. Present `<SHARED_OBJECTIVE>` alongside the live options available in that single confirmation turn: distinct model tiers, independent blind variance runs, user-approved local model CLIs, or manual brief handoff.
- **Uniform execution:** Keep all seats on one execution mode—either all seats run via automated tools/CLIs, or use manual brief handoff for all seats when involving external browser/chat models.
- **No delegation tools and no local model CLIs:** State plainly that automated blind execution is unavailable here and offer manual brief handoff—never role-playing multiple models inside one session.
- **Single-family synthesis disclosure:** Label convergent findings in Section 1 of [`synthesis-template.md`](synthesis-template.md) as `same-family repetition` rather than independent cross-family consensus, and reflect actual isolation/diversity in the `**Mode:**` header.

## 2. Isolation & Non-Sandboxed Workspace Integrity

- **Context & sandbox disclosure:** Check whether child tasks start with fresh isolated context (vs. inheriting parent conversation history) and whether native read-only/sandbox mode is supported. Disclose `Inherited context` or `Prompt-only read-only` in Phase 1 confirmation and in the synthesis `**Mode:**` header.
- **Pre/post working-tree check (when native read-only sandbox is unavailable):** Before launching automated members on a shared workspace, snapshot working-tree state (`git status --porcelain` and `git diff --stat`, or target file hashes outside git). Compare again after members return; if any file changed unexpectedly (read-only breach or mid-review edit), pause and alert the user before synthesizing.

## 3. Embedded Artifacts, Greenfield Briefs & Manual Handoff

Use `<ARTIFACT_UNDER_REVIEW>...</ARTIFACT_UNDER_REVIEW>` inside [`member-brief.md`](member-brief.md) whenever members cannot read the authoritative working tree directly (isolated checkout lacking uncommitted drafts, greenfield draft with no repo files yet, or manual handoff to external models without workspace access):

- **Minimal scope & redaction:** Include only the minimal authoritative files/excerpts needed for `<SHARED_OBJECTIVE>`, redacting secrets or sensitive data, and surface the exact external-sharing scope during Phase 1 confirmation. If target files are too large to inline, give the user an explicit attachment list alongside the brief.
- **Precedence & tag neutralization:** Keep the literal `<ARTIFACT_UNDER_REVIEW>` / `</ARTIFACT_UNDER_REVIEW>` tags intact, include the precedence bullet (inline artifact supersedes any older copy on disk), and neutralize any accidental closing tag inside pasted text (`</ARTIFACT_UNDER_REVIEW>` → `<\/ARTIFACT_UNDER_REVIEW>`).
- **Copyable manual-handoff block:** Omit `<BLIND_FILES>` and adapt/omit local workspace-inspection lines when external models lack workspace access. Wrap the entire filled brief in `~~~~` (or a backtick fence longer than any fence inside), end the turn, and wait for the user to paste each external model's response with its model label.

## 4. Async Collection, Concurrency Caps & Seat Failures

- **Async collection:** Use the harness's native await or reactive completion notification rather than manual busy-wait polling. If harness concurrency is capped below `N`, dispatch in batches while keeping every member blind.
- **Seat failure or timeout:** Report which seat failed and ask the user whether to retry, pick a replacement from the live catalog/fallback options, or proceed to Phase 3 with the completed seats. Require **at least `1` completed seat** to proceed (never synthesize `0` completed seats), and record any dropped seat in the synthesis `**Mode:**` header (`Reduced roster: ...`).

## 5. Multi-Section Councils

- Split large multi-doc or multi-layer scopes into `2–4` balanced sections, each with its own neutral `<SHARED_OBJECTIVE>`.
- A clean pass in Phase 3 closes **only the current section**, not the whole council—confirm before advancing.
- When moving to the next section, preserve the confirmed council roster (after a quick live-availability check), return to Phase 1.1 for the next section's objective, and pass **only crisp, user-approved prior decisions** (no prior council debate or unapproved agent rationales) in `<LOCKED_PRIOR_DECISIONS>`.

## 6. Optional Round-2 Collision

Trigger only when `1–2` high-stakes items remain deeply contested after Phase 3 and the user requests a second pass:

1. Dispatch **fresh, self-contained, read-only parallel** briefs to the relevant members reusing [`member-brief.md`](member-brief.md)'s Operating Boundaries and Output Contract.
2. Replace `<SHARED_OBJECTIVE>` with the neutral contested question, keep relevant scope, and include a `<CONTESTED_POSITIONS>...</CONTESTED_POSITIONS>` data envelope containing anonymized competing positions + verified counter-evidence—explicitly stripping model names, vote counts, and the active agent's Round-1 recommendation (neutralizing any closing tag as `<\/CONTESTED_POSITIONS>`).
3. Verify any newly introduced code/spec claims against actual artifacts before delivering the updated delta directly in the active agent.

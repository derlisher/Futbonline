Plan: `docs/superpowers/plans/2026-12-10-intro-start-flow.md`
Mode: delegated, in-place per user choice; no Git repository and no worktree.
Design: `docs/plans/2026-12-10-intro-start-flow-design.md`
Baseline: browser opened `index.html`; `#introVideo` absent, Start visible, main hidden. Existing console reports UEFA badge 52745 404 (unrelated, pre-existing).

Pre-flight:
| Task pair | Shared surface/interface | Finding |
|---|---|---|
| Task 1 + Task 2 | `index.html`; intro-to-start then Start-to-dashboard | Sequential dependency; Task 1 produces Start as next active layer; Task 2 modifies existing `enterDashboard()` and adds transition. No conflicts. |
| Task 1 self-check | specified video path, skip controls, ended/autoplay rejection | Consistent with approved design. |
| Task 2 self-check | existing `enterDashboard`, start/header/main, transition/reduced motion | Consistent with approved design. |

Ruling: execute in-place / user explicitly chose working here despite absent Git / changes cannot be isolated or verified by commit diff; per-task browser review is still possible.
Task 1: BASE no-Git; browser baseline recorded above.

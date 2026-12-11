## 1. Role
Implementer for Task 1 (intro overlay and skip flow).

## 2. Task
Modify `index.html` so fresh load shows a full-viewport video intro from `assets/video/intro.mp4` before the existing Start screen. Support visible Skip, Enter, Space, natural video end, and playback rejection. Make skip idempotent.

## 3. Context
Design approved in `docs/plans/2026-12-10-intro-start-flow-design.md`; plan task in `docs/superpowers/plans/2026-12-10-intro-start-flow.md`. The site is static vanilla HTML/CSS/JS. Start screen already exists and currently appears immediately; dashboard is initially hidden. User chose in-place work because repository has no Git.

## 4. Files
Read root `AGENTS.md`, `DEVELOPMENT.md`, and relevant parts of `index.html`. Modify only `index.html`. Do not touch Task 2's dashboard transition except necessary integration needed to reach Start.

## 5. Constraints
- Video asset exists at `assets/video/intro.mp4` (about 7 MB).
- Preserve existing Start content and style.
- Intro visible first; Skip button and Enter/Space bring up Start.
- On `ended` or rejected `play()`, show Start; function must be idempotent.
- Space must not scroll while acting as skip control.
- Responsive full-screen intro; semantic video and accessible skip control; no dependencies.
- Current page active source is `index.html`; no build/test runner. Existing baseline browser console includes unrelated 404 for UEFA badge 52745.

## 6. Verification
Open `index.html` in browser; ensure intro is visible and video src loads, exercise Skip/click, Enter, Space, ended/error behavior if feasible, inspect console/network. Report exact verification and any untested paths; do not claim autoplay rejection tested unless reproduced.

## 7. Deliverable
Write `.godmode/runs/intro-start-flow/task-1-report.md` with sections What was built, Files changed, Tests (include observed output), Self-review, Concerns. Reply with status, commits `none (no Git)`, one-line test result, concerns, and report path.

## 8. Questions
If blocked by ambiguity or asset playback failure, report NEEDS_CONTEXT/BLOCKED; do not dispatch other agents or change scope.
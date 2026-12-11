# Task 1 Code Review: Intro Overlay and Skip Flow

## Verdict: Changes requested

Stage 1 finds a missing global requirement: reduced-motion users are still required to wait for the full intro video or manually skip it. The main Task 1 transitions (click, Enter/Space, ended, and rejected `play()`) are otherwise present and appear idempotent from code inspection. Stage 2 notes a plan-interface naming mismatch and that the implementer’s browser claims were not independently verified in this read-only review.

## Stage 1 — Spec compliance

### Important — Reduced-motion preference does not bypass the intro

- **Evidence:** `docs/superpowers/plans/2026-12-10-intro-start-flow.md:17,26` requires respecting `prefers-reduced-motion` and says reduced-motion users must not be forced through a long transition. In `index.html:79`, the reduced-motion rule only disables CSS transitions. The intro still begins unconditionally at `index.html:315-317`, and the only ways onward are waiting for `ended` or activating Skip/keyboard at `index.html:316-327`.
- **Impact:** A user who prefers reduced motion is still forced into a full-length video intro unless they discover and activate Skip. This does not meet the global constraint/review focus.
- **Suggested correction:** In the initialization flow, detect `matchMedia('(prefers-reduced-motion: reduce)').matches` and bypass playback by advancing to Start (or otherwise provide the specified immediate, non-forced path). Keep the existing Skip control available as appropriate.

### Minor — Planned `skipIntro()` interface is absent

- **Evidence:** The plan names the transition function `skipIntro()` at `docs/superpowers/plans/2026-12-10-intro-start-flow.md:36-43`; `index.html:297-304` defines `showStartScreen()` instead, and the button, ended event, and rejection handler all call that function at `index.html:316-319`.
- **Impact:** Observed behavior is equivalent and the guard makes the transition idempotent, but the planned interface is not implemented. This is only material if later plan tasks or other code expect the named function.
- **Suggested correction:** Rename it to `skipIntro()` (or provide that named wrapper) and route the transition sources through it, keeping the `overlay.hidden` guard.

## Stage 2 — Quality and behavior

- The markup starts with the intro visible, the Start screen hidden, and the dashboard hidden (`index.html:90-105`, `330`). The video uses the requested local asset and `playsinline muted autoplay` (`index.html:90-92`); it fills the viewport with `object-fit: cover` (`index.html:80-82`). Skip is a real button with visible text and responsive positioning (`index.html:83-86,92`).
- `showStartScreen()` returns if the overlay is already hidden, then hides the overlay, pauses video, reveals Start, and focuses its button (`index.html:297-304`). This makes sequential duplicate triggers harmless.
- `ended` and rejected playback both advance to Start (`index.html:315-317`); Skip click does too (`index.html:318`). While the overlay is visible, Enter and Space are prevented from their default action and advance to Start (`index.html:320-327`), so Space will not scroll in that state.
- Key-repeat edge: after the first Enter advances to Start, a subsequent repeated Enter keydown is handled by the Start-screen branch and invokes `enterDashboard()` (`index.html:320-327`). This crosses into Task 2 behavior if the key is held through the transition. It is not a failure of the `showStartScreen()` idempotency guard, but the keyboard path is not globally limited to one transition per key hold. Consider suppressing repeats or requiring a fresh keydown after the transition if this is not intended.

## Verification and test gaps

- This review inspected the requested brief, Task 1 plan section, implementation, and implementer report. No browser session was run independently, so the report’s claims about actual playback, `readyState`, viewport behavior, keyboard scrolling, natural end, and simulated rejection are **not independently confirmed**.
- The report says playback rejection was simulated by invoking the fallback, which does not by itself prove that a rejected `play()` promise reaches the fallback through the registered handler. A browser test with an actual rejected promise (or a controlled stub before initialization) remains a verification gap.
- The spec asks for narrow and wide viewport checks; the report does not record viewport dimensions or specific narrow/wide observations.
- No automated test runner is present per project context; browser verification is the relevant gate. The existing unrelated RC Lens badge 404 is out of scope and does not block Task 1.

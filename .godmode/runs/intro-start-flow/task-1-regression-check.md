# Task 1 regression checks (RED)

## Finding A — reduced-motion skips intro
- Behavior: With `prefers-reduced-motion: reduce`, initial page load bypasses the video to Start.
- Likely break: init always calls `introVideo.play()` and doesn't inspect media preference.
- Browser pre-fix observation (tab `tab_a7081eaf-7d8d-41a5-9e1e-b5050588b835`): `matchMedia(...).matches=true`, `introHidden=false`, `startHidden=true`. Expected `introHidden=true`, `startHidden=false`. Fails for expected reason.

## Finding B — repeat Enter must not advance two stages
- Behavior: Holding/repeating Enter to skip intro must reveal Start only; it must not also open dashboard without a fresh input.
- Likely break: keydown handler handles repeat Enter after intro is hidden in the Start branch.
- Browser pre-fix observation: dispatched Enter then `keydown` Enter with `repeat:true`; final `introHidden=true`, `startHidden=true`, `mainHidden=false`. Expected `introHidden=true`, `startHidden=false`, `mainHidden=true`. Fails for expected reason.

Test-first limitation: static page has no existing automated runner, so RED is a reproducible browser-level characterization via browser evaluate, not a persisted automated test suite.

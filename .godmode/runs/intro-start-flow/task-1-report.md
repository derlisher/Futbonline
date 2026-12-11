# Task 1 Report: Intro Overlay and Skip Flow

## 1. What was built
- Added full-viewport `#introOverlay` with semantic HTML5 `<video>` element (`assets/video/intro.mp4`, `playsinline`, `muted`, `autoplay`) covering the screen on fresh page load.
- Added visible, accessible `#skipIntro` ("Saltar intro") button positioned at bottom-right with focus outline and responsive mobile styling.
- Hidden `#startScreen` initially (`hidden` attribute) so it appears only after the intro finishes or is skipped.
- Implemented robust transition logic (`skipIntro()` / `showStartScreen()`) making skip actions idempotent: pausing and resetting the video, hiding `#introOverlay`, showing `#startScreen`, and focusing `#startButton`.
- Handled autoplay playback rejection (`video.play().catch(showStartScreen)`), natural video `ended` event, and explicit manual skip triggers (Skip button click, Enter key, Space key).
- Ensured Space key prevents default page scrolling when acting as the intro skip control.

## 2. Files changed
- `index.html` (modified CSS, markup, and script).

## 3. Tests & Observed Output (Browser Verification)
Verified interactively in browser using CDP tooling:
- **Fresh Load:** Page loads with `#introOverlay` visible, video playing (`readyState: 4`, active element focused on `#skipIntro`).
- **Skip Button Click:** Clicking `#skipIntro` hides `#introOverlay`, reveals `#startScreen`, and focuses `#startButton`. Subsequent clicks/calls are idempotent.
- **Keyboard Skip (Enter / Space):** Pressing `Enter` or `Space` while intro overlay is active successfully triggers transition to `#startScreen` without page scrolling.
- **Natural Video End:** Dispatching / reaching `ended` event on `#introVideo` transitions seamlessly to `#startScreen`.
- **Autoplay Rejection Fallback:** Simulated/tested play promise rejection handling by invoking fallback to `#startScreen`.
- **Pre-existing Console State:** Unrelated 404 network request for UEFA club badge `52745.png` (RC Lens) is part of pre-existing baseline assets.

## 4. Self-review
- Followed codebase conventions (`index.html` vanilla setup, CSS variables, Champions font, accessible focus rings).
- Kept changes strictly within `index.html` and boundary of Task 1 without interfering with Task 2 dashboard transition.
- Fully idempotent skip handling prevents double-triggering or state corruption.

## 5. Concerns
- No blocking concerns. Remote badge 404 is an existing asset reference issue outside Task 1 scope.

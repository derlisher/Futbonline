# Brief: Mandatory Audio Intro, 5s Loading, and Transitions

### Goal
Implement mandatory audible intro video, shorten loading screen to 5s, and add smooth transitions.

### Implementation Requirements
- **Audio**: Remove `muted` from `<video>`. If `play()` fails, display a user-friendly prompt over the video: "Haz clic o pulsa Enter para empezar con sonido". On click/Enter, trigger `play()`.
- **Stop Sound**: `skipIntro()` MUST immediately pause the video and clear `src` to stop audio instantly.
- **Loading Time**: Update `setTimeout` for `#loadingScreen` to 5000ms.
- **Transitions**: Use CSS `transition: opacity` for:
  - Intro overlay fade-out.
  - Start screen -> Dashboard transition.
  - Ensure compatibility with `prefers-reduced-motion`.

### Verification
- Verify audible intro works (or triggers fallback if blocked).
- Verify audio stops when skipping.
- Verify loading screen lasts 5s.
- Verify all fade transitions.

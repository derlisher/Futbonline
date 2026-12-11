# Plan: Refine Intro Sound, Loading Duration, and Transitions

**Goal:**
1. Make intro video sound mandatory (no "reproducir con sonido" fallback button if we want it completely automatic/mandatory, or rather, remove the sound-retry button and force `introVideo.muted = false` with an automatic attempt; if blocked, pause or let the video play muted until user clicks/interacts, but user said "que la intro con sonido sea obligatoria, no opcional... quita la opcion de reproducir con sonido, que sea obligatorio que tenga sonido pero despues de saltarse que deje de reproducirse el sonido").
2. Stop the intro sound immediately when skipped or when it ends.
3. Reduce loading screen time to 5 seconds.
4. Add smooth fade-in and fade-out CSS transitions for the intro and loading screens.

## Tasks
1. **Remove sound fallback button**: Keep video with `muted=false` and `autoplay`. If autoplay with sound is blocked, handle it or let standard browser policy handle user gesture (or keep it simple: `muted=false` directly).
2. **Stop audio on skip/end**: In `skipIntro()`, ensure `introVideo.pause()` and `introVideo.currentTime = 0` (or `muted = true`) so audio stops completely.
3. **Shorten loading screen**: Change `setTimeout` from 10000ms to 5000ms.
4. **Add Fade transitions**: Use CSS opacity transitions for `#introOverlay` and `#loadingScreen`.

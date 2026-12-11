# Plan: Mandatory Audio Intro, 5s Loading, and Transitions

**Goal:** Implement mandatory audible intro video (with click/Enter fallback), shorten loading screen to 5s, and add fade transitions.

## Requirements
1.  **Mandatory Audio Intro**:
    -   Video `autoplay` without `muted`.
    -   If browser blocks `autoplay` (NotAllowedError), show "Haz clic o pulsa Enter para empezar con sonido" prompt over the video.
    -   On click/Enter: `video.play()` (User gesture) + hide prompt.
2.  **Immediate Audio Stop**:
    -   `skipIntro()`: `video.pause()`, `video.src = ""`.
3.  **Loading Screen**:
    -   Change `setTimeout` from 10s to 5s.
4.  **Transitions**:
    -   Add CSS `opacity` fade transitions for:
        -   `#introOverlay` (when shown/hidden).
        -   `#startScreen` -> Dashboard (revealing header/main).
    -   Maintain `prefers-reduced-motion` compliance.

## Tasks
1.  **Update Video/Audio Logic**: Modify `index.html` to remove `muted` and implement the playback fallback logic. Ensure audio stops when skipped.
2.  **Transition Styling**: Add CSS transition classes (`fade`) to `#introOverlay`, `#loadingScreen`, and `#startScreen`.
3.  **JavaScript Transitions**: Update JS to trigger/handle animations and the 5s loading delay.
4.  **Verification**: Test fallback, skip audio stop, 5s duration, and transitions.

## Brief: Mandatory Intro & Loading Screen

### 1. Goal
Implement mandatory audible intro video, and a 10-second loading screen with spinning logo between the Start screen and the dashboard.

### 2. Implementation Requirements
- **Mandatory Intro**: Remove all logic that bypasses the intro video based on `prefers-reduced-motion` or any other condition.
- **Loading Screen**:
  - Add markup for `#loadingScreen` (spinning logo, "CARGANDO..." text).
  - Add CSS `@keyframes spin` and animation.
  - Logic: In `enterDashboard`, trigger `#loadingScreen` visibility.
  - Set a `setTimeout` of 10,000ms.
  - After timeout, hide `#loadingScreen` and reveal dashboard (`#siteHeader`, `main`).
- **Sound**: Ensure video is NOT muted.

### 3. Verification
- Test reduced motion (should NOT bypass intro).
- Test Start screen -> Dashboard transition (should trigger loading screen).
- Verify loading screen lasts 10s and then dashboard appears.
- Ensure all transitions are idempotent.

# Plan: Mandatory Intro & 10s Loading Screen with Spinning Logo

**Goal:** Make the video intro mandatory (even for reduced motion), add a 10-second loading screen with a spinning Champions logo when leaving the Start screen, and then transition to the dashboard.

**Flow:**
1. Page load -> Intro video (mandatory, audible attempt, no reduced-motion bypass).
2. Intro ends or is skipped -> Start screen.
3. User clicks Start / presses Enter -> Start screen hides, Loading screen appears.
4. Loading screen shows:
   - Spinning Champions symbol (`https://assets.footylogos.com/previews/uefa-champions-league-symbol-white/uefa-champions-league-symbol-white-logo-footylogos-1200.webp`)
   - Text "CARGANDO..."
   - Duration: 10 seconds (visual timeout).
5. After 10 seconds -> Loading screen hides, Dashboard appears (`#siteHeader` and `main`), focuses resume tab.

## Tasks
1. **Remove reduced-motion intro bypass**: Always play intro.
2. **Add Loading Screen markup & CSS**: `#loadingScreen` with CSS rotation animation (`spin`).
3. **Update Dashboard Entry Flow**: `enterDashboard` triggers `#loadingScreen`, sets 10s timeout, then reveals dashboard.
4. **Browser Verification**: Verify flow using browser tools.

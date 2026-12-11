# UCL Hub Redesign Implementation Plan

> For the executing agent: use godmode:inline-execution to run this plan task by task.

**Goal:** Create an interactive UCL Hub with a Start Screen, ball transition animation, and accurate data.
**Design:** docs/plans/2026-12-09-ucl-design.md
**Architecture:** Single `index.html` file containing structure, styles (including animations), and data.
**Stack:** HTML5, CSS3, JavaScript.

## Global Constraints
- **Strict Accuracy:** All matchday data (Dec 9, 2026) and standings must match actual UCL results.
- **No APIs:** Use local data arrays to ensure consistency and speed, updated to reflect the Dec 9, 2026 state.
- **Visuals:** Champions League theme (dark mode, specific blue tones, official logos).
- **Interactivity:** Start Screen -> Transition -> Main Hub.

## Review Focus
- Start screen responsiveness.
- Correctness of Dec 9th match scores and standings.
- Ball animation smoothness.

## Sources
- UEFA.com standings/results for matchday 6, 2026-12-09.

## File Map
| File | Action | Responsibility |
|---|---|---|
| `index.html` | Modify | Update structure, add start screen/transition logic. |
| `DEVELOPMENT.md` | Modify | Add testing protocol. |

---

### Task 1: Update Development Protocol

- [ ] **Step 1: Update `DEVELOPMENT.md` with testing protocol**

Append the protocol requiring manual testing of all components after changes.

### Task 2: Implement UI Shell (Start & Transition)

- [ ] **Step 1: Modify `index.html` structure**
Add `#start-screen` and `#transition-screen` containers before `#main-container`.

- [ ] **Step 2: Add CSS animations for UCL ball transition**
Add keyframe animation for spinning/moving balls.

### Task 3: Implement Accurate Data Logic

- [ ] **Step 1: Replace mock data with verified Dec 9, 2026 data**
Update `uclStandingsMock`, `uclMatchesMock` etc. with *accurate* data confirmed via research.

- [ ] **Step 2: Implement transition logic**
Add JS to handle "Enter" press -> show transition -> load main hub.

### Task 4: Final Testing & Verification

- [ ] **Step 1: Perform manual testing**
Verify Start Screen, transition, and Hub data correctness in browser.

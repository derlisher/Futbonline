# UCL Data Dashboard Implementation Plan

> For the executing agent: use godmode:inline-execution or godmode:delegated-execution
> to run this plan task by task. Steps use checkboxes for tracking.

**Goal:** Implement a data-driven dashboard displaying UCL match history, events, templates, and top scorers using the provided JSON dataset.
**Design:** docs/plans/2026-12-09-ucl-data-dashboard-design.md
**Architecture:** Frontend-only, data-driven UI using Vanilla JS.
**Stack:** HTML5, CSS (Flexbox/Grid), Vanilla JavaScript.

## Global Constraints
- Must remain a frontend-only project (`index.html`).
- Must adhere to `DEVELOPMENT.md` testing protocol.
- Must handle `null` JSON values gracefully (display "Datos no disponibles").
- Must distinguish between verified UEFA data and pending/simulated data.

## Review Focus
- **Invalid Data:** Matches with missing events or lineups must show "Datos no disponibles".
- **Interaction:** Navigating matchdays/views must not break the global state.
- **Data Integrity:** JSON data must be loaded correctly.

## Sources
- JSON file: `C:\Users\PC\Downloads\champions_league_2026_27_108_partidos_con_detalles_uefa_parcial.json`

## File Map
| File | Action | Responsibility |
|---|---|---|
| `ucl-data.js` | Create | Contains the provided JSON data as `uclData` |
| `index.html` | Modify | Data loading, UI structure, JS logic for new views |

---

### Task 1: Initialize Data
- [x] **Step 1: Copy JSON to `data.json`**
- [x] **Step 2: Convert to `ucl-data.js`**
- [ ] **Step 3: Commit**

### Task 2: Implement Navigation and Views
- [ ] **Step 1: Add tabs for Jornada 1-6 and Goleadores**
- [ ] **Step 2: Implement `renderMatches(jornada)` logic**
- [ ] **Step 3: Implement `renderTopScorers()` logic**
- [ ] **Step 4: Commit**

### Task 3: Implement Match Detail Modal System
- [ ] **Step 1: Create Modal UI structure in `index.html`**
- [ ] **Step 2: Create `showMatchDetail(matchId)` JS function with null checks**
- [ ] **Step 3: Commit**

### Task 4: Final Verification
- [ ] **Step 1: Test interaction and modal rendering**
- [ ] **Step 2: Test data consistency and "Datos no disponibles" display**
- [ ] **Step 3: Commit**

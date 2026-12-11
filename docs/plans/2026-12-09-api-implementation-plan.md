# API Implementation Plan

> For the executing agent: use godmode:inline-execution or godmode:delegated-execution
> to run this plan task by task. Steps use checkboxes for tracking.

**Goal:** Integrate real football data (matches, standings, logos) and update UI.
**Design:** docs/plans/2026-12-09-api-integration-design.md
**Stack:** HTML, CSS, JavaScript (Vanilla), fetch API.

## Global Constraints
- **Security**: Do not hardcode API keys. Use `localStorage`.
- **API Limits**: football-data.org (10 req/min), thesportsdb.com.
- **UI**: Remove "Ultimate Team", add navigation for "Standings".

## Review Focus
- **API Key absence**: If keys aren't in localStorage, the UI must show a setup modal.
- **Liga Pro Coverage**: If `football-data.org` lacks Ecuadorian league, UI must gracefully show "Data not available".
- **Rate Limiting**: Implementation should not hammer APIs (use minimal polling).

## Sources
- <!-- source: https://www.football-data.org/documentation/api (fetched 2026-12-09) -->

## File Map
| File | Action | Responsibility |
|---|---|---|
| `index.html` | Modify | UI/Logic changes |
| `js/api.js` | Create | Service Layer (fetchers) |
| `js/ui.js` | Create | UI helpers/rendering |

---

### Task 1: API Setup Modal
**Files:**
- Modify: `index.html` (add modal)
- Create: `js/ui.js`

- [ ] **Step 1: Add modal HTML**
- [ ] **Step 2: Add JS function `saveKeys()` to `js/ui.js`**

### Task 2: Service Layer
**Files:**
- Create: `js/api.js`

- [ ] **Step 1: Implement `fetchMatches()`** (calls football-data.org)
- [ ] **Step 2: Implement `fetchTeamLogo(teamName)`** (calls thesportsdb.com)

### Task 3: UI Layout Updates
**Files:**
- Modify: `index.html` (remove UT, add navigation)

- [ ] **Step 1: Remove "Ultimate Team" tile**
- [ ] **Step 2: Add "Clasificación" navigation item**

### Task 4: Integration
**Files:**
- Modify: `index.html` (wire up UI to services)

- [ ] **Step 1: Wire up Standings view**
- [ ] **Step 2: Initialize dashboard with real data**

# Futbonline Data Dashboard Design

Date: 2026-12-09. Status: Proposed for approval.

## Intent
Transform Futbonline from a static interface into a data-driven dashboard that displays comprehensive match history, events, and templates for the UEFA Champions League 2026/27, using the provided JSON dataset.

## Goals, non-goals, anti-goals
- **Goals:** 
  - Render a match list filtered by matchday.
  - Display match details (events, teams, score) in a modal/detail view.
  - Display team templates if available.
- **Non-goals:** Full statistical analysis of player data beyond what is available in the provided JSON.
- **Anti-goals:** Creating a backend or database system (the JSON will be loaded as a frontend object).

## Constraints
- **Data:** Must strictly adhere to the provided JSON structure (handling `null` values gracefully).
- **Environment:** Must remain a frontend-only vanilla JavaScript project as defined in `README.md`.

## Approach
- A) Build as requested: Data-driven UI based on the JSON file. (Recommended)
- B) Defer: Maintain static data. (Rejected: user explicitly opted for A)

## Design
- **Architecture:** 
  - The JSON data will be loaded into a global constant `uclData`.
  - The `contentArea` will dynamically render match lists based on user selection (Jornada).
  - A modal system will be expanded to display match details (`eventos`, `alineaciones`).
- **Data Flow:** `switchView` will be updated to handle `matches`. A new `showMatchDetail(matchId)` function will be created to render the detailed modal using the JSON data.
- **UI:**
  - Navigation: Add tabs for Jornada 1-6.
  - Matches View: A grid or list of `match-card` components.
  - Modal: A detailed view showing timeline events, lineups, and score.

## Specification

### Inputs
- JSON object containing `metadata` and `partidos` (array).

### Outputs
- List of matches per matchday.
- Detailed match modal.

### Acceptance criteria
- [ ] Match list filters correctly by jornada.
- [ ] Clicking a match opens a modal.
- [ ] Modal displays results, teams, and available details (`eventos`, `plantillas`).
- [ ] App handles `null` data gracefully (e.g., showing "Datos no disponibles").

### Out of scope
- Real-time updates.
- Server-side data processing.

## Sources
- JSON file: `champions_league_2026_27_108_partidos_con_detalles_uefa_parcial.json`

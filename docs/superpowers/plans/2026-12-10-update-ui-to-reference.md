# Plan: Update UI to Match Reference Design

**Goal:** Update the dashboard UI to match the visual style of the provided reference screenshot (dark blue gradient background, card-based stats layout, top-aligned navigation bar). Keep existing functionality (Resumen, Clasificación, Goleadores, Partidos).

## Tasks
1. **Analyze Reference UI**: 
   - Top Bar: Logo (left), Title/Subtitle (left), Navigation tabs (right).
   - Main Content: Hero section with "Jornada 6 completa" heading and subtext. Stats cards in a row. Call-to-action buttons below stats. Footer note.
   - Styling: Deep blue gradient background (`#010056` and `#0232ff`), white text, yellow accent (`#ffd300`).
2. **Apply Styling Changes**:
   - Update `header` styles to match top bar layout.
   - Adjust `hero` and `stats` section to match the card-based layout.
   - Update navigation tab styles (`button`) to match the active state look (blue background, white text).
3. **Verify Implementation**:
   - Ensure accessibility and responsiveness.
   - Confirm all views (Resumen, Clasificación, etc.) still work.

## Checklist
- [ ] Implement header layout.
- [ ] Implement stats card layout.
- [ ] Apply color tokens from reference.
- [ ] Verify functionality.

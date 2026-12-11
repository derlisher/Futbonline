# Plan: Transform Dashboard to FIFA-Style Panel Layout

**Goal:** Transform the main dashboard into a multi-panel grid layout (like FIFA 16 menu) for "Resumen", "Clasificación", "Goleadores", and "Partidos", removing the old header/main structure and replacing it with interactive game-like panels.

## Tasks
1.  **CSS Structure**: Create a 2x2 grid layout for the four panels.
2.  **Panel Styling**: Add background gradients and borders to mimic the FIFA style.
3.  **Content Migration**: Move the content of Resumen, Clasificación, etc., into these panels.
4.  **Navigation**: Implement interaction where clicking a panel opens its full view (or keeps it contained within the panel if requested). *Initial plan: clicking opens/focuses the view.*
5.  **Refinement**: Ensure color scheme and font match the Champions League theme while using the FIFA grid.

## Checklist
- [ ] Define grid CSS (`.dashboard-grid`).
- [ ] Define panel CSS (`.panel`).
- [ ] Update `index.html` structure.
- [ ] Verify interactivity.

## Update: DAZN Image in Summary
- The supplied DAZN image applies only to `[data-view="resumen"]`, not the FIFA-style menu cards.
- Summary hero background uses `cover` with a dark overlay at 0.85 alpha for legibility.
- Verify the image request and actual rendered appearance before claiming the result or changing opacity.

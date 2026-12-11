# Task 2 Implementation Plan: Start-to-Dashboard Transition

> **For agentic workers:** Follow instructions from `docs/superpowers/plans/2026-12-10-intro-start-flow.md`.

**Goal:** Implement a smooth transition from the Start screen to the dashboard (`#siteHeader` and `main`), respecting `prefers-reduced-motion` and ensuring correct focus handling.

## Tasks

- [ ] **Task 2.1: Transition visual styling & reduced motion check**
  - Add CSS animation/transition rules for `#startScreen` when hiding or scaling out, or fade-in for `#siteHeader` and `main`.
  - Wrap transition styles in `@media(prefers-reduced-motion: reduce)` to disable motion gracefully.
- [ ] **Task 2.2: Refine `enterDashboard()` state and focus flow**
  - Ensure `enterDashboard()` triggers smoothly, hides `#startScreen`, reveals header and main content, and focuses `[data-go='resumen']`.
  - Guard against repeated triggers using `screen.hidden` check (already present, verify idempotency).
- [ ] **Task 2.3: Interaction verification and report**
  - Test Enter, Space (or click) on Start screen in browser.
  - Verify console errors and record outcome in `.godmode/runs/intro-start-flow/task-2-report.md`.

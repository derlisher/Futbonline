# Intro + Start Flow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Present the local Champions League intro video, then the existing Start screen, then the dashboard with an animated transition.

**Architecture:** Keep this as a static vanilla page. Add a video overlay before the existing start screen, expose explicit `showStartScreen`, `enterDashboard`, and `skipIntro` transitions in the existing inline script, and use CSS classes for transitions. Handle playback rejection and video completion by continuing to Start.

**Tech Stack:** HTML, CSS, vanilla JavaScript, local MP4, browser verification.

**Spec:** `docs/plans/2026-12-10-intro-start-flow-design.md`

## Global Constraints

- Video asset path is `assets/video/intro.mp4`.
- Preserve existing Start screen, dashboard content, and Champions styling.
- Enter/Space skip the intro; Enter/Space/click on Start enter the dashboard.
- Respect `prefers-reduced-motion`; no dependencies or build setup.
- `DEVELOPMENT.md` requires testing interactions/data/images and recording results.

## Review Focus

- Autoplay can be rejected: playback failure still reaches Start without trapping the user.
- Space must not scroll the page while acting as a control; keyboard actions must avoid repeated transitions.
- Video completion and manual skip must not show the Start screen twice.
- Reduced-motion users must not be forced through a long transition.
- Mobile layout must keep Skip/Start controls visible and usable.

---

### Task 1: Intro overlay and skip flow

**Files:**
- Modify: `index.html`

**Interfaces:**
- Video element: `#introVideo`, source `assets/video/intro.mp4`.
- Skip control: `#skipIntro`.
- Transition function: `skipIntro()` advances from video to Start exactly once.

- [ ] Add the browser test scenario first: fresh load shows video overlay; click Skip, Enter, and Space each reveal Start; natural `ended` and rejected `play()` also reveal Start. Confirm existing app currently lacks these behaviors.
- [ ] Add semantic video/Skip markup and responsive full-viewport styling, keeping Start hidden behind the intro.
- [ ] Implement `skipIntro()` idempotently; hook button, Enter/Space, `ended`, and `play()` rejection to it. Prevent Space scrolling while the intro is active.
- [ ] Verify each path in the browser, inspect console/network for video errors, and test narrow and wide viewports.

### Task 2: Start-to-dashboard transition

**Files:**
- Modify: `index.html`

**Interfaces:**
- Reuse existing `enterDashboard()` and `#startScreen` / `main` / `#siteHeader` elements.

- [ ] Test that Start click, Enter, and Space reveal the dashboard once and do not scroll the page; verify reduced-motion disables the transition.
- [ ] Add a short fade/scale transition from Start to dashboard, respecting `prefers-reduced-motion`; maintain focus on the first dashboard navigation control after entry.
- [ ] Run the interaction checks and inspect console errors. Record outcomes in the task report as required by `DEVELOPMENT.md`.

# Fade regression reproduction

- Expected: visible fade transitions on intro, Start, loading, and dashboard regardless of browser `prefers-reduced-motion` state (short opacity fade, explicitly requested by user).
- Reproduction: Open `index.html` in browser with current environment preference.
- Observed before fix: `matchMedia('(prefers-reduced-motion: reduce)').matches === true` and `getComputedStyle(#introOverlay).transition === 'none'`. The global reduced-motion rule used `transition:none!important`, suppressing the user-requested fades. Existing JS also assigned opacity and toggled `hidden` without class/state staging, so transitions weren't reliably painted.
- Root cause: CSS global reduced-motion rule overrides transition declarations and old JS toggling did not create a rendered starting opacity before changing it.

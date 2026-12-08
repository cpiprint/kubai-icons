---
"kubai-icons": minor
"kubai-icons-react": minor
"kubai-icons-vue": minor
"kubai-icons-svelte": minor
"kubai-icons-solid": minor
"kubai-icons-static": minor
---

Add `trigger: 'auto'`: the motion plays from the closest interactive element around the icon (a button, link, tab, menu item, switch or `[data-kubai-trigger]`), so hovering anywhere on the control plays it. Icons outside such an element, inside `[data-kubai-still]`, and state glyphs (`check`, `circle`, `dot`, `chevron-*`, `chevrons-*`, `loader*`) stay still. The new `triggerHost(el, icon, trigger)` from `kubai-icons` and `kubai-icons/runtime` returns the element a trigger binds to.

A disabled parent (`:disabled` or `aria-disabled="true"`) no longer plays the motion with `trigger: 'parent'` or `'auto'`.

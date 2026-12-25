---
'@spectrum-web-components/button': patch
'@spectrum-web-components/action-button': patch
---

**fix(action-button):** Prevent `sp-action-button` and `sp-button` with `href` from dispatching a second bubbling click when the internal anchor is activated, including when `download` is set.

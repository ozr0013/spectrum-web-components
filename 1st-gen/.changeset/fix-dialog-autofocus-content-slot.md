---
'@spectrum-web-components/dialog': patch
---

**fix(dialog):** Focus the first focusable element in the default content slot of `sp-dialog` before `slot="button"` actions, even when those buttons appear earlier in light-DOM order.

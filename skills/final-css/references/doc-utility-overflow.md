# Overflow

---

Overflow utilities control how content behaves when it exceeds the boundaries of its container. Use these classes to show scrollbars, hide overflowing content, or allow content to be visible outside the container. Essential for creating scrollable containers, preventing layout breaks, and managing content that exceeds fixed dimensions.

Responsive: ❌ No

---

### What it does?

Here are all available overflow utility classes:

| Class | Styles |
| --- | --- |
| overflow-auto | overflow: auto !important; |
| overflow-hidden | overflow: hidden !important; |
| overflow-visible | overflow: visible !important; |
| overflow-scroll | overflow: scroll !important; |
| overflow-x-auto | overflow-x: auto !important; |
| overflow-x-hidden | overflow-x: hidden !important; |
| overflow-x-visible | overflow-x: visible !important; |
| overflow-x-scroll | overflow-x: scroll !important; |
| overflow-y-auto | overflow-y: auto !important; |
| overflow-y-hidden | overflow-y: hidden !important; |
| overflow-y-visible | overflow-y: visible !important; |
| overflow-y-scroll | overflow-y: scroll !important; |

### Common Use Cases

- overflow-auto: Scrollable content areas, chat windows, code blocks

- overflow-hidden: Image containers, card components, preventing layout breaks

- overflow-x-scroll: Horizontal tables, image carousels, wide data grids

- overflow-y-auto: Sidebar navigation, dropdown menus, modal content

- overflow-visible: Tooltips, dropdowns that extend beyond parent boundaries

Use `scrollbar-thin` on the scrolling element for a thin scrollbar with a theme-aware thumb. Pair it with `overflow-y-auto` and a constrained height for a scrollable panel.

```html
<nav aria-label="Reports" class="h-40 overflow-y-auto scrollbar-thin">
  <!-- Report links -->
</nav>
```

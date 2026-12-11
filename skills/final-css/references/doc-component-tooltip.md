# Tooltip

---

The tooltip component displays short helper text from a `data-tooltip` attribute. It uses CSS only: no JavaScript is required.

- When to use it: Use tooltips for short hints, labels for icon buttons, and small contextual notes.

- Don't use for: Essential instructions, long content, form validation, or information that must work on touch-only devices without another visible label.

- Dark mode: Uses fixed high-contrast colors.

- SCSS file: `/scss/components/_tooltip.scss`

- Responsive: No generated responsive variants.

---

## Selector reference

| Selector | Styles / behavior |
| --- | --- |
| [data-tooltip] | position: relative; cursor: pointer |
| [data-tooltip]::after | content from attr(data-tooltip); absolute position; max-width: 250px |
| [data-tooltip]:hover::after | sets opacity: 1 and visibility: visible |

---

## Basic example

    Hover me

```html
<button type="button" class="btn btn-primary" data-tooltip="Save your current changes">
  Hover me
</button>
```

---

## With common UI elements

      Copy link
      Active
      Documentation link

```html
<button type="button" class="btn btn-default" data-tooltip="Copy the public link">
  Copy link
</button>

<span class="badge badge-green" data-tooltip="This project is currently active">
  Active
</span>

<a href="#" data-tooltip="Open the full documentation">
  Documentation link
</a>
```

---

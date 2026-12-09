# Button

---

Buttons are interactive elements that trigger actions when clicked. They come in multiple sizes, color variants, and styles to accommodate different use cases and visual hierarchies in your interface.

- When to use it: For primary actions, form submissions, navigation triggers, confirmations, and any clickable action that changes application state or navigates users.

- Don't use for: Simple navigation links between pages (use anchor tags), text that doesn't trigger actions, or decorative elements. Avoid overusing primary colored buttons - reserve them for the most important actions.

- Dark mode: Automatic in the full `final.css` build

- SCSS file: `/scss/components/_button.scss`

---

## Basic example

    Default Button
    Primary Button
    Default Style
    Disabled Button

```html
<button class="btn">Default Button</button>
<button class="btn btn-primary">Primary Button</button>
<button class="btn btn-default">Default Style</button>
<button class="btn" disabled>Disabled Button</button>
```

---

## Button sizes

    Small (32px)
    Medium (38px)
    Large (44px)
    Extra Large (56px)

```html
<button class="btn btn-sm btn-primary">Small (32px)</button>
<button class="btn btn-primary">Medium (38px)</button>
<button class="btn btn-lg btn-primary">Large (44px)</button>
<button class="btn btn-xl btn-primary">Extra Large (56px)</button>
```

---

## Color variants

    Primary
    Blue
    Green
    Red
    Orange
    Yellow
    Purple
    Teal
    Neutral

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-blue">Blue</button>
<button class="btn btn-green">Green</button>
<button class="btn btn-red">Red</button>
<button class="btn btn-orange">Orange</button>
<button class="btn btn-yellow">Yellow</button>
<button class="btn btn-purple">Purple</button>
<button class="btn btn-teal">Teal</button>
<button class="btn btn-neutral">Neutral</button>
```

---

## Subtle color variants

    Primary Subtle
    Blue Subtle
    Green Subtle
    Red Subtle
    Orange Subtle
    Neutral Subtle

```html
<button class="btn btn-primary-subtle">Primary Subtle</button>
<button class="btn btn-blue-subtle">Blue Subtle</button>
<button class="btn btn-green-subtle">Green Subtle</button>
<button class="btn btn-red-subtle">Red Subtle</button>
<button class="btn btn-orange-subtle">Orange Subtle</button>
<button class="btn btn-neutral-subtle">Neutral Subtle</button>
```

---

## Button styles

    Outline Button
    Inverted Button
    Default Button

```html
<button class="btn btn-outline">Outline Button</button>
<button class="btn btn-invert">Inverted Button</button>
<button class="btn btn-default">Default Button</button>
```

---

## Icon buttons

```html
<button class="btn btn-icon btn-primary">
  <svg width="20" height="20">...</svg>
</button>
<button class="btn btn-icon btn-sm btn-default">
  <svg width="18" height="18">...</svg>
</button>
<button class="btn btn-icon btn-lg btn-green">
  <svg width="24" height="24">...</svg>
</button>
```

---

## Buttons with icons and text

      Add Item

      Save Changes

      Menu

```html
<button class="btn btn-primary">
  <svg width="20" height="20">...</svg>
  Add Item
</button>
<button class="btn btn-green">
  Save Changes
  <svg width="20" height="20">...</svg>
</button>
```

---

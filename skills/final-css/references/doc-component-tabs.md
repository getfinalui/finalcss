# Tabs Component

---

The Tabs component provides two primary styles for content navigation. The default `.nav-tabs` class is ideal for standard page or section navigation, using an underline to indicate the active tab. The `.tabs-boxed` variant creates a "segmented control" look, perfect for toggling between different views or data sets within the same context.

- When to use it: For switching between content panels on a page (`.nav-tabs`) or for toggling views like "List" vs. "Grid" (`.tabs-boxed`).

- Don't use for: Main website navigation (use `.nav` component) or as a replacement for radio buttons in a standard form.

- Dark mode: Automatic

- SCSS file: `/scss/components/_tabs.scss`

---

## Basic example (`.nav-tabs`)

This is the default tab style, using a bottom border to highlight the active link. It's built on a `<nav>` element containing `<a class="tab-link">` links.

           All
           Personal
           Groups
           Disabled

```html
 <nav class="nav-tabs font-medium border-bottom">
      <a class="tab-link active" href="#"> All </a>
      <a class="tab-link" href="#"> Personal </a>
      <a class="tab-link" href="#"> Groups </a>
      <a class="tab-link disabled" href="#"> Disabled </a>
    </nav>
```

---

## More example variants (`.tabs-boxed`)

The "boxed" style is designed to look like a segmented control. It is recommended to build this using `<label class="tab-link">` elements containing visually hidden native radios with a shared name. The checked radio styles its enclosing label. The `active` and `selected` classes also style a boxed tab. Wire panel visibility separately when switching content in place. Adding `.w-full` makes the tabs fill the container width.

#### Boxed Tabs (Full Width)

              The first

              Second item

              Third item

#### Boxed Tabs (Icon Only)

```html
 <!-- Boxed Tabs (Full Width) -->
   <nav class="tabs-boxed w-full">
      <label class="tab-link">
          <input class="visually-hidden" checked="" type="radio" name="my-segment-1">
          The first
      </label>
      <label class="tab-link">
          <input class="visually-hidden" type="radio" name="my-segment-1">
          Second item
      </label>
      <label class="tab-link">
          <input class="visually-hidden" type="radio" name="my-segment-1">
          Third item
      </label>
  </nav>

   <!-- Boxed Tabs (Icon Only) -->
  <nav class="tabs-boxed">
      <label class="tab-link">
          <input class="visually-hidden" aria-label="List view" checked="" type="radio" name="my-segment-2">
          <svg ...> <!-- Icon SVG --> </svg>
      </label>
      <label class="tab-link">
          <input aria-label="Grid view" class="visually-hidden" type="radio" name="my-segment-2">
          <svg ...> <!-- Icon SVG --> </svg>
      </label>
  </nav>
```

---

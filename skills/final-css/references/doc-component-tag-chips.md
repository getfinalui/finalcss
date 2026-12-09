# Tags, Chips, and Pills Component

---

The Tag, Chip, and Pill components are highly versatile elements used for categorization, selection, filtering, or display of short, informational fragments. Unlike a static badge or indicator, these components are **interactive** and often serve as buttons or toggles to facilitate user actions like filtering, removing items, or selecting options.

- When to use it: For displaying filter selections, contact names, skill categorization, product attributes, or removable items in an input field.

- Don't use for: Long-form text, static indicators (use `.badge` instead).

- Interaction: Tags include hover effects, an active state (`.active`), and a subtle press-down animation (using `[role=button]:active`) to confirm click interaction.

- SCSS file: `/scss/components/_tag-chip.scss`

---

## Basic Tags and Chips

The core classes `.tag`, `.chip`, and `.pill` all share the same base style, offering flexibility in semantic naming depending on their context. They are typically used with a `<button>` for actions or an `<a href="…">` for navigation.

       Tag Default
       Chip Link
       Pill Button
       Active Tag
       Custom Active

```html
 <div class="tag" role="button">Tag Default</div>
   <a href="#" class="chip">Chip Link</a>
   <button class="pill">Pill Button</button>
   <div class="tag active" role="button">Active Tag</div>
   <div class="tag active" role="button" style="background-color: var(--warning-500);">Custom Active</div>
```

---

## Interactive Tags (With Icon or Close Button)

Tags and Chips are often used with an icon or a small close button (e.g., an 'X' symbol) to indicate that they can be dismissed or that they represent a filter that can be removed. The component uses `display: inline-flex` and `gap: 4px` to automatically space the inner elements.

          John Doe

          Filter Applied

          Frontend

```html
 <div class="chip" role="button">
      <svg...></svg>
      John Doe
   </div>
   <div class="tag active" role="button">
      Filter Applied
      <svg...></svg> <!-- Close Icon -->
   </div>
   <button class="pill" style="background:var(--primary-200); color:var(--text-color-primary);">
      Frontend
      <svg...></svg> <!-- Close Icon -->
   </button>
```

---

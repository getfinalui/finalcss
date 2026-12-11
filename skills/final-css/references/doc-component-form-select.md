# Form Select

---

The `form-select` component styles the native HTML `select` element, providing a consistent look and feel across browsers. It includes a custom, SVG-based arrow icon to replace the inconsistent browser default, ensuring branding consistency. The styling covers normal, hover, focus, and disabled states.

- When to use it: Use when providing a list of predefined options from which the user must select a single item (or multiple items, using the `multiple` attribute).

- Don't use for: Situations where the list of options is extremely long (consider a typeahead/autocomplete component instead) or when custom styling is required for the options themselves (use a custom drop-down component).

- Dark mode: Automatic

- SCSS file: `/scss/components/_form-select.scss`

---

## Basic example

          Select your preferred role

              Open this select menu
              UX Designer
              Product Manager
              Web Developer

          Disabled Select

              This menu is disabled
              Option 1

```html
 <div class="mb-4">
      <label class="form-label">Select your preferred role</label>
      <select class="form-select">
          <option selected>Open this select menu</option>
          <option value="1">UX Designer</option>
          <option value="2">Product Manager</option>
          <option value="3">Web Developer</option>
      </select>
  </div>
  <div class="mb-0">
      <label class="form-label">Disabled Select</label>
      <select class="form-select" disabled>
          <option selected>This menu is disabled</option>
          <option value="1">Option 1</option>
      </select>
  </div>
```

---

## More example variants

          Multiple Selection

              Task 1: Planning
              Task 2: Design
              Task 3: Development
              Task 4: Testing
              Task 5: Deployment

```html
 <div class="mb-4">
      <label class="form-label">Multiple Selection</label>
      <select class="form-select" multiple size="4">
          <option value="1">Task 1: Planning</option>
          <option value="2">Task 2: Design</option>
          <option value="3">Task 3: Development</option>
          <option value="4">Task 4: Testing</option>
          <option value="5">Task 5: Deployment</option>
      </select>
  </div>
```

---

# Form Control and Label

---

The `form-control` class provides a consistent, responsive, and cross-browser base style for all native text-based form inputs, including input , textarea. It ensures inputs are full-width, visually clear, and adhere to the design system's color and border conventions. The `form-label` class adds spacing. Associate the label with its control by matching its `for` attribute to the input element's `id`.

- When to use it: Use for any standard user input element such as text fields, email, password, number, or multi-line text areas (textarea).

- Don't use for: Custom, non-textual controls like color pickers, range sliders, or complex drop-downs where default browser styling is heavily modified or inappropriate.

- Dark mode: Automatic

- SCSS file: `/scss/components/_form-input.scss` (and `_form-label.scss`)

---

## Basic example

Email Address

      Password

```html
 <label for="basicEmail" class="form-label">Email Address</label>
  <input type="email" id="basicEmail" class="form-control" placeholder="you@example.com">
  <div class="mt-4">
      <label for="basicPassword" class="form-label">Password</label>
      <input type="password" id="basicPassword" class="form-control" placeholder="Enter your secret">
  </div>
```

---

## Another example variant

Message (Textarea)

      Disabled Input

```html
 <label for="messageInput" class="form-label">Message (Textarea)</label>
  <textarea id="messageInput" class="form-control" rows="3" placeholder="Write your feedback here..."></textarea>
  <div class="mt-4">
      <label for="disabledInput" class="form-label">Disabled Input</label>
      <input type="text" id="disabledInput" class="form-control" placeholder="Cannot be edited" disabled>
  </div>
```

---

# Dialog

---

Dialog components are modal overlays that display content on top of the main page. They use the native HTML `<dialog>` element with custom styling for a consistent, accessible user experience across your application.

- When to use it: For important messages, confirmations, forms, or content that requires user attention and interaction before continuing. Ideal for actions that need focus like confirming deletions, displaying alerts, collecting form data, or showing detailed information.

- Don't use for: Passive notifications (use toasts instead), content that should be accessible while browsing (use sidebars), or simple tooltips. Avoid overusing dialogs as they interrupt the user experience.

- Dark mode: Automatic

- SCSS file: `/scss/components/_dialog.scss`

---

## Basic example

    Open basic dialog

### Basic dialog

This is a simple dialog with just content and a close button.

          Got it

```html
<button class="btn btn-default" onclick="document.getElementById('dialog_basic').showModal()">Open basic dialog</button>

<dialog id="dialog_basic">
  <div class="dialog-body">
    <button class="btn-close-dialog" onclick="this.closest('dialog').close()">
      <svg viewBox="0 0 24 24" width="24" height="24">
        <path d="M19.0005 4.99988L5.00049 18.9999M5.00049 4.99988L19.0005 18.9999" stroke="currentColor" stroke-width="2"></path>
      </svg>
    </button>
    <h5 class="mb-2">Basic dialog</h5>
    <p>This is a simple dialog with just content and a close button.</p>

    <div class="mt-3 d-flex gap-1">
      <button class="btn btn-default" onclick="this.closest('dialog').close()">Got it</button>
    </div>
  </div>
</dialog>
```

---

## Dialog with header and footer

    Open structured dialog

### Dialog Title

This dialog has a structured layout with header, body, and footer sections for better organization.

        Cancel
        Confirm

```html
<dialog id="dialog_structured">
  <header class="dialog-header">
    <h5>Dialog Title</h5>
    <button class="btn btn-icon" onclick="this.closest('dialog').close()">
      <svg viewBox="0 0 24 24" width="24" height="24">...</svg>
    </button>
  </header>
  <div class="dialog-body">
    <p>Dialog content goes here...</p>
  </div>
  <div class="dialog-bottom">
    <button class="btn btn-default">Cancel</button>
    <button class="btn btn-primary">Confirm</button>
  </div>
</dialog>
```

---

## Dialog sizes

    Small dialog
    Medium dialog
    Large dialog
    Extra large dialog

### Small Dialog

Max-width: 360px

### Medium Dialog

Max-width: 620px (default)

### Large Dialog

Max-width: 760px

### Extra Large Dialog

Max-width: 1024px

```html
<dialog class="dialog-sm">...</dialog>  <!-- 360px -->
<dialog class="dialog-md">...</dialog>  <!-- 620px (default) -->
<dialog class="dialog-lg">...</dialog>  <!-- 760px -->
<dialog class="dialog-xl">...</dialog>  <!-- 1024px -->
```

---

## Aside dialogs (slide-in panels)

    Slide from left
    Slide from right

### Left Panel

This dialog slides in from the left side of the screen.

### Right Panel

This dialog slides in from the right side of the screen.

```html
<dialog class="dialog-aside-left">
  <div class="d-flex flex-col h-100vh">
    <header class="dialog-header">...</header>
    <div class="dialog-body">...</div>
  </div>
</dialog>

<dialog class="dialog-aside-right">
  <div class="d-flex flex-col h-100vh">
    <header class="dialog-header">...</header>
    <div class="dialog-body">...</div>
  </div>
</dialog>
```

A native dialog opened with `showModal()` receives the native `::backdrop`. For a custom overlay, the library also provides the fixed, full-viewport `overlay` and `backdrop` classes.

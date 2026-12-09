# Card

---

Cards are flexible containers for grouping related content and actions. They provide a clean, bordered box with optional padding that helps organize information into digestible sections. Cards automatically adapt to light and dark modes.

- When to use it: Use cards to group related content like product listings, user profiles, article previews, dashboards widgets, or any content that benefits from visual separation and containment.

- Don't use for: Simple text blocks that don't need visual separation, navigation menus, or content that should flow naturally with the page layout without borders.

- Dark mode: Automatic

- SCSS file: `/scss/components/_card.scss`

---

## Basic example

### Card Title

This is a basic card with some content inside. Cards are great for organizing information.

```html
<div class="card">
  <div class="card-body">
    <h5>Card Title</h5>
    <p>This is a basic card with some content inside. Cards are great for organizing information.</p>
  </div>
</div>
```

---

## Card with image

### Card with Image

Images inside cards are automatically constrained to 100% width for responsive behavior.

```html
<div class="card">
  <img src="image.jpg" alt="Description">
  <div class="card-body">
    <h5>Card with Image</h5>
    <p>Images inside cards are automatically constrained to 100% width for responsive behavior.</p>
  </div>
</div>
```

---

## Clickable card link

### Clickable Card

This entire card is clickable as a link. The text decoration and color are inherited for clean styling.

```html
<a href="#" class="card">
  <div class="card-body">
    <h5>Clickable Card</h5>
    <p>This entire card is clickable as a link.</p>
  </div>
</a>
```

---

## Selected and active states

#### Selected Card

This card has the .selected class

#### Active Card

This card has the .active class

```html
<div class="card selected">
  <div class="card-body">
    <h6>Selected Card</h6>
    <p>This card has the .selected class</p>
  </div>
</div>

<div class="card active">
  <div class="card-body">
    <h6>Active Card</h6>
    <p>This card has the .active class</p>
  </div>
</div>
```

---

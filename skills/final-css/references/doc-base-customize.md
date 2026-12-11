# Project customization

Locate the stylesheet linked by the page or imported by its application entry point. Keep the library read-only and load project overrides after it. For a new project, obtain Final CSS from the [official distribution](https://github.com/getfinalui/finalcss/tree/main/css). Include the viewport meta tag so responsive classes use the device width.

## Start a page

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/final.css">
<link rel="stylesheet" href="css/custom.css">
```

Include the second link when the project needs custom styles. Paths are relative to the page. Keep both the source library and any minified distribution read-only.

## Scoped card override

To distinguish one summary card, add a project class to the card:

```html
<article class="card report-summary"><div class="card-body">Quarterly revenue</div></article>
```

In the project's later-loaded `custom.css`:

```css
.report-summary {
  background-color: var(--bg-color-secondary);
  border-inline-start: 4px solid var(--primary-600);
  color: var(--text-color-base);
}
```

The override follows the nearest theme. Inspect the computed background and border in both modes, and check that ordinary cards retain their default surface.

The reset uses `--font-family-base` for the body and `var(--font-size-base, 15px)` on the root and body. At widths up to 640px the reset sets both elements to 16px and font weight 500. Account for that media rule when overriding typography in your later stylesheet.

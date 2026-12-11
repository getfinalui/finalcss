---
name: final-css
description: Build responsive admin panels, websites, and web UI using Final CSS components, utilities, grids, and themes. Use when Final CSS is requested or the project already uses final.css.
---

# Final CSS

Find the Final CSS stylesheet linked from the page or imported by the application. Use that version to verify selectors, responsive variants, and theme tokens. **Keep final.css read-only.** Compose existing components and utilities first. Put missing styles and overrides in a separate stylesheet such as `custom.css`, loaded after the library.

Write responsive prefixes literally in HTML, such as `max-sm:grid-cols-1`. In CSS the selector escapes the colon as `.max-sm\:grid-cols-1`. For full pages, consult the [official templates](https://finalcss.com/templates.html) or `html-templates/` in the library checkout.

## Layout examples

Read only the examples needed for the page. Adapt the markup to the project’s content, routes, and assets. Reuse its loaded Final CSS and verify each class and breakpoint variant against that version. Put complex layout rules in a separate `custom.css` loaded after the library.

- [Site headers and mobile navigation](examples/site-headers.md)
- [Vertical sidebar navigation](examples/sidebar-navigation.md)
- [Responsive admin and dashboard layouts](examples/admin-layout.md)
- [Simple and multi-column footers](examples/site-footers.md)
- [Feature-card grids](examples/site-features.md)
- [Landing page sections](examples/landing-sections.md)
- [Order, sign-up, and login forms](examples/forms.md)
- [Native modal dialogs](examples/dialogs.md)
- [Responsive data tables](examples/tables.md)

## Setup and layout

- [Breakpoints](references/doc-base-breakpoints.md)
- [Customization](references/doc-base-customize.md)
- [Grid system](references/doc-base-grid.md)
- [Theme & colors](references/doc-base-theme.md)

## Components

- [Alert](references/doc-component-alert.md)
- [Avatar](references/doc-component-avatar.md)
- [Badge](references/doc-component-badge.md)
- [Button](references/doc-component-button.md)
- [Card](references/doc-component-card.md)
- [Dialog](references/doc-component-dialog.md)
- [Dropdown](references/doc-component-dropdown.md)
- [Check & Radio](references/doc-component-form-check-radio.md)
- [Inputs and labels](references/doc-component-form-input.md)
- [Select](references/doc-component-form-select.md)
- [Switch toggle](references/doc-component-form-switch.md)
- [Nav menu](references/doc-component-nav.md)
- [Progress](references/doc-component-progress.md)
- [Pulse](references/doc-component-pulse.md)
- [Table](references/doc-component-table.md)
- [Tabs](references/doc-component-tabs.md)
- [Tag / chips](references/doc-component-tag-chips.md)
- [Toast](references/doc-component-toast.md)
- [Tooltip](references/doc-component-tooltip.md)

## Utilities

- [Background](references/doc-utility-background.md)
- [Border radius](references/doc-utility-border-radius.md)
- [Border style / color](references/doc-utility-border-style.md)
- [Columns](references/doc-utility-columns.md)
- [Cursor](references/doc-utility-cursor.md)
- [Display (block, flex)](references/doc-utility-display-layout.md)
- [Float](references/doc-utility-float.md)
- [Gap](references/doc-utility-gap.md)
- [Gradient](references/doc-utility-gradient.md)
- [List](references/doc-utility-list.md)
- [Margin](references/doc-utility-margin.md)
- [Object fit](references/doc-utility-object-fit.md)
- [Opacity](references/doc-utility-opacity.md)
- [Order](references/doc-utility-order.md)
- [Overflow](references/doc-utility-overflow.md)
- [Padding](references/doc-utility-padding.md)
- [Positions](references/doc-utility-position.md)
- [Ratio](references/doc-utility-ratio.md)
- [Scale](references/doc-utility-scale.md)
- [Shadow](references/doc-utility-shadow.md)
- [Size (width, height)](references/doc-utility-size.md)
- [Article typography (article-wrap)](references/doc-utility-text-article.md)
- [Text color](references/doc-utility-text-color.md)
- [Text size](references/doc-utility-text-size.md)
- [Text style](references/doc-utility-text-style.md)
- [Vertical align](references/doc-utility-vertical-align.md)
- [Visibility](references/doc-utility-visibility.md)
- [White-space](references/doc-utility-whitespace.md)
- [Z-index](references/doc-utility-z-index.md)

## Maintaining the references

Refresh the affected topic from its counterpart in the repository `docs-md/` directory. Check selectors, variants, and required markup against `css/final.css`, preserve project-specific override guidance, and link new topics here.

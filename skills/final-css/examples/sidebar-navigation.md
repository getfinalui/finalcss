# Vertical sidebar navigation

## Text-only sidebar

Put `nav nav-col` on the list and `nav-link` on each anchor. The column layout makes each link fill its list item, so the whole row is clickable. Use a named `nav` landmark and set both `active` and `aria-current="page"` on the link for the current route.

```html
<nav aria-label="Admin sections">
  <ul class="nav nav-col m-0 p-0">
    <li><a href="/admin/dashboard" class="nav-link active" aria-current="page">Dashboard</a></li>
    <li><a href="/admin/products" class="nav-link">Products</a></li>
    <li><a href="/admin/customers" class="nav-link">Customers</a></li>
  </ul>
</nav>
```

## Icons beside labels

The link already aligns its children and adds a gap. Keep a visible label and hide its decorative icon from assistive technology. To outline the current row, use `border-color-primary` on the active link and `border-color-transparent` on its siblings so every row reserves the same border space.

```html
<nav aria-label="Admin sections">
  <ul class="nav nav-col m-0 p-0">
    <li>
      <a href="/admin/dashboard" class="nav-link border border-color-primary active" aria-current="page">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/>
        </svg>
        <span>Dashboard</span>
      </a>
    </li>
    <li>
      <a href="/admin/products" class="nav-link border border-color-transparent">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M4 7h16v13H4zM3 4h18v3H3zM9 11h6"/>
        </svg>
        <span>Products</span>
      </a>
    </li>
    <li>
      <a href="/admin/customers" class="nav-link border border-color-transparent">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="9" cy="7" r="3"/><path d="M3 20v-2a6 6 0 0 1 12 0v2M16 4a3 3 0 0 1 0 6m2 3a5 5 0 0 1 3 5v2"/>
        </svg>
        <span>Customers</span>
      </a>
    </li>
  </ul>
</nav>
```

## Compact icon rail

Use a fixed-width list with `flex-nowrap` to keep every row within the rail. Stack the icon above the label. Set the label to the available width with `w-full` so `text-truncate` can add an ellipsis. Keep the complete label in the HTML for the link’s accessible name.

```html
<nav aria-label="Admin sections">
  <ul class="nav nav-col flex-nowrap w-20 m-0 p-0">
    <li>
      <a href="/admin/dashboard" class="nav-link flex-col pl-1 pr-1 pt-3 pb-3 text-center active" aria-current="page">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/>
        </svg>
        <span class="w-full text-truncate text-xs lh-sm">Dashboard</span>
      </a>
    </li>
    <li>
      <a href="/admin/products" class="nav-link flex-col pl-1 pr-1 pt-3 pb-3 text-center">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M4 7h16v13H4zM3 4h18v3H3zM9 11h6"/>
        </svg>
        <span class="w-full text-truncate text-xs lh-sm">Products</span>
      </a>
    </li>
    <li>
      <a href="/admin/admin" class="nav-link flex-col pl-1 pr-1 pt-3 pb-3 text-center">
        <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
             fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
          <path d="M12 2 4 6v5c0 5 3 8 8 11 5-3 8-6 8-11V6l-8-4zM9 12l2 2 4-4"/>
        </svg>
        <span class="w-full text-truncate text-xs lh-sm">Account administration</span>
      </a>
    </li>
  </ul>
</nav>
```

## Grouped links with icon tiles

Use a visible heading and a separate list for each group. Give each icon tile a fixed size and `flex-shrink-0` so long labels do not squeeze it. The tile’s `bg-base` and `text-primary` follow the page theme. This pattern gives the icons a consistent shape while the active style stays on the entire link.

```html
<nav aria-label="Store administration">
  <h2 id="sidebar-catalog" class="text-sm text-secondary mb-2">Catalog</h2>
  <ul class="nav nav-col m-0 p-0" aria-labelledby="sidebar-catalog">
    <li>
      <a href="/admin/products" class="nav-link p-1 active" aria-current="page">
        <span class="w-8 h-8 d-flex flex-center flex-shrink-0 bg-base text-primary border rounded" aria-hidden="true">
          <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
               fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 7h16v13H4zM3 4h18v3H3zM9 11h6"/>
          </svg>
        </span>
        <span>Products</span>
      </a>
    </li>
    <li>
      <a href="/admin/customers" class="nav-link p-1">
        <span class="w-8 h-8 d-flex flex-center flex-shrink-0 bg-base text-primary border rounded" aria-hidden="true">
          <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
               fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="7" r="3"/><path d="M3 20v-2a6 6 0 0 1 12 0v2M16 4a3 3 0 0 1 0 6m2 3a5 5 0 0 1 3 5v2"/>
          </svg>
        </span>
        <span>Customers</span>
      </a>
    </li>
  </ul>

  <h2 id="sidebar-operations" class="text-sm text-secondary mt-4 mb-2">Operations</h2>
  <ul class="nav nav-col m-0 p-0" aria-labelledby="sidebar-operations">
    <li>
      <a href="/admin/shipments" class="nav-link p-1">
        <span class="w-8 h-8 d-flex flex-center flex-shrink-0 bg-base text-primary border rounded" aria-hidden="true">
          <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
               fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 5h11v12H3zM14 9h4l3 4v4h-7"/><circle cx="7" cy="18" r="2"/><circle cx="17" cy="18" r="2"/>
          </svg>
        </span>
        <span>Shipments</span>
      </a>
    </li>
    <li>
      <a href="/admin/reports" class="nav-link p-1">
        <span class="w-8 h-8 d-flex flex-center flex-shrink-0 bg-base text-primary border rounded" aria-hidden="true">
          <svg aria-hidden="true" focusable="false" width="20" height="20" viewBox="0 0 24 24"
               fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 4v16h16M8 16v-3m4 3V9m4 7V6"/>
          </svg>
        </span>
        <span>Reports</span>
      </a>
    </li>
  </ul>
</nav>
```

## Place the sidebar in a page

In a `row gap-4`, use a `col-12 md:col-3` sidebar and a `col-12 md:col-9` main column to stack them on small screens and place them side by side from `md:`. Replace the example routes with your application’s routes. If your project already has an SVG sprite, replace the inline shapes with `<use href="#your-icon-id"></use>` referencing an existing symbol and retain the decorative SVG attributes.

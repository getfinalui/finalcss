# Grid system - rows & columns

---

Final CSS includes two layout systems: a flexbox row and column grid inspired by Bootstrap, and CSS Grid utility classes inspired by Tailwind-style composition. Use rows and columns for familiar 12-column layouts, equal-width card lists, and responsive sidebar layouts. Use CSS Grid when you need explicit tracks, column spans, dashboard panels, footers, and more complex page sections.

Responsive: Yes

lg:classname, md:classname, sm:classname,

max-lg:classname, max-md:classname, max-sm:classname

---

## Core classes

The grid system starts with containers, rows, columns, CSS Grid templates, span utilities, and gap utilities. These classes are defined mainly in `scss/_grid-system.scss`, with spacing values coming from `scss/utilities/_gap.scss`.

### Class reference

Here are the main layout classes used to build grids.

| Class | Styles / behavior |
| --- | --- |
| container | width: 100%; max-width: 1280px; horizontal padding: 20px; centered |
| container-fluid | width: 100%; horizontal padding: 20px |
| row | display: flex; flex-wrap: wrap; uses negative margins and child padding for gutters |
| col | flex: 1 0 0 |
| col-auto | flex: 0 0 auto; width: auto |
| col-1 ... col-12 | 12-column percentage widths from 8.33333333% to 100% |
| row-cols-1 ... row-cols-12 | sets equal widths on direct children of a row |
| d-grid | display: grid |
| grid-cols-1 ... 12 | grid-template-columns: repeat(n, minmax(0, 1fr)) |
| grid-col-span-1 ... 12 | grid-column: auto / span n |
| grid-col-span-full | grid-column: 1 / -1 |

### Container example

Use `container` for centered content and `container-fluid` when a section should take the full available width.

    Centered container
    Fluid container

```html
<div class="container">Centered container</div>
<div class="container-fluid">Fluid container</div>
```

---

## Breakpoints with layout classes

Use the class without a prefix as the default style, then add responsive prefixes to override it at specific viewport sizes.

### Breakpoint reference

| Prefix | Media query | Common use |
| --- | --- | --- |
| max-sm: | max-width: 640px | Mobile overrides |
| max-md: | max-width: 920px | Large mobile / tablet overrides |
| max-lg: | max-width: 1200px | Tablet and smaller overrides |
| sm: | min-width: 641px | Small tablet and wider |
| md: | min-width: 921px | Large tablet and wider |
| lg: | min-width: 1201px | Desktop and wider |

### Mobile-first layout classes

Start with the smallest layout, then add larger breakpoints. This pattern is common in app shells and responsive content blocks.

      Sidebar
      Main content

```html
<!-- Column by default, row on large screens and wider -->
<div class="d-flex flex-col lg:flex-row gap-3">
  <div>Sidebar</div>
  <div class="flex-grow">Main content</div>
</div>
```

### Desktop-first layout classes

Desktop-first works the other way: set the desktop/default layout first, then override smaller screens with max-width prefixes.

      Filters
      Results

```html
<!-- Row by default, column on mobile -->
<div class="d-flex flex-row max-sm:flex-col gap-3">
  <div>Filters</div>
  <div class="flex-grow">Results</div>
</div>
```

---

## Rows and columns

Use `.row` with `.col-*` classes when you want familiar 12-column flexbox layout behavior. Each direct child of `.row` receives gutter padding automatically. Combine rows with `gap-*`, `gap-rows-*`, or `gap-cols-*` to control gutters.

### Basic example

        col-4

        col-4

        col-4

```html
<div class="row gap-4">
  <div class="col-4">col-4</div>
  <div class="col-4">col-4</div>
  <div class="col-4">col-4</div>
</div>
```

### Admin sidebar with flex columns

Stack the two sections on small screens. From 921px, allocate four of twelve columns to navigation and eight to the report.

```html
<div class="container-fluid">
  <div class="row gap-4">
    <aside class="col-12 md:col-4"><nav aria-label="Reports">Reports</nav></aside>
    <main class="col-12 md:col-8"><h1>Monthly report</h1></main>
  </div>
</div>
```

A row wraps. Place each column directly inside it. The row implements gutters with negative margins on the row and padding and top margins on its children. Gap utilities supply gutter variables here. Put card backgrounds inside the column so the gutter stays visible. Use sibling `col` elements to share space equally or set `row-cols-3` on the row to size direct children three across.

### The same sidebar with CSS Grid

```html
<div class="container-fluid">
  <div class="d-grid grid-cols-1 md:grid-cols-12 gap-4">
    <aside class="md:grid-col-span-4"><nav aria-label="Reports">Reports</nav></aside>
    <main class="md:grid-col-span-8"><h1>Monthly report</h1></main>
  </div>
</div>
```

Here the parent defines tracks and native gap. Each child spans one track by default. Apply the wider spans at the same breakpoint that creates twelve tracks.

### Card grid that stacks on mobile

```html
<section aria-label="Reports" class="d-grid grid-cols-3 max-sm:grid-cols-1 gap-4">
  <article class="card"><div class="card-body">Sales</div></article>
  <article class="card"><div class="card-body">Inventory</div></article>
  <article class="card"><div class="card-body">Returns</div></article>
</section>
```

Use `row-cols-auto` on a flex row for content-width children. On a CSS Grid container, `grid-cols-none` clears explicit columns and `grid-cols-subgrid` adopts parent tracks when the container is itself a grid item. On a child, `grid-col-auto` or `grid-row-auto` restores automatic placement. Use `grid-row-span-1` through `grid-row-span-12` for row spans or `grid-row-span-full` for all explicit rows. These grid helpers also accept breakpoint prefixes.

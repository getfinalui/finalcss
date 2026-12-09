# Navigation Menu (`.nav`)

---

The `.nav` component is a flexible utility for creating lists of navigation links (often referred to as navbars, tabs, or menus). It uses `display: flex` and various utility classes to support both horizontal (`.nav-row`) and vertical (`.nav-col`) layouts, with built-in active and hover states for clear interaction feedback.

- When to use it: For primary navigation bars, secondary tab menus, or footers where a list of links needs consistent styling and layout control.

- Don't use for: Complex application sidebars requiring multi-level collapse functionality or breadcrumbs (which require a distinct, simpler visual style).

- Dark mode: Automatic

- SCSS file: `/scss/components/_nav.scss`

---

## Basic examples (Row and List)

The primary structure can be created either using pure anchor tags inside a `nav` or using a standard unordered list (`ul`) with list items (`li`) for better semantic structure when using dropdowns or more complex items.

             Home
            About
            Services
            Disabled

- [Dashboard](#)

- [Reports](#)

- [Settings](#)

```html
 <nav class="nav nav-row">
    <a class="nav-link active" href="#"> Home </a>
    <a class="nav-link" href="#">About</a>
    <a class="nav-link" href="#">Services</a>
    <a class="nav-link disabled" href="#">Disabled</a>
</nav>

<ul class="nav nav-row">
    <li class="item-nav">
        <a class="nav-link active" href="#"> Dashboard </a>
    </li>
    <li class="item-nav">
        <a class="nav-link" href="#">Reports</a>
    </li>
    <li class="item-nav">
        <a class="nav-link" href="#">Settings</a>
    </li>
</ul>
```

---

## More example variants

#### Underline Style (`.nav-underline`)

             Documentation
             Tutorials
             API

#### Vertical Column (`.nav-col`)

             Profile
             Notifications
             Billing

#### Dropdown Integration

- [Products](#)

- [More](#) [Pricing](#) [Contact Sales](#) [Legal](#)

```html
 <!-- Underline Style -->
<nav class="nav nav-underline">
    <a href="#" class="nav-link active"> Documentation </a>
    <a href="#" class="nav-link"> Tutorials </a>
    <a href="#" class="nav-link"> API </a>
</nav>

<!-- Vertical Column -->
<nav class="nav nav-col w-40">
    <a href="#" class="nav-link"> Profile </a>
    <a href="#" class="nav-link active"> Notifications </a>
    <a href="#" class="nav-link"> Billing </a>
</nav>

<!-- Dropdown Integration -->
<ul class="nav nav-row">
    <li class="item-nav">
        <a class="nav-link active" href="#"> Products </a>
    </li>
    <li class="item-nav group">
        <a class="nav-link" href="#"> More <i class="icon-dropdown"></i> </a>
        <nav class="dropdown lg:min-w-60 group-hover:d-block d-none">
            <a class="dropdown-item" href="#">Pricing</a>
            <a class="dropdown-item" href="#">Contact Sales</a>
            <hr>
            <a class="dropdown-item" href="#">Legal</a>
        </nav>
    </li>
</ul>
```

Use `nav-horizontal` or `nav-row` for a horizontal list, and `nav-vertical` or `nav-col` for a vertical list. Add `nav-compact` to the container for tighter spacing on descendant `nav-link` elements.

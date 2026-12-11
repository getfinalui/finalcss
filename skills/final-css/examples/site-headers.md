# Site headers

## Always-visible navigation

Use this layout for a short set of links. The brand and navigation stack on narrow screens. The links can wrap, and from `lg:` the header lays out in one row. Use real page routes or matching section IDs.

```html
<header class="border-bottom bg-base">
  <div class="container d-flex flex-col lg:flex-row align-items-center lg:justify-content-between gap-2 pt-2 pb-2">
    <a href="/" class="text-xl font-semibold text-base text-decoration-none">Studio North</a>
    <nav aria-label="Primary">
      <ul class="nav flex-wrap justify-content-center">
        <li><a href="/#about" class="nav-link">About</a></li>
        <li><a href="/#features" class="nav-link">Features</a></li>
        <li><a href="/#faq" class="nav-link">FAQ</a></li>
      </ul>
    </nav>
    <a href="/register" class="btn btn-primary rounded-full">Get started</a>
  </div>
</header>
```

## Mobile menu with a desktop row

The menu button toggles navigation below the `md:` breakpoint. At `md:` and above, `md:d-block` keeps navigation visible. Put the CTA inside the navigation so either layout can reach it. Use a unique menu ID and set the button’s `aria-controls` to that ID.

```html
<header class="border-bottom bg-base pt-2 pb-2">
  <div class="container md:d-flex md:align-items-center md:justify-content-between gap-3">
    <div class="d-flex align-items-center justify-content-between gap-2">
      <a href="/" class="text-xl font-semibold text-base text-decoration-none">Studio North</a>
      <button id="primary-menu-button" type="button" class="btn btn-default md:d-none"
              onclick="toggleMenu(this)"
              aria-controls="primary-menu" aria-expanded="false">Menu</button>
    </div>

    <nav id="primary-menu" class="d-none md:d-block mt-2 md:mt-0" aria-label="Primary">
      <ul class="nav flex-col md:flex-row md:align-items-center">
        <li><a href="/#features" class="nav-link">Features</a></li>
        <li><a href="/#faq" class="nav-link">FAQ</a></li>
        <li><a href="/login" class="nav-link">Log in</a></li>
        <li><a href="/register" class="btn btn-primary">Get started</a></li>
      </ul>
    </nav>
  </div>
</header>
```

The helper reads its target from the button, so you can reuse it for other menus.

```javascript
function toggleMenu(button) {
  const menu = document.getElementById(button.getAttribute("aria-controls"));
  const hidden = menu.classList.toggle("d-none");
  button.setAttribute("aria-expanded", String(!hidden));
}
```

## Header with a profile dropdown

Keep the profile trigger beside the desktop links so the account stays available at every width. Place the trigger and dropdown in the same `item-nav` wrapper. The wrapper anchors the absolute dropdown, and `right-0` aligns it with the trigger’s right edge. Auto left margin keeps the trigger on the right if the row wraps. The mobile button opens the same primary links below `lg:`.

```html
<header class="pt-2 pb-2 border-bottom">
  <div class="container max-sm:pl-2 max-sm:pr-2">
    <div class="d-flex max-lg:flex-wrap gap-2 align-items-center justify-content-between">
      <div class="d-flex align-items-center gap-2">
        <button type="button" class="btn btn-default lg:d-none" onclick="toggleMenu(this)"
                aria-controls="profile-header-nav" aria-expanded="false">Menu</button>
        <a href="/" class="text-xl font-medium text-base text-decoration-none">Studio North</a>
      </div>

      <nav id="profile-header-nav" class="d-none lg:d-block lg:ml-auto max-lg:w-full max-lg:order-3"
           aria-label="Primary">
        <ul class="nav nav-col lg:flex-row">
          <li><a href="/" class="nav-link active" aria-current="page">Home</a></li>
          <li><a href="/services" class="nav-link">Services</a></li>
          <li><a href="/contact" class="nav-link">Contact</a></li>
        </ul>
      </nav>

      <div class="item-nav max-lg:ml-auto" onkeydown="closeHeaderDropdown(event)">
        <button type="button" class="nav-link border-0 bg-transparent has-icon-dropdown"
                onclick="toggleMenu(this)" aria-controls="profile-header-account" aria-expanded="false">
          <span class="avatar avatar-sm" aria-hidden="true">A</span>
          <span>Profile</span>
        </button>
        <ul id="profile-header-account" class="dropdown right-0 d-none">
          <li><a class="dropdown-item" href="/account">Profile</a></li>
          <li><a class="dropdown-item" href="/account/settings">Account settings</a></li>
        </ul>
      </div>
    </div>
  </div>
</header>
```

## Header with a search input

Keep the brand, primary links, search, and actions in the same flex row on desktop. Give search one desktop width, here `lg:col-3`. At smaller widths, let the row wrap and make the form full width. Submit to the project’s search route with a named `q` field and an accessible label.

```html
<header class="pt-2 pb-2 border-bottom">
  <div class="container max-sm:pl-2 max-sm:pr-2">
    <div class="d-flex max-lg:flex-wrap flex-row gap-3 align-items-center justify-content-between">
      <div class="flex-shrink-0 d-flex align-items-center gap-2">
        <button type="button" class="btn btn-default lg:d-none" onclick="toggleMenu(this)"
                aria-controls="search-header-nav" aria-expanded="false">Menu</button>
        <a href="/" class="text-xl font-medium text-base text-decoration-none">Studio North</a>
      </div>

      <nav id="search-header-nav" class="d-none lg:d-block lg:mr-auto max-lg:w-full max-lg:order-3"
           aria-label="Primary">
        <ul class="nav nav-col lg:flex-row">
          <li><a href="/" class="nav-link active" aria-current="page">Home</a></li>
          <li><a href="/services" class="nav-link">Services</a></li>
          <li><a href="/projects" class="nav-link">Projects</a></li>
        </ul>
      </nav>

      <form action="/search" method="get" role="search" class="col-12 lg:col-3 max-lg:order-2">
        <label for="header-search" class="visually-hidden">Search the site</label>
        <input id="header-search" name="q" type="search" class="form-control" placeholder="Search">
      </form>

      <div class="d-flex gap-1">
        <a href="/login" class="btn btn-default">Log in</a>
        <a href="/register" class="btn btn-primary">Sign up</a>
      </div>
    </div>
  </div>
</header>
```

## Multi-section e-commerce header

Use the top row for the brand, categories, search, and customer actions. The search and categories take their own rows at `max-sm:`, while a second navigation row provides quick links above that breakpoint. Keep the categories available through their trigger when the quick links are hidden. Use separate positioned wrappers for the category and cart panels.

```html
<header class="border-bottom">
  <div class="container max-sm:pl-2 max-sm:pr-2">
    <section class="d-flex flex-wrap pt-3 pb-3 gap-2 align-items-center justify-content-between">
      <a href="/" class="flex-shrink-0 text-xl font-medium text-base text-decoration-none">North Shop</a>

      <div class="relative max-sm:order-3 max-sm:w-full" onkeydown="closeHeaderDropdown(event)">
        <button type="button" class="btn max-sm:w-full btn-primary-subtle has-icon-dropdown"
                onclick="toggleMenu(this)" aria-controls="shop-header-categories" aria-expanded="false">
          All categories
        </button>
        <ul id="shop-header-categories" class="dropdown w-100 max-sm:w-full p-4 d-none">
          <li><a class="dropdown-item" href="/shop/home">Home and living</a></li>
          <li><a class="dropdown-item" href="/shop/office">Office</a></li>
          <li><a class="dropdown-item" href="/shop/all">Shop all</a></li>
        </ul>
      </div>

      <div class="flex-grow max-sm:order-2 max-sm:w-full">
        <form action="/shop/search" method="get" role="search" class="d-flex w-full">
          <div class="relative w-full">
            <label for="shop-header-search" class="visually-hidden">Search products</label>
            <input id="shop-header-search" name="q" type="search" class="form-control rounded-right-0"
                   placeholder="Search products">
          </div>
          <button type="submit" class="btn btn-default rounded-left-0">Search</button>
        </form>
      </div>

      <div class="d-flex gap-1 ml-auto lg:justify-content-end">
        <a href="/login" class="btn">Sign in</a>
        <a href="/wishlist" class="btn d-none lg:d-inline-flex">Wishlist</a>
        <div class="relative" onkeydown="closeHeaderDropdown(event)">
          <button type="button" class="btn has-icon-dropdown" onclick="toggleMenu(this)"
                  aria-controls="shop-header-cart" aria-expanded="false">Cart (0)</button>
          <div id="shop-header-cart" class="dropdown right-0 d-none">
            <p class="text-secondary p-3 text-center min-w-60">Your cart is empty.</p>
            <a class="dropdown-item" href="/cart">View cart</a>
          </div>
        </div>
      </div>
    </section>

    <nav class="pt-2 pb-2 border-top max-sm:hidden" aria-label="Shop shortcuts">
      <ul class="nav">
        <li><a class="nav-link" href="/shop/new">New arrivals</a></li>
        <li><a class="nav-link" href="/shop/sale">Sale</a></li>
        <li><a class="nav-link" href="/help">Help</a></li>
      </ul>
    </nav>
  </div>
</header>
```

## Header with an underline navigation dropdown

Use `nav-underline` on the main list. Put `active` on the current `item-nav` and `aria-current="page"` on its link. Keep the dropdown and its disclosure button inside the same list item so the panel anchors below it. The trigger works with a click, tap, or keyboard activation. The pointer handlers also support the template’s desktop hover behavior.

```html
<header class="border-bottom">
  <div class="container">
    <div class="d-flex max-lg:flex-wrap gap-2 max-lg:pt-2 max-lg:pb-2 align-items-center justify-content-between">
      <div class="d-flex align-items-center gap-2">
        <button type="button" class="btn btn-default lg:d-none" onclick="toggleMenu(this)"
                aria-controls="underline-header-nav" aria-expanded="false">Menu</button>
        <a href="/" class="text-xl font-medium text-base text-decoration-none">Studio North</a>
      </div>

      <nav id="underline-header-nav" class="d-none lg:d-block max-lg:w-full max-lg:order-3" aria-label="Primary">
        <ul class="nav nav-underline max-lg:flex-col">
          <li class="item-nav active"><a href="/" class="nav-link" aria-current="page">Home</a></li>
          <li class="item-nav"><a href="/projects" class="nav-link">Projects</a></li>
          <li class="item-nav" onpointerenter="previewHeaderDropdown(event, true)"
              onpointerleave="previewHeaderDropdown(event, false)" onkeydown="closeHeaderDropdown(event)">
            <button type="button" class="nav-link border-0 bg-transparent has-icon-dropdown"
                    onclick="toggleMenu(this)" aria-controls="underline-header-resources"
                    aria-expanded="false">Resources</button>
            <ul id="underline-header-resources" class="dropdown lg:min-w-45 d-none">
              <li><a class="dropdown-item" href="/docs">Documentation</a></li>
              <li><a class="dropdown-item" href="/guides">Guides</a></li>
            </ul>
          </li>
        </ul>
      </nav>

      <div class="d-flex gap-1">
        <a href="/login" class="btn btn-default">Log in</a>
        <a href="/register" class="btn btn-primary">Sign up</a>
      </div>
    </div>
  </div>
</header>
```

## Shared dropdown behavior

Use the existing `toggleMenu` helper for all four headers. Each button controls the element named in its `aria-controls`. Start dropdown panels with `d-none` and buttons with `aria-expanded="false"`. Use unique IDs when placing multiple patterns on one page. Include these additional functions for Escape handling and the optional mouse hover on the underline navigation.

```javascript
function closeHeaderDropdown(event) {
  if (event.key !== "Escape") return;
  const button = event.currentTarget.querySelector('button[aria-expanded="true"]');
  if (!button) return;
  toggleMenu(button);
  button.focus();
}

function previewHeaderDropdown(event, open) {
  if (event.pointerType !== "mouse") return;
  const group = event.currentTarget;
  const button = group.querySelector("button[aria-controls]");
  if (!open && group.contains(document.activeElement)) return;
  if ((button.getAttribute("aria-expanded") === "true") !== open) toggleMenu(button);
}
```

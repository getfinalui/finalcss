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

# Site footers

## Simple footer

Use one row for the site name and a short set of links. Stack the content below `lg:` and allow links to wrap.

```html
<footer class="border-top pt-12 pb-12">
  <div class="container d-flex flex-col lg:flex-row align-items-center lg:justify-content-between gap-3">
    <p>&copy; Studio North</p>
    <nav class="nav flex-wrap justify-content-center" aria-label="Footer">
      <a href="/about" class="nav-link">About</a>
      <a href="/contact" class="nav-link">Contact</a>
      <a href="/privacy" class="nav-link">Privacy</a>
    </nav>
  </div>
</footer>
```

## Multi-column footer

Use equal-width row children for the brand and link groups. The groups stack by default, switch to two columns at `sm:`, and use three at `md:`. The theme utilities keep the surface and text readable in either theme.

```html
<footer class="bg-secondary text-base border-top pt-12 pb-8">
  <div class="container">
    <div class="row row-cols-1 sm:row-cols-2 md:row-cols-3 gap-4">
      <div>
        <a href="/" class="text-xl font-semibold text-base text-decoration-none">Studio North</a>
        <p class="text-secondary mt-2">Tools for small teams.</p>
      </div>
      <nav aria-labelledby="footer-product">
        <h2 id="footer-product" class="text-lg mb-2">Product</h2>
        <ul class="nav nav-col nav-compact">
          <li><a href="/#features" class="nav-link">Features</a></li>
          <li><a href="/pricing" class="nav-link">Pricing</a></li>
        </ul>
      </nav>
      <nav aria-labelledby="footer-company">
        <h2 id="footer-company" class="text-lg mb-2">Company</h2>
        <ul class="nav nav-col nav-compact">
          <li><a href="/about" class="nav-link">About</a></li>
          <li><a href="/contact" class="nav-link">Contact</a></li>
        </ul>
      </nav>
    </div>
    <p class="border-top mt-8 pt-4 text-secondary">&copy; Studio North</p>
  </div>
</footer>
```

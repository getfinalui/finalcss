# Feature boxes

Use `row-cols-1 md:row-cols-3` for one card per row below 921px and three from 921px. Put each colored card inside a direct row child so the child padding creates visible gutters. Give the card `h-full` when cards on the same row should be equally tall.

```html
<section id="features" class="pt-16 pb-16" aria-labelledby="features-title">
  <div class="container">
    <header class="text-center mb-8">
      <h2 id="features-title" class="text-3xl md:text-5xl mb-3">Manage your menu in one place</h2>
      <p class="text-lg text-secondary">Publish updates across your website, tablets, and QR menus.</p>
    </header>

    <div class="row row-cols-1 md:row-cols-3 gap-4">
      <div>
        <article class="card h-full border-0 rounded-xl bg-red-100">
          <div class="card-body">
            <h3 class="text-xl mb-2">Tablet menus</h3>
            <p>Give guests a menu they can browse on a tablet.</p>
          </div>
        </article>
      </div>
      <div>
        <article class="card h-full border-0 rounded-xl bg-purple-100">
          <div class="card-body">
            <h3 class="text-xl mb-2">Restaurant website</h3>
            <p>Publish opening hours, menus, and contact information online.</p>
          </div>
        </article>
      </div>
      <div>
        <article class="card h-full border-0 rounded-xl bg-blue-100">
          <div class="card-body">
            <h3 class="text-xl mb-2">Table QR codes</h3>
            <p>Let guests open the latest menu on their phones.</p>
          </div>
        </article>
      </div>
    </div>
  </div>
</section>
```

Add an image before a card’s heading when it demonstrates the feature. Use an image supplied by the project and provide alternative text for meaningful content.

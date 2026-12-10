# Landing page sections

## Section wrapper

Put vertical spacing on the section and use `container` for its centered content. Give sections stable IDs if the header links to them.

```html
<section id="about" class="pt-16 pb-16 lg:pt-20 lg:pb-20" aria-labelledby="about-title">
  <div class="container">
    <h2 id="about-title" class="text-3xl mb-3">About the service</h2>
    <p>Publish your menu across the devices your guests already use.</p>
  </div>
</section>
```

## Centered hero with email form

Use the page’s `main` landmark around its main content and use the hero’s `h1` for the page title. The form stacks by default and becomes a row from `sm:`. The field can shrink and the button keeps its intrinsic width. Replace `/subscribe` with the application’s endpoint.

```html
<section class="bg-neutral-200 pt-10 pb-10 lg:pt-20 lg:pb-20" aria-labelledby="hero-title">
  <div class="container">
    <div class="ml-auto mr-auto text-center mb-6" style="max-width: 800px;">
      <h1 id="hero-title" class="font-bold text-4xl lg:text-7xl mb-4">Publish your menu everywhere</h1>
      <p class="text-xl">Update once and share the latest menu on tablets, phones, and your website.</p>
    </div>

    <form action="/subscribe" method="post" class="ml-auto mr-auto" style="max-width: 420px;">
      <label for="hero-email" class="form-label d-block">Email address</label>
      <div class="d-flex flex-col sm:flex-row gap-2 border rounded-lg bg-base p-3">
        <input id="hero-email" name="email" type="email" class="form-control sm:flex-1"
               autocomplete="email" required>
        <button type="submit" class="btn btn-primary flex-shrink-0">Get access</button>
      </div>
    </form>
  </div>
</section>
```

## Image left, text right

Place the photograph first in the markup when the image introduces the section. Below `md:`, the image sits above the text. Use `md:col-6` for each half and put the content inside each row child. Replace paths and alternative text with the project’s own media.

```html
<section class="pt-10 pb-10" aria-labelledby="website-title">
  <div class="container">
    <div class="row gap-4 align-items-center">
      <div class="col-12 md:col-6">
        <img class="d-block w-full h-auto rounded-lg" src="images/menu-editor.jpg" width="640" height="400"
             alt="Menu editor showing categories and prices">
      </div>
      <div class="col-12 md:col-6">
        <h2 id="website-title" class="text-2xl lg:text-5xl mb-3">Give your restaurant a website</h2>
        <ul class="list-style-disc pl-5 mb-4">
          <li class="mb-2">Publish opening hours and contact information.</li>
          <li>Update menus without rebuilding the page.</li>
        </ul>
        <a href="/register" class="btn btn-primary">Create a website</a>
      </div>
    </div>
  </div>
</section>
```

## Text left, image right

Put the text first in the markup when it sets up the image. This keeps mobile and wide layouts in the same reading order.

```html
<section class="pt-10 pb-10 bg-secondary" aria-labelledby="search-title">
  <div class="container">
    <div class="row gap-4 align-items-center">
      <div class="col-12 md:col-6">
        <h2 id="search-title" class="text-2xl lg:text-5xl mb-3">Help guests find your menu</h2>
        <p class="text-lg mb-4">Share a link to your current menu on social profiles and listings.</p>
        <a href="/register" class="btn btn-primary">Get started</a>
      </div>
      <div class="col-12 md:col-6">
        <img class="d-block w-full h-auto rounded-lg" src="images/mobile-menu.jpg" width="640" height="400"
             alt="Restaurant menu displayed on a phone">
      </div>
    </div>
  </div>
</section>
```

## Background-image testimonial

Use the project’s photo as decoration and keep the quotation as HTML. The custom background surface and readable overlay live in `custom.css`, loaded after Final CSS. Use an approved quote and attribution when adapting the sample.

```html
<section class="pt-5 pb-5" aria-label="Customer testimonial">
  <div class="container">
    <div class="testimonial-banner rounded-lg">
      <figure class="testimonial-quote p-5 lg:p-8 rounded-lg">
        <blockquote class="m-0 text-xl">
          <p>“We change a price once and every menu shows the update.”</p>
        </blockquote>
        <figcaption class="mt-3">Sample restaurant owner</figcaption>
      </figure>
    </div>
  </div>
</section>
```

```css
.testimonial-banner {
  min-height: 24rem;
  display: grid;
  align-items: end;
  padding: clamp(1rem, 4vw, 3rem);
  background: #25303b url("../images/restaurant.jpg") center / cover no-repeat;
}

.testimonial-quote {
  width: min(100%, 34rem);
  margin: 0;
  color: #fff;
  background-color: rgb(0 0 0 / 80%);
}

@media (min-width: 1201px) {
  .testimonial-quote {
    justify-self: end;
  }
}
```

## Plain FAQ

Keep answers visible in the markup and use an `h3` for each question. A centered content block helps keep long answers readable.

```html
<section id="faq" class="pt-10 pb-10" aria-labelledby="faq-title">
  <div class="container">
    <div class="ml-auto mr-auto" style="max-width: 780px;">
      <h2 id="faq-title" class="text-3xl md:text-5xl text-center mb-6">Frequently asked questions</h2>
      <div class="d-grid gap-2">
        <article class="border-bottom pt-2 pb-4">
          <h3 class="text-lg mb-1">How do guests open the menu?</h3>
          <p>They can scan a QR code at the table or open the menu link.</p>
        </article>
        <article class="border-bottom pt-2 pb-4">
          <h3 class="text-lg mb-1">How do I update a price?</h3>
          <p>Edit the item in your account and publish the updated menu.</p>
        </article>
      </div>
    </div>
  </div>
</section>
```

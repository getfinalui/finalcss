# Order, sign-up, and login forms

Use `form-label` and match each label’s `for` to the control’s unique `id`. Give submitted controls a `name`. The routes below are application integration points. Connect them to your handlers for validation, error messages, and successful submission.

## Order form with summary

Keep grouped fields in `fieldset` elements with visible legends. Stack the summary below the fields on smaller screens and use an 8/4 split from `lg:`. Calculate totals from the actual order on the server.

```html
<form action="/orders" method="post" class="container">
  <h1 class="mb-5">Place your order</h1>
  <div class="row gap-4">
    <div class="col-12 lg:col-8">
      <div class="card">
        <div class="card-body">
          <fieldset class="mb-5">
            <legend class="text-xl font-semibold mb-3">Delivery method</legend>
            <label class="d-flex align-items-center mb-2">
              <input class="input-check" type="radio" name="delivery" value="pickup" checked>
              Pickup
            </label>
            <label class="d-flex align-items-center">
              <input class="input-check" type="radio" name="delivery" value="courier">
              Courier delivery
            </label>
          </fieldset>

          <fieldset>
            <legend class="text-xl font-semibold mb-3">Contact details</legend>
            <div class="row gap-3">
              <div class="col-12 md:col-6">
                <label class="form-label d-block" for="order-name">Full name</label>
                <input class="form-control" id="order-name" name="name" autocomplete="name" required>
              </div>
              <div class="col-12 md:col-6">
                <label class="form-label d-block" for="order-email">Email address</label>
                <input class="form-control" id="order-email" name="email" type="email"
                       autocomplete="email" required>
              </div>
            </div>
          </fieldset>
        </div>
      </div>
    </div>

    <aside class="col-12 lg:col-4" aria-labelledby="order-summary-title">
      <div class="card">
        <div class="card-body">
          <h2 id="order-summary-title" class="text-xl mb-3">Order summary</h2>
          <dl>
            <div class="d-flex justify-content-between gap-2 mb-2">
              <dt>Subtotal</dt><dd class="m-0">$24.00</dd>
            </div>
            <div class="d-flex justify-content-between gap-2">
              <dt>Total before delivery</dt><dd class="m-0">$24.00</dd>
            </div>
          </dl>
          <button type="submit" class="btn btn-primary w-full mt-3">Continue to review</button>
        </div>
      </div>
    </aside>
  </div>
</form>
```

## Sign-up form

Match the name-field columns at the same breakpoint. Leave the email and password fields full width.

```html
<section class="card ml-auto mr-auto" style="max-width: 640px;" aria-labelledby="signup-title">
  <div class="card-body">
    <h1 id="signup-title" class="text-2xl mb-4">Create an account</h1>

    <form action="/register" method="post">
      <div class="row gap-3">
        <div class="col-12 md:col-6">
          <label class="form-label d-block" for="signup-first">First name</label>
          <input class="form-control" id="signup-first" name="given_name" autocomplete="given-name" required>
        </div>
        <div class="col-12 md:col-6">
          <label class="form-label d-block" for="signup-last">Last name</label>
          <input class="form-control" id="signup-last" name="family_name" autocomplete="family-name" required>
        </div>
        <div class="col-12">
          <label class="form-label d-block" for="signup-email">Email address</label>
          <input class="form-control" id="signup-email" name="email" type="email"
                 autocomplete="email" required>
        </div>
        <div class="col-12">
          <label class="form-label d-block" for="signup-password">Password</label>
          <input class="form-control" id="signup-password" name="password" type="password"
                 autocomplete="new-password" required>
        </div>
      </div>
      <button class="btn btn-primary w-full mt-4" type="submit">Create account</button>
    </form>
  </div>
</section>
```

## Login form

Use a single-column card with visible labels. When email is the login identifier, `autocomplete="username"` lets password managers recognize it as the account name.

```html
<section class="card ml-auto mr-auto" style="max-width: 420px;" aria-labelledby="login-title">
  <div class="card-body">
    <h1 id="login-title" class="text-2xl mb-4">Log in</h1>

    <form action="/login" method="post">
      <div class="mb-4">
        <label class="form-label d-block" for="login-email">Email address</label>
        <input class="form-control" id="login-email" name="email" type="email"
               autocomplete="username" required>
      </div>
      <div class="mb-4">
        <label class="form-label d-block" for="login-password">Password</label>
        <input class="form-control" id="login-password" name="password" type="password"
               autocomplete="current-password" required>
      </div>
      <button class="btn btn-primary w-full" type="submit">Log in</button>
      <a class="d-block mt-3" href="/reset-password">Forgot password?</a>
    </form>
  </div>
</section>
```

# Checkbox & Radio

---

Custom styled checkbox and radio input components that provide consistent appearance across browsers. These form controls support various states including checked, disabled, and focused, with built-in accessibility features.

- When to use it: For single or multiple selection options in forms, surveys, settings panels, or any interface requiring user choice confirmation. The card-check variant works well for presenting mutually exclusive options with additional context.

- Don't use for: Toggle switches (use a dedicated toggle component), dropdown selections with many options (use select instead), or simple yes/no actions (use buttons).

- Dark mode: Automatic

- SCSS file: `/scss/components/_form-check-radio.scss`

---

For a mixed selection, set the checkbox DOM property `indeterminate` to true. The shipped `.input-check[type=checkbox]:indeterminate` rule draws the mixed-state mark.

## Basic checkbox example

        Default checkbox

        Checked checkbox

        Disabled checkbox

```html
<div class="form-check mb-3">
    <input class="input-check" type="checkbox" value="" id="check1">
    <label class="label-check" for="check1">Default checkbox</label>
  </div>
  <div class="form-check mb-3">
    <input class="input-check" type="checkbox" value="" id="check2" checked>
    <label class="label-check" for="check2">Checked checkbox</label>
  </div>
  <div class="form-check">
    <input class="input-check" type="checkbox" value="" id="check3" disabled>
    <label class="label-check" for="check3">Disabled checkbox</label>
  </div>
```

---

## Basic radio buttons

        Selected option

        Another option

        Disabled option

```html
<div class="form-check mb-3">
    <input class="input-check" type="radio" name="radioGroup1" id="radio1" checked>
    <label class="label-check" for="radio1">Selected option</label>
  </div>
  <div class="form-check mb-3">
    <input class="input-check" type="radio" name="radioGroup1" id="radio2">
    <label class="label-check" for="radio2">Another option</label>
  </div>
  <div class="form-check">
    <input class="input-check" type="radio" name="radioGroup1" id="radio3" disabled>
    <label class="label-check" for="radio3">Disabled option</label>
  </div>
```

---

## Card-style selection (radio buttons)

            Self pick-up

From nearest location

            Standard delivery

7-10 days after order

            Express Delivery

1-2 days after order

```html
<fieldset class="d-flex flex-col lg:flex-row gap-2">
      <label class="card-check d-flex p-3 rounded">
        <input class="input-check" name="delivery-type" type="radio" value="">
        <div class="ml-1">
          <span>Self pick-up</span>
          <p class="d-block mb-0 text-secondary">From nearest location</p>
        </div>
      </label>
      <label class="card-check d-flex p-3 rounded">
        <input class="input-check" name="delivery-type" type="radio" value="" checked>
        <div class="ml-1">
          <span>Standard delivery</span>
          <p class="d-block mb-0 text-secondary">7-10 days after order</p>
        </div>
      </label>

      <label class="card-check d-flex p-3 rounded">
        <input class="input-check" name="delivery-type" type="radio" value="">
        <div class="ml-1">
          <span>Express Delivery</span>
          <p class="d-block mb-0 text-secondary">1-2 days after order</p>
        </div>
      </label>
  </fieldset>
```

---

## Reverse layout

        Checkbox on the right

        Radio button on the right

```html
<div class="form-check form-check-reverse mb-3">
        <input class="input-check" type="checkbox" value="" id="reverseCheck1" checked>
        <label class="label-check" for="reverseCheck1">Checkbox on the right</label>
      </div>
      <div class="form-check form-check-reverse">
        <input class="input-check" type="radio" name="reverseRadio" id="reverseRadio1" checked>
        <label class="label-check" for="reverseRadio1">Radio button on the right</label>
      </div>
```

---

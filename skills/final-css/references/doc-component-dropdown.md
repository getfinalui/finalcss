# Dropdown

---

Dropdowns are toggleable, contextual overlays that display a list of links, actions, or content. They're commonly used for navigation menus, action lists, and selection interfaces that need to be hidden until triggered by user interaction.

- When to use it: Use dropdowns for displaying contextual menus, navigation options, user profile actions, or any list of options that would clutter the interface if always visible. Ideal for secondary actions, filtering options, or when space is limited.

- Don't use for: Primary navigation that should always be visible, form selects (use a native `<select>`), or critical information that users need to see immediately. Avoid for mobile-first designs where screen taps might be difficult.

- Dark mode: Automatic

- SCSS file: `/scss/components/_dropdown.scss`

---

## Basic example

          Open Menu

- [Action](#)

- [Another action](#)

- [Something else](#)

```html
<div class="item-nav">
    <button class="btn btn-default" data-toggle="menu_basic_1">
      Open Menu <i class="icon-dropdown"></i>
    </button>
    <ul class="dropdown" id="menu_basic_1" style="display: none;">
      <li><a class="dropdown-item" href="#">Action</a></li>
      <li><a class="dropdown-item" href="#">Another action</a></li>
      <li><a class="dropdown-item" href="#">Something else</a></li>
    </ul>
  </div>
```

---

## Profile dropdown with avatar

          A
          Profile

- [Profile](#)

- [Account Settings](#)

- [Newsletter](#)

-

- [Sign Out](#)

```html
<div class="item-nav">
    <a class="nav-link pl-2 pr-2 p-1" href="#" data-toggle="menu_profile_1">
      <span class="avatar avatar-sm">A</span>
      <span>Profile</span>
      <i class="icon-dropdown"></i>
    </a>
    <ul class="dropdown right-0" id="menu_profile_1" style="display: none;">
      <li><a class="dropdown-item" href="#">Profile</a></li>
      <li><a class="dropdown-item" href="#">Account Settings</a></li>
      <li><a class="dropdown-item" href="#">Newsletter</a></li>
      <li><hr></li>
      <li><a class="dropdown-item" href="#">Sign Out</a></li>
    </ul>
  </div>
```

---

## Dropdown on hover (no JavaScript required)

        More options

          Great courses
          Documentation
          Newsletter

---

          Example link
          Great sample

```html
<div class="item-nav group">
    <a class="nav-link" href="#">More options <i class="icon-dropdown"></i></a>
    <nav class="dropdown lg:min-w-60 group-hover:d-block d-none">
      <a class="dropdown-item" href="#">Great courses</a>
      <a class="dropdown-item" href="#">Documentation</a>
      <a class="dropdown-item" href="#">Newsletter</a>
      <hr>
      <a class="dropdown-item" href="#">Example link</a>
      <a class="dropdown-item" href="#">Great sample</a>
    </nav>
  </div>
```

---

## Dropdown with dividers and disabled items

          Actions

- [Edit](#)

- [Duplicate](#)

-

- [Active item](#)

- [Disabled item](#)

-

- [Delete](#)

```html
<div class="item-nav">
    <button class="btn btn-primary" data-toggle="menu_complex_1">
      Actions <i class="icon-dropdown"></i>
    </button>
    <ul class="dropdown" id="menu_complex_1" style="display: none;">
      <li><a class="dropdown-item" href="#">Edit</a></li>
      <li><a class="dropdown-item" href="#">Duplicate</a></li>
      <li><div class="divider"></div></li>
      <li><a class="dropdown-item active" href="#">Active item</a></li>
      <li><a class="dropdown-item disabled" href="#">Disabled item</a></li>
      <li><div class="divider"></div></li>
      <li><a class="dropdown-item" href="#">Delete</a></li>
    </ul>
  </div>
```

---

## Dropup variant

          Dropup

- [Action](#)

- [Another action](#)

- [Something else](#)

```html
<div class="item-nav">
    <button class="btn btn-default" data-toggle="menu_dropup_1">
      Dropup <i class="icon-dropup"></i>
    </button>
    <ul class="dropdown open-up" id="menu_dropup_1" style="display: none;">
      <li><a class="dropdown-item" href="#">Action</a></li>
      <li><a class="dropdown-item" href="#">Another action</a></li>
      <li><a class="dropdown-item" href="#">Something else</a></li>
    </ul>
  </div>
```

---


## JavaScript functionality

To enable click-to-toggle behavior for dropdowns, include the following JavaScript. This script listens for clicks on elements with a `data-toggle` attribute and toggles the corresponding dropdown visibility. It also automatically closes dropdowns when clicking outside.

```javascript
document.addEventListener("click", function (event) {
    // Find the closest ancestor with a data-toggle attribute
    const triggerElement = event.target.closest("[data-toggle]");

    if (triggerElement) {
      // Get the target ID from the data-toggle attribute
      const targetId = triggerElement.getAttribute("data-toggle");
      const targetElement = document.getElementById(targetId);

      if (targetElement) {
        // Toggle element visibility
        if (targetElement.style.display === "none" || !targetElement.style.display || targetElement.hasAttribute('hidden')) {
          targetElement.style.display = "block";
          targetElement.removeAttribute('hidden');
        } else {
          targetElement.style.display = "none";
          targetElement.setAttribute('hidden', '');
        }
      }
      event.preventDefault();
      return;
    }

    // Close dropdowns if clicked outside
    const openedDropdowns = document.querySelectorAll('.dropdown[style*="display: block"]');
    openedDropdowns.forEach(dropdown => {
      if (!dropdown.contains(event.target)) {
        dropdown.style.display = "none";
      }
    });
  });
```

		// ***********************
		// Show/hide dropdown
		document.addEventListener("click", function (event) {
				// Find the closest ancestor with a `data-trigger` attribute (if any)
				const triggerElement = event.target.closest("[data-toggle]");

				if (triggerElement) {
						// Get the target ID from the `data-trigger` attribute
						const targetId = triggerElement.getAttribute("data-toggle");
						const targetElement = document.getElementById(targetId);

						if (targetElement) {
							console.log(targetElement.style.display);
								// Toggle element
								if (targetElement.style.display === "none" || !targetElement.style.display || targetElement.hasAttribute('hidden')) {
										targetElement.style.display = "block"; // Show the dropdown
										targetElement.removeAttribute('hidden');
								} else {
										targetElement.style.display = "none"; // Hide the dropdown
										targetElement.setAttribute('hidden', '');
								}
						}
						// Prevent default action for links (optional)
						event.preventDefault();
						return; // Exit, since we handled the trigger click
				}
				// Close dropdowns if clicked outside
				const openedDropdowns = document.querySelectorAll('.dropdown[style*="display: block"]');
				openedDropdowns.forEach(dropdown => {
						// Check if the click is inside the dropdown
						if (!dropdown.contains(event.target)) {
								dropdown.style.display = "none"; // Close the dropdown
						}
				});
		});

Add `has-icon-dropdown` or `has-icon-dropup` to the trigger to draw the direction indicator. Opening and closing the menu requires interaction logic.

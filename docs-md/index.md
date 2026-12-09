<!-- Generated from docs/index.html. Keep this file in sync with the HTML documentation. -->

# Getting started

---

Finalcss is a powerful and simple frontend toolkit. Build anything—from prototype to production—in minutes.

- Carefully curated UI design - colors and typography

- Light / Dark mode, without writing extra code

- Tailwind like utility classes, Bootstrap like components

- You're NOT locked into framework

- No JS, No complex setup

- Extend by adding your utility classes and components

---

### Using via CDN

	 https://cdn.jsdelivr.net/gh/getfinalui/finalcss@main/css/final.min.css

Create a new index.html file in your project root. To include final.css, place the `<link>` tag in the `<head>` for our CSS.

```html
<!doctype html>
<html lang="en">
	<head>
		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<title>Final CSS demo</title>
		<link href="https://cdn.jsdelivr.net/gh/getfinalui/finalcss@main/css/final.min.css" rel="stylesheet" async='true' crossorigin='anonymous'>
	</head>
	<body>
		<h1>Hello, world!</h1>
		<p>This is my project content</p>
	</body>
</html>
```

---


### Download locally

You can [Download](https://github.com/getfinalui/finalcss) from Github or click "Download" button at the top-right of this page. If you have downloaded finalcss, then here is overview. We also included many example html templates built with Finalcss library.

```text
finalcss/
|-- css/
|   |-- final.css
|   `-- final.min.css
|-- scss/
|   |-- components/
|   |-- layout/
|   |-- utilities/
|   |-- _breakpoint-config.scss
|   |-- _grid-system.scss
|   |-- _reset.scss
|   |-- _theme.scss
|   |-- _variables-root.scss
|   `-- final.scss
|-- docs/
|-- docs-md/
|-- html-templates/
|-- site/
|-- starter-admin.html
|-- starter-blog.html
|-- starter-dialog.html
|-- starter-landing.html
|-- starter-login.html
`-- starter-table.html
```

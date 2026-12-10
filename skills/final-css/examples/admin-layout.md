# Admin layouts from the app-shell templates

Use these excerpts to reproduce the template structure. Each keeps the source layout classes, wrappers, and dashboard content blocks. Menu lists are shortened, and inline SVGs are represented by small placeholders. The stylesheet and logo paths assume the same directory as the source templates.

The templates hide the desktop sidebar below `lg:` (1201px) and show a menu button. Wire that button to mobile navigation when adapting the example. Use the source template’s scripts or your own handlers for dropdowns and theme controls. Replace placeholder links with real routes.

The source uses `min-h-200` in the bottom content card. The class is preserved here for parity, though the current stylesheet has no selector for it. Set a minimum height in project CSS if the card needs one.

## Full-height fixed sidebar · App shell 1

The sidebar is fixed from `top-0` to `bottom-0` and uses `lg:w-60` at desktop widths. Keep `lg:pl-60` on `main` to reserve the same width. The header sits inside `main`. The `mt-auto` wrapper puts the account control at the bottom of the sidebar.

Source template: `html-templates/app-shell-1.html`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
  <title>Admin dashboard</title>
  <link href="../css/final.css" rel="stylesheet" type="text/css" />
</head>
<body>

  <aside class="d-none lg:d-flex z-100 flex-col bg-neutral-100 border-right fixed top-0 bottom-0 left-0 lg:w-60 w-50">

    <header class="d-flex pl-3 pr-3 align-items-center h-14 flex-shrink-0">
      <a href="https://finalcss.com" class="hover:opacity-80 d-flex text-decoration-none align-items-center m-0">
        <img src="logo.svg" alt="" height="40">
        <div style="font-size:24px;" class="text-neutral-1000 font-medium ml-1">final<span class="text-secondary">css</span> </div>
      </a>
    </header>

    <!-- aside main part -->
    <div class="pl-3 pr-3 pt-1 pb-1 overflow-x-auto">
      <form action="">
        <input type="search" placeholder="Search" class="form-control bg-neutral-200">
      </form>
      <nav class="mt-3">
          <ul class="nav nav-col">
            <li>
              <a class="nav-link h-10 p-1 active" href="#">
                <span class="bg-neutral-0 w-8 h-8 d-flex border text-primary flex-center rounded">
                  <span aria-hidden="true">·</span>
                </span>
                <span>Dashboard</span>
              </a>
            </li>
            <li>
              <a class="nav-link h-10 p-1" href="#">
                <span class="bg-neutral-0 w-8 h-8 d-flex border text-primary flex-center rounded">
                  <span aria-hidden="true">·</span>
                </span>
                <span>Products</span>
              </a>
            </li>
          </ul>
      </nav>
    </div>
    <!-- aside main part .//end-->

    <!-- aside bottom elements -->
    <div class="p-3 mt-auto">

      <nav class="relative">
        <ul id="menu_more_1" class="dropdown open-up lg:w-full" hidden style="transform: translateY(-48px);">
          <li>
            <a class="dropdown-item" href="">
              <div class="lh-sm pt-1 pb-1">
                <b>My profile</b> <br> <small class="text-secondary">myname@example.com</small>
              </div>
            </a></li>
          <li><a class="dropdown-item" href="">Upgrade to pro</a></li>
        </ul>
        <a href="#" data-toggle="menu_more_1" class="btn btn-default w-full h-auto p-1 text-left">
            <span class="w-8 h-8 d-flex flex-center overflow-hidden flex-shrink-0 flex-grow-0 bg-neutral-300 rounded">
              <span aria-hidden="true">·</span>
            </span>
            <span class="ml-2 lh-sm text-base w-100%">
              <p>Diana Mary</p>
              <small class="text-secondary">Settings</small>
            </span>
            <span class="d-flex text-secondary pr-2">
              <span aria-hidden="true">·</span>
            </span>
        </a>
      </nav>
    </div>
    <!-- aside bottom elements .//end -->

  </aside>

  <main class="lg:pl-60">

    <header class="d-flex p-3 lg:pl-5 lg:pr-5 align-items-center border-bottom h-14">
      <button class="btn btn-default btn-icon mr-3 lg:d-none">Menu
      </button>
      <h5 class="m-0 text-xl">Blank page </h5>
      <div class="d-flex align-items-center gap-2 ml-auto">

        <a class="btn btn-default" href="#">Button</a>

        <a class="btn btn-primary" href="#">
          <span aria-hidden="true">·</span>
          Button
        </a>

        <button class="btn btn-icon btn-default">More
        </button>

      </div>
    </header>

    <section class="p-3 lg:p-5">

      <div class="d-grid grid-cols-1 grid-cols-2 lg:grid-cols-4 gap-5 w-100%">

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

      </div>  <!-- grid.// -->

      <header class="mt-6 mb-4">
        <h5 class="mb-4 text-xl">Another content</h5>
      </header>

      <article class="card shadow-sm border">
          <div class="card-body min-h-200">

            <br><br><br>
            <p class="text-secondary text-center">Your content goes here</p>
            <br><br><br>

          </div>
      </article>

    </section>
  </main>

<!-- icons -->
</body>
</html>
```

## Compact fixed sidebar · App shell 2

The fixed `w-25` sidebar is paired with `lg:ml-25` on `main`. Keep the scrollable `nav` as the sidebar’s flex child and the footer link inside it. Each navigation link stacks its icon and label. The header fills the content column.

Source template: `html-templates/app-shell-2.html`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
  <title>Admin dashboard</title>
  <link href="../css/final.css" rel="stylesheet" type="text/css" />
</head>
<body>

<div>
  <aside class="d-none lg:d-flex flex-col fixed left-0 top-0 bottom-0 bg-neutral-100  border-right w-25">
    <header class="p-2 text-center border-bottom h-14">
      <a href="https://finalcss.com" class="hover:opacity-80 d-block w-full text-center">
        <img src="logo.svg" alt="" height="40">
      </a>
    </header>
    <nav class="d-flex flex-grow flex-col overflow-auto">
      <ul class="p-1">
        <li>
          <a href="#" class="nav-link pt-3 pb-3 pl-1 pr-1 d-flex flex-col text-center">
            <span>
              <span aria-hidden="true">·</span>
            </span>
            <span class="lh-sm text-xs text-truncate w-100%">Dashboard</span>
          </a>
        </li>
        <li>
          <a href="#" class="nav-link pt-3 pb-3 pl-1 pr-1 d-flex flex-col text-center">
            <span>
              <span aria-hidden="true">·</span>
            </span>
            <span class="lh-sm text-xs text-truncate w-100%">Products</span>
          </a>
        </li>
      </ul>

      <div class="border-top mt-auto p-1">
        <a href="#" class="d-flex pt-4 pb-4 pl-1 pr-1 nav-link text-decoration-none flex-col text-center align-items-center">
          <span>Account</span>
          <span>
            <span aria-hidden="true">·</span>
          </span>
        </a>
      </div>
    </nav>
  </aside>

  <main class="flex-grow lg:ml-25">
    <header class="d-flex p-3 lg:pl-5 lg:pr-5 align-items-center border-bottom h-14">
      <button class="btn btn-default btn-icon mr-3 lg:d-none">Menu
      </button>
      <h5 class="m-0 text-xl">Dashboard </h5>
      <div class="d-flex align-items-center gap-2 ml-auto">

        <a class="btn btn-default" href="#">Button</a>

        <a class="btn btn-primary" href="#">
          <span aria-hidden="true">·</span>
          Button
        </a>

      </div>
    </header>

    <section class="p-3 lg:p-5">

      <div class="d-grid grid-cols-1 grid-cols-2 lg:grid-cols-4 gap-5 w-100%">

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card bg-secondary border">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

      </div>  <!-- grid.// -->

      <header class="mt-6 mb-4">
        <h5 class="mb-4 text-lg text-secondary">Another content</h5>
      </header>

      <article class="card shadow-sm border">
          <div class="card-body min-h-200">

            <br><br><br>
            <p class="text-secondary text-center">Your content goes here</p>
            <br><br><br>

          </div>
      </article>

    </section>

  </main>
</div>
</body>
</html>
```

## Full-width fixed header · App shell 4

The fixed header sits above the flex row that contains the sidebar and main content. Keep `h-100%` on `html`, `h-100vh` on `body`, and the height classes on the wrappers. The row’s top padding and the header height share `--top-header-height`. The sidebar’s inner column uses `--sidebar-width`, and the content section owns vertical scrolling.

Source template: `html-templates/app-shell-4.html`.

```html
<!doctype html>
<html lang="en" class="h-100%">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
  <title>Admin dashboard</title>
  <link href="../css/final.css" rel="stylesheet" type="text/css" />
</head>
<body class="h-100vh" style="--top-header-height:56px; --sidebar-width:240px;">

<!-- main-container -->
<div class="h-100% w-100% d-flex flex-col">

<header style="height: var(--top-header-height)" class="d-flex p-3 lg:pl-5 lg:pr-5 align-items-center border-bottom h-14 bg-base z-100 fixed w-100% left-0 right-0 top-0">

    <!-- header-left  -->
    <div class="d-flex flex-grow">
      <button class="btn btn-default btn-icon mr-3 lg:d-none">Menu
      </button>

      <a href="https://finalcss.com" class="max-sm:hidden hover:opacity-80 d-flex text-decoration-none align-items-center m-0">
        <img src="logo.svg" alt="" height="40">
        <div style="font-size:24px;" class="text-neutral-1000 font-medium ml-1">final<span class="text-secondary">css</span> </div>
      </a>
    </div>
    <!-- header-left  .//end -->

    <!-- header-right -->
    <div class="d-flex align-items-center justify-content-end gap-1">

      <form class="ml-2 mr-2">
        <input  type="search" class="form-control" list="search_suggest" placeholder="Search">
      </form>

      <button class="btn btn-icon btn-default" aria-label="Notifications">·
      </button>

      <button class="btn btn-icon btn-default" aria-label="Settings">·
      </button>

      <button id="themeSwitcher" class="btn btn-icon btn-default" aria-label="Toggle theme">
        <span class="d-none dark:d-block" aria-hidden="true">·</span>
        <span class="dark:d-none" aria-hidden="true">·</span>
      </button>

      <a class="btn btn-primary max-sm:hidden" href="#">Create</a>

      <a href="#" class="btn btn-primary-subtle rounded-circle btn-icon">
          <span>Account</span>
        <span aria-hidden="true">·</span>
      </a>

    </div>
    <!-- header-right .//end -->

</header>

<div class="d-flex h-100% relative flex-row flex-grow" style="padding-top:var(--top-header-height)">

  <aside class="d-none lg:d-flex flex-shrink-0 flex-grow-0  overflow-hidden relative bg-base border-right">
    <div style="width: var(--sidebar-width)" class="d-flex flex-col">

      <!-- aside top part -->
      <div class="p-4 border-bottom">
        <select name="" class="form-select">
          <option value="">Main workspace</option>
          <option value="">Second team</option>
          <option value="">Other branch</option>
        </select>
      </div>
      <!-- aside top part .//end -->

      <!-- aside main part -->
      <div class="pl-3 pr-3 pt-3 pb-3 h-100% overflow-y-auto">
        <nav>
            <ul class="nav nav-col">
              <li>
                <a class="nav-link pl-2 pr-2 active border border-color-primary" href="#">
                  <span class="mr-2">
                    <span aria-hidden="true">·</span>
                  </span>
                  <span>Dashboard</span>
                </a>
              </li>
              <li>
                <a class="nav-link pl-2 pr-2" href="#">
                  <span class="mr-2">
                    <span aria-hidden="true">·</span>
                  </span>
                  <span>Products</span>
                </a>
              </li>
            </ul>
        </nav>
      </div>
      <!-- aside main part .//end-->

      <!-- aside bottom part -->
      <div class="p-3 border-top">

        <a class="nav-link w-full justify-content-start pl-2 pr-2" href="#">
          <span class="mr-2">
            <span aria-hidden="true">·</span>
          </span>
          <span>Settings</span>
        </a>

      </div>
      <!-- aside bottom part .//end -->

    </div>
  </aside>

  <main class="d-flex flex-grow flex-col w-100% bg-lower">

    <section class="d-block w-100% h-100% relative p-3 lg:p-5 overflow-y-auto overflow-x-hidden">

      <div class="d-grid grid-cols-1 grid-cols-2 lg:grid-cols-4 gap-5 w-100%">

        <article class="card">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

        <article class="card">
          <div class="card-body lg:h-20">
            <p class="text-muted">Place any widget</p>
          </div>
        </article>

      </div>  <!-- grid.// -->

      <header class="mt-6 mb-4">
        <h5 class="mb-4 text-xl">Another content</h5>
      </header>

      <article class="card shadow-sm border">
        <div class="card-body min-h-200">

          <br><br><br>
          <p class="text-secondary text-center">Your content goes here</p>
          <br><br><br>

        </div>
    </article>

    </section>
  </main>

</div>

</div>
<!-- main-container -->
</body>
</html>
```

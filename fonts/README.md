# Self-hosted fonts

Open a specimen to compare headings, body text, and upright and italic weights. Each kit includes its source license.

| Family | Local specimen | Upstream build | Russian specimen |
| --- | --- | --- | --- |
| Mona Sans | [Open specimen](mona-sans/index.html) | [GitHub v2.0.27](https://github.com/github/mona-sans/releases/tag/v2.0.27) | Unavailable in these files |
| Poppins | [Open specimen](poppins/index.html) | [Google Fonts webfont v24](https://fonts.google.com/specimen/Poppins) | Unavailable in these files |
| Montserrat | [Open specimen](montserrat/index.html) | [cc8daf2e7085006b9c112542fc82b58afc13521d](https://github.com/JulietaUla/Montserrat/tree/cc8daf2e7085006b9c112542fc82b58afc13521d/fonts/webfonts) | Included |
| Inter | [Open specimen](inter/index.html) | [v4.1](https://github.com/rsms/inter/releases/tag/v4.1) | Included |
| Geist | [Open specimen](geist/index.html) | [v1.9.2](https://github.com/vercel/geist-font/releases/tag/v1.9.2) | Included |
| Google Sans | [Open specimen](google-sans/index.html) | [v14.000](https://github.com/googlefonts/googlesans/releases/tag/v14.000) | Included |
| Oswald | [Open specimen](oswald/index.html) | [v4.523](https://github.com/alexeiva/OswaldFont/releases/tag/4.523) | Included |

The Poppins kit uses the official Latin WOFF2 files. Its license is pinned to the [Google Fonts revision](https://github.com/google/fonts/tree/fed5da597e27464f90d03bc888ebfd428998aa36/ofl/poppins).

Google Sans v14.000 ships static regular, medium, and bold, so the kit uses the official Google Fonts variable WOFF2 builds (webfont v77) to cover all four weights, including semibold. For an English-only heading, copy the normal Latin block and its file. Add the normal Cyrillic block and file for Russian text. Both italic blocks are optional. The font license comes from the [pinned Google Fonts distribution](https://github.com/google/fonts/tree/d4eb04601981780781306966afb88e876652bab4/ofl/googlesans).

## Use a font in your project

Copy the selected kit’s `font.css`, the files it references in `fonts/`, and its `OFL.txt`. To use only an upright bold heading, keep the block labeled **Bold 700, normal** and its file. To use all upright weights, retain the normal blocks and their files. The Google Sans recipe above shows which variable files to copy.

Link the chosen stylesheet in the document head. If you compile SCSS, you can paste the selected declarations into your own SCSS entry point. You can also paste them into an HTML `<style>` block. Adjust each `url()` to be relative to the stylesheet delivered to the browser, or to the HTML document for a `<style>` block.

```html
<link rel="stylesheet" href="./fonts/inter/font.css">
```

### Apply one font to a heading

After loading the face declaration, set the family and weight on the heading. The inline style here can also go in a CSS class.

```html
<h1 style="font-family: 'Inter', Arial, sans-serif; font-weight: 700;">Typography for the web</h1>
```

### Set the project’s Final CSS default

Load the font declarations, then set the token in a project stylesheet that loads after the library. For body text at weight 400, include the regular face as well as any heading weights you use.

```css
:root {
  --font-family-base: "Inter", Arial, sans-serif;
}
```

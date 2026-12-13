# Architecture

Showaru is a single-page static site built by Jekyll. There is no JavaScript, no database and no runtime server: `bundle exec jekyll build` turns `_config.yml` plus a handful of templates into one `index.html` with plain CSS and SVG icons.

## Components

| Piece | Path | Role |
|---|---|---|
| Site config | `_config.yml` | Title, description, avatar, theme mode and the list of `links`. This is the only file most users edit. |
| Layout | `_layouts/default.html` | HTML shell: `<head>` meta tags, stylesheets, Google Fonts (Outfit) and the `<body>` that wraps page content. |
| Page | `index.html` | The link hub itself: avatar, title, description, one button per entry in `site.links`, footer. |
| Reset CSS | `assets/css/reset.css` | Normalizes browser defaults. |
| Core CSS | `assets/css/style.css` | Design tokens (`--scale-*`, `--spacing-*`), layout, avatar variants, light/dark/auto theme rules, self-hosted Open Sans `@font-face`. |
| Brand CSS | `assets/css/brands.css`, `assets/css/brands-extended.css` | Base `.button` styles plus one `.button-<brand>` class per platform (150 brand classes in total). |
| Icons | `assets/images/icons/`, `assets/images/icons-extended/` | Brand SVGs. `index.html` loads icons from `icons/`. |
| Avatar | `assets/images/avatar.png`, `avatar@2x.png` | Profile image at 1x and 2x for retina screens. |

## Build flow

```mermaid
flowchart LR
    config["_config.yml<br/>title, avatar, links[]"] --> jekyll(("Jekyll 4.4<br/>build"))
    layout["_layouts/default.html"] --> jekyll
    page["index.html<br/>(Liquid loop over site.links)"] --> jekyll
    assets["assets/<br/>css · fonts · images"] --> jekyll
    jekyll --> site["_site/<br/>static HTML + assets"]
    site --> host["Static host<br/>(e.g. Cloudflare Pages)"]
```

## How a page renders

```mermaid
flowchart TD
    A["index.html (layout: default)"] --> B["default.html &lt;head&gt;<br/>title, favicon, meta, CSS, fonts"]
    A --> C["Avatar img<br/>site.avatar / site.avatar_2x"]
    A --> D["h1 site.title + p site.description"]
    A --> E{"for link in site.links"}
    E --> F["a.button.{button_class}<br/>href = url, icon = icons/{icon}"]
    A --> G["Footer: year from site.time + site.title"]
```

Each entry in `links` becomes an `<a class="button {{ button_class }}">`. The `button_class` must match a `.button-<brand>` rule in `brands.css` or `brands-extended.css`; that rule sets `--button-text`, `--button-background` and (optionally) `--button-border`, which the shared `.button` style consumes.

## Theming

`style.css` defines light styles by default, plus overrides scoped to `:root.theme-dark` and `:root.theme-auto` (the latter wrapped in `@media (prefers-color-scheme: dark)`). The layout sets the class on `<html>` from config. See [CONFIGURATION.md](CONFIGURATION.md#theme-mode) for the current behaviour of that setting.

## Dependencies

Runtime dependencies are Ruby gems only (see `Gemfile.lock`): `jekyll` 4.4.1, `jekyll-sass-converter` 3.0.0 (with `sass-embedded`), `jekyll-seo-tag` 2.8.0 and `webrick` for `jekyll serve`. `csv`, `base64` and `bigdecimal` are listed explicitly because newer Ruby versions no longer ship them as default gems.

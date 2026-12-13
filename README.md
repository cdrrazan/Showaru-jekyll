# Showaru: a fast, minimal link hub theme for Jekyll

<a href="https://jekyll-themes.com/cdrrazan/Showaru-jekyll">
  <img src="https://img.shields.io/badge/featured%20on-JT-red.svg" height="20" alt="Jekyll Themes Shield" />
</a>
[![CI](https://github.com/cdrrazan/Showaru-jekyll/actions/workflows/ci.yml/badge.svg)](https://github.com/cdrrazan/Showaru-jekyll/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)
[![Jekyll](https://img.shields.io/badge/jekyll-4.4-CC0000.svg?logo=jekyll)](https://jekyllrb.com)
[![Ruby](https://img.shields.io/badge/ruby-3.2-CC342D.svg?logo=ruby)](.ruby-version)
[![Ko-fi](https://img.shields.io/badge/support-Ko--fi-FF5E5B.svg?logo=ko-fi&logoColor=white)](https://ko-fi.com/digitonX)

**Showaru** is a self-hosted, DIY Linktree alternative built with Jekyll. Put all your links on one fast, static page, pick from about 150 branded button styles, and host it anywhere for free.

_Showaru is the Jekyll implementation of Seth Cottle's [LittleLink](https://github.com/sethcottle/littlelink)._

**Live demo:** [showaru.theme.rsynk.com](https://showaru.theme.rsynk.com)

![Showaru preview](https://github.com/user-attachments/assets/4d8483ea-5b60-4738-8675-3a9d9e6544d7)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Customization](#customization)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Support this project](#support-this-project)
- [License](#license)

## Features

- 🔗 **One config file:** title, avatar, description and every link live in `_config.yml`.
- 🎨 **About 150 brand buttons:** ready-made `.button-<brand>` styles with matching SVG icons (GitHub, X, Instagram, YouTube, Ko-fi, Spotify and many more).
- 🌗 **Light, dark and auto themes** in plain CSS.
- 📱 **Responsive** on phones, tablets and desktops.
- ⚡ **Static and fast:** no JavaScript, no database; just HTML, CSS and SVG.
- 🖼️ **Avatar shapes:** round, soft corners or square, with a 2x image for retina screens.
- ♿ **Accessible defaults:** visible focus outlines and alt text for every icon.

## Tech stack

| Layer | Tool | Version |
|---|---|---|
| Language | Ruby | 3.2.11 (`.ruby-version`) |
| Site generator | Jekyll | 4.4.1 |
| Sass | jekyll-sass-converter / sass-embedded | 3.0.0 / 1.86.0 |
| Dev server | WEBrick | 1.9.1 |
| Templates | Liquid + HTML | — |
| Styles | Plain CSS + Google Fonts (Outfit) | — |

## Getting started

### Prerequisites

- Ruby 3.2+ (the repo pins 3.2.11 in `.ruby-version`)
- Bundler (`gem install bundler`)

### Install and run

```bash
# 1. Fork the repo on GitHub, then clone your fork (or clone this one directly)
git clone https://github.com/cdrrazan/Showaru-jekyll.git
cd Showaru-jekyll

# 2. Install gems
bundle install

# 3. Run the dev server
bundle exec jekyll serve
```

Open <http://localhost:4000>.

### Build for production

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

The site is written to `_site/`. This is the same build CI runs on every push and pull request.

## Configuration

Edit `_config.yml`, then restart `jekyll serve`.

```yaml
title: Your Name
description: Developer, writer, coffee drinker
url: https://links.example.com
avatar: /assets/images/avatar.png
avatar_2x: /assets/images/avatar@2x.png

links:
  - { name: "GitHub", url: "https://github.com/you", icon: "github.svg", alt: "GitHub Logo", button_text: "GitHub", button_class: "button-github" }
  - { name: "X", url: "https://x.com/you", icon: "x.svg", alt: "X Logo", button_text: "Follow on X", button_class: "button-x" }
```

<details>
<summary><strong>All config keys</strong></summary>

| Key | What it does |
|---|---|
| `title` | Name shown as the heading, in the tab title and footer |
| `description` | Tagline under the heading |
| `url` / `baseurl` | Site domain and optional subpath |
| `favicon` | Tab icon path |
| `avatar` / `avatar_2x` | Profile image at 1x and 2x |
| `meta.description` / `meta.keywords` | SEO meta tags |
| `author` | Site author |
| `site.theme` | `theme-auto`, `theme-light` or `theme-dark` |
| `links[]` | One button per entry: `name`, `url`, `icon`, `alt`, `button_text`, `button_class` |

Full reference, with defaults and known issues: [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

</details>

## Customization

- **Buttons:** set `button_class` to any `.button-<brand>` class in `assets/css/brands.css` or `assets/css/brands-extended.css`. List them all with:
  ```bash
  grep -ho '^\.button-[a-z0-9-]*' assets/css/brands*.css | sort -u
  ```
- **Icons:** drop an SVG into `assets/images/icons/` and reference its file name in `icon`.
- **Your own button style:** add a rule that sets the three button variables:
  ```css
  .button-mybrand {
    --button-text: #ffffff;
    --button-background: #6c5ce7;
    --button-border: 1px solid #ffffff;
  }
  ```
- **Avatar shape:** change `avatar--rounded` in `index.html` to `avatar--soft` or `avatar--none`.
- **Typography and spacing:** adjust the `--scale-*` and `--spacing-*` custom properties at the top of `assets/css/style.css`.
- **Colours for dark mode:** edit the `:root.theme-dark` and `:root.theme-auto` blocks in `assets/css/style.css`.
- **Layout and meta tags:** `_layouts/default.html`.

How the pieces fit together: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Project structure

```text
.
├── _config.yml            # all site settings and links
├── _layouts/
│   └── default.html       # HTML shell: head, meta tags, stylesheets, fonts
├── index.html             # the link hub page
├── assets/
│   ├── css/
│   │   ├── reset.css            # browser normalization
│   │   ├── style.css            # tokens, layout, avatar, themes
│   │   ├── brands.css           # base button + common brands
│   │   └── brands-extended.css  # extra brands
│   ├── fonts/             # self-hosted Open Sans
│   └── images/
│       ├── avatar.png, avatar@2x.png
│       ├── icons/              # brand SVGs used by buttons
│       └── icons-extended/     # extra brand SVGs
├── docs/                  # architecture and configuration references
└── .github/               # CI, Dependabot, issue/PR templates, funding
```

## Deployment

Showaru builds to plain static files, so any static host works. Point the host at this repo and use:

| Setting | Value |
|---|---|
| Build command | `bundle exec jekyll build` |
| Output directory | `_site` |
| Environment variable | `JEKYLL_ENV=production` |

The live demo is hosted on Cloudflare Pages.

## Contributing

Contributions are welcome: new brand buttons, fixes and docs. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Security issues go through [SECURITY.md](SECURITY.md), not public issues.

## Support this project

If Showaru saves you time, you can support its development:

[![Support me on Ko-fi](https://img.shields.io/badge/Ko--fi-digitonX-FF5E5B.svg?logo=ko-fi&logoColor=white)](https://ko-fi.com/digitonX)

## License

[MIT](LICENSE.md). Based on LittleLink © Seth Cottle; Showaru © Rajan Bhattarai.

## Author

**Rajan Bhattarai** ([@cdrrazan](https://github.com/cdrrazan)) · [cdrrazan.com](https://cdrrazan.com)

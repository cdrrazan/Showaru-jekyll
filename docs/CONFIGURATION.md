# Configuration

Everything is configured in [`_config.yml`](../_config.yml). Restart `bundle exec jekyll serve` after editing it: Jekyll doesn't reload `_config.yml` on the fly.

## Site settings

| Key | Required | Default in repo | Used in | What it does |
|---|---|---|---|---|
| `title` | yes | `Showaru` | layout `<title>`, `index.html` heading, avatar `alt`, footer | Your name or brand. |
| `description` | yes | `A Fast & Minimal Link Hub Built with Jekyll` | `index.html` | Tagline shown under the title. |
| `url` | for production | `https://example.com` | Jekyll | Your site's domain. Set it to your real domain. |
| `baseurl` | no | `""` | layout canonical tag | Subpath if the site isn't served from the domain root. See the note below. |
| `favicon` | no | `/assets/images/avatar.png` | layout `<link rel="icon">` | Path to the tab icon. |
| `avatar` | yes | `/assets/images/avatar.png` | `index.html` | Profile image at 1x. |
| `avatar_2x` | no | `/assets/images/avatar@2x.png` | `index.html` `srcset` | Profile image at 2x for retina screens. |
| `meta.description` | no | `An open source DIY Linktree alternative.` | layout `<meta name="description">` | Search engine and social preview description. |
| `meta.keywords` | no | `Jekyll, DIY, Open Source Littlelink` | layout `<meta name="keywords">` | Comma-separated keywords. |
| `author` | no | `John Doe` | — | Site author. See the note below. |
| `site.theme` | no | `theme-auto` | — | Colour scheme. See [Theme mode](#theme-mode). |

## Links

`links` is a list; each entry renders one button, in order.

| Field | Required | Example | What it does |
|---|---|---|---|
| `name` | yes | `GitHub` | Internal label for the entry (not rendered). |
| `url` | yes | `https://github.com/you` | Where the button goes. Opens in a new tab with `rel="noopener"`. |
| `icon` | yes | `github.svg` | File name inside `assets/images/icons/`. |
| `alt` | yes | `GitHub Logo` | Alt text for the icon. |
| `button_text` | yes | `GitHub` | Text on the button. |
| `button_class` | yes | `button-github` | Brand style. Any `.button-<brand>` class from `assets/css/brands.css` or `brands-extended.css`, or `button-default` for a neutral button. |

```yaml
links:
  - { name: "GitHub", url: "https://github.com/you", icon: "github.svg", alt: "GitHub Logo", button_text: "GitHub", button_class: "button-github" }
  - name: "Newsletter"
    url: "https://example.com/newsletter"
    icon: "mailchimp.svg"
    alt: "Mailchimp Logo"
    button_text: "Join the newsletter"
    button_class: "button-mailchimp"
```

To list every available button class:

```bash
grep -ho '^\.button-[a-z0-9-]*' assets/css/brands*.css | sort -u
```

## Theme mode

`style.css` supports three modes through a class on `<html>`:

| Class | Behaviour |
|---|---|
| `theme-light` (or no class) | Always light. |
| `theme-dark` | Always dark. |
| `theme-auto` | Follows the visitor's OS setting (`prefers-color-scheme`). |

> **Known issue:** `_config.yml` stores the mode as `site: { theme: theme-auto }`, but `_layouts/default.html` reads `site.theme.type`. These don't match, so no class is set today and the page always renders light. Until that's fixed, set the class directly on the `<html>` tag in `_layouts/default.html` (for example `<html class="theme-auto" lang="en">`).

## Avatar shape

Change the class on the avatar `<img>` in `index.html`:

| Class | Shape |
|---|---|
| `avatar--rounded` | Circle (default) |
| `avatar--soft` | Slightly rounded corners |
| `avatar--none` | Square |

## Notes on other keys

- **`author`:** the layout reads `site.author.name`, so a plain string such as `author: John Doe` doesn't reach the `<meta name="author">` tag. Use `author: { name: "John Doe" }` if you want it rendered.
- **`baseurl`:** stylesheets and icons are referenced with root-relative paths (`/assets/...`), so serving the site from a subpath (for example GitHub Pages project sites) needs those paths prefixed with `{{ site.baseurl }}`.
- **`jekyll-seo-tag`** is in the `Gemfile` but not enabled under `plugins:` and `{% seo %}` isn't in the layout, so it currently has no effect.
- The `title` in `index.html`'s front matter isn't rendered; the page uses `site.title`.

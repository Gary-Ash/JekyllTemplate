### Jekyll Website Template

A Jekyll site template using the Solarized color theme with light and dark mode support.

## Features

- **Solarized theme** — Light and dark modes that follow the system, with toggle button
- **Blog and product collections** — Separate content sections for blog posts and product pages
- **Pagination** — Paginated blog/product index via `jekyll-paginate-v2`
- **Search** — DuckDuckGo search limited to the `url` domain in `_config.yml`
- **Atom feed** — `feed.xml` lists the newest blog posts and products together
- **Titles and descriptions** — Set per page with `title` and `description`
- **Navigation bar** — Icon-based nav with tooltips (Home, Blog, About, Search, Theme Toggle)
- **Social links** — Mastodon, Bluesky, X/Twitter, GitHub, email, RSS
- **Favicons** — Full set of favicons for all platforms
- **Responsive** — Viewport-aware layout
- **Auto-redirect** — Redirects to About page when no posts exist
- **Framed videos** — Wrap a `<video>` in `<div class="video-frame">` for a phone-style frame

## Screenshots

| Light | Dark |
|-------|------|
| ![](.github/assets/Screenshot.png) | ![](.github/assets/Screenshot%20-Dark.png) |

## Structure

| Path | Description |
|------|-------------|
| `_blog/` | Blog post collection |
| `_products/` | Product page collection |
| `_product_policies/` | Product privacy policies, output at `/privacy/<file name>.html` |
| `_drafts/` | Draft posts |
| `_includes/` | Partials: `common.html`, `header.html`, `footer.html`, `navigationbar.html` |
| `_layouts/` | Layouts: `default.html`, `blog-post.html` |
| `assets/css/` | SCSS styles (`main.scss`) and syntax highlighting (`syntax.css`) |
| `assets/favicons/` | Favicon set for all platforms |
| `assets/images/` | Site images (logo, author photo) |
| `assets/videos/` | Site videos, stored in Git LFS |
| `categories/` | Category index pages (blog, product) |
| `pages/` | About, search, and 404 pages |
| `feed.xml` | Atom feed template |
| `scripts/` | Client-side JavaScript (`mode-switcher.js`) |

## Requirements

- Ruby with Bundler
- Git LFS, for videos in `assets/videos/`
- Jekyll and the `jekyll-paginate-v2` plugin

## Usage

```bash
bundle install
bundle exec jekyll serve
```

## License

Copyright © 2026 Gary Ash. All rights reserved.

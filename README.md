# Ankit's Blog

My personal blog — powered by [Zola](https://www.getzola.org/), hosted on
Netlify at [ankit.today](https://ankit.today).

[![Netlify Status](https://api.netlify.com/api/v1/badges/7b543d14-06d0-4f79-bee6-cb9692860a2a/deploy-status)](https://app.netlify.com/sites/euphonious-cendol-b71f98/deploys)

## Features

- Static site generated with Zola from Markdown content in `content/`
- Tera templates in `templates/`, static assets in `static/`
- Syntax highlighting (`highlight_code` in `config.toml`)
- Deployed on Netlify (`netlify.toml`) and runnable locally via Docker

## Quick start

1. Install Zola — see
   [getzola.org](https://www.getzola.org/documentation/getting-started/installation/)
2. Clone the repository and serve it locally:

   ```bash
   git clone https://github.com/nkitan/ankit-today-blog
   cd ankit-today-blog
   zola serve
   ```

   The site is then available at Zola's default local address
   (`http://127.0.0.1:1111`).

To produce the deployable static site:

```bash
zola build
```

## Deployment

On a server, run the blog using Docker:

```bash
docker run -u "$(id -u):$(id -g)" -v $PWD:/app --workdir /app -p 8080:8080 ghcr.io/getzola/zola:v0.16.0 serve --interface 0.0.0.0 --port 8080 --base-url localhost
```

## Project structure

```
config.toml          # Zola site configuration
netlify.toml         # Netlify deployment settings
content/
├── aboutme.md
└── blog/            # Blog posts (page bundles with images)
templates/           # Tera templates (base, index, blog pages, shortcodes)
static/              # CSS/JS/favicon served as-is (incl. CNAME)
sass/                # Sass sources
```

## Development

```bash
zola serve   # Live-reloading local preview
zola check   # Validate links/content
zola build   # Build the static site into public/
```

## Special Thanks to @Wolfgang

From Wolfgang's channel on [youtube](https://www.youtube.com/c/WolfgangsChannel)
and [github](https://github.com/notthebee)

## License

MIT — see [LICENSE](LICENSE).

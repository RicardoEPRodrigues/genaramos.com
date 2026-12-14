# CLAUDE.md

Website for Gena Ramos, a professional hairdresser (cinema, TV, theatre, private clients and weddings). It replaces the old Google Sites page at genaramos.com. Built with Jekyll and served by GitHub Pages from `main`. Content is edited by the owner through Netlify CMS at `/admin/`. The site is in European Portuguese (pt-PT).

## Commands

- `bundle install`: install gems. Requires Ruby 2.7.6 (see `.ruby-version`, managed with rbenv).
- `bundle exec jekyll serve --livereload`: dev server on http://localhost:4000.
- `bundle exec jekyll build`: build into `_site/`.
- `bundle exec rake`: run html-proofer on `_site/` (build first).

## Constraints

- Built by **GitHub Pages**, so only whitelisted plugins work and Jekyll is pinned to 3.9 by the `github-pages` gem. Don't add plugins or Jekyll 4 features.
- `Gemfile.lock` is committed so Netlify installs the same gems as local builds; `_site/` is gitignored. Keep Ruby at 2.7.6 (`.ruby-version`) and `ffi` below 1.17 (1.17+ needs Ruby 3). `netlify.toml` sets the build command and publish folder.
- `_config.yml` changes need a server restart.
- SEO: `jekyll-seo-tag` and `jekyll-sitemap`. `url` is `https://genaramos.com` without "www" (GitHub Pages redirects www to the bare domain), so canonicals and the sitemap don't point at redirects. Each page has a `description` (CMS field "Descrição (motores de busca)", 100 to 130 characters). `_includes/seo-extra.html` adds `noindex` (front matter `noindex: true`), `og:image:alt` and the JSON-LD (`Person` on the home page, `Service` on Apoio Capilar). Pages without their own photo get `og-image.jpg` through `defaults` in `_config.yml`. `robots.txt` blocks `/admin/` and links the sitemap. Keep the home `<title>` ("Gena Ramos | " + `tagline`) under about 55 characters. The home `h1` is the gold kicker line, "{name} · {kicker}" (keep it under 70 characters); the big headline under it is a styled `<p>`. Service cards link only their title (stretched over the card) to keep anchor text short.
- GitHub Pages compiles Sass with Ruby Sass, so avoid CSS `min()`/`max()`.

## Content

- Netlify CMS (`admin/config.yml`, editorial workflow) opens PRs from `cms/...` branches. Login goes through Netlify's GitHub OAuth, so `site_domain` must be the Netlify site (`genaramos.netlify.app`), not genaramos.com (that DNS points to GitHub Pages), and the GitHub provider must be installed in the Netlify site's OAuth settings. If you rename front-matter fields, data keys or files, update `admin/config.yml` to match. The CMS UI is in Portuguese (`locale: 'pt'`); keep field labels in Portuguese.
- Page copy is front matter: `index.md` (home, layout `home`), `sobre.md` (`about`), `servicos.md` (`services`), `portfolio.md` (`portfolio`), `contactos.md` (`contact`), `apoio-capilar.md` (`support`). Permalinks match the old site (`/servicos/`, `/portfolio/`, `/contactos/`) plus `/sobre/` and `/apoio-capilar/`. Titles split into `headline` and an optional `headline_accent` (rendered gold and italic). Pages end with the gold contact band, set by `band_title` and `band_text`.
- Structured content is in `_data/`: `settings.yml` (name, phone, email, Instagram URL, links; Instagram shows in the contact band, on Contactos and as `sameAs`), `services.yml`, `portfolio.yml` (categories with credits; `featured: true` shows a credit on the home page). Never hard-code the phone or email in layouts.
- Media goes in `assets/uploads/`. Logos and favicons are in `assets/images/`.

## Design

- The design source is `pen/genaramos.pen` (open it with the Pencil MCP tools, never read it directly). The chosen direction is `A · Noir` (a reusable frame); `A · Noir (claro)` is an instance of it with `theme: {mode: light}`, so edit A and both themes follow. Inner pages `Sobre`, `Serviços`, `Portfólio` and `Contactos` follow the same pattern (reusable dark frame plus a `(claro)` instance). Shared components: `Site Nav` (override the active link's fill to `$accent` per page), `Site Footer` and `Theme Switcher` (variants `selection: system | light | dark`). Components must not set their own `theme`, or they won't follow the page. The `Design System` board holds the palette, the semantic tokens and the switcher spec. `B · Atelier`, `C · Créditos` and `D · Ouro` are rejected alternatives kept for reference.
- Colours in A must use the semantic, themed variables (`bg`, `surface`, `text`, `muted`, `subtle`, `rule`, `rule-strong`, `accent`, `accent-fill`, `on-accent`), never palette steps or hex values directly. Gold text on light backgrounds is `gold-700` (`#FECE45` fails contrast on white); `gold-400` is only for fills there.
- Themes: `_sass/_tokens.scss` defines dark tokens on `:root`, light tokens under `prefers-color-scheme: light` (unless `data-theme="dark"`), and light again for `[data-theme="light"]`. An inline script in `<head>` of `_layouts/default.html` sets `data-theme` from localStorage before paint; the switcher script at the end of that layout stores or clears the choice (no stored value = Sistema). Both logo versions are in the markup and CSS shows one per theme (`--logo-dark` / `--logo-light`).
- Icons are Lucide 0.460.0 SVGs copied into `_includes/icons/`; use `{% include icon.html name="sun" %}`. To add one, copy it from the `lucide-static` package the same way (class `icon`, no width/height).
- Styles: `_sass/_base.scss` (tokens in use, buttons, band, credit rows), `_header.scss`, `_home.scss`, `_pages.scss` (Sobre, Serviços, Portfólio, Contactos), `_footer.scss`. Avoid Liquid `page[a[1]]` nested lookups; assign the key first.
- Brand colours come from the logo (`logo-design/`): gold `#FECE45`, ink `#141414`, navy `#000061`, white. Tokens are CSS variables in `_sass/_tokens.scss` and match the variables in the .pen file.
- The logo keeps its gold scissors in both themes: gold/white on dark, gold/black on light (recoloured from `logo-design/Logo-02.svg`). The navy/black originals are not used on the site.
- Only the one-page public CV is published, as `assets/uploads/cv-gena-ramos.pdf`. `pen/CV - Gena Ramos - full.pdf` holds private details: it is gitignored and must never be copied into the site or committed. `_data/portfolio.yml` follows the full CV's credit list, with theatre credits grouped by `venue`.
- Apoio Capilar is Gena's hair-loss and wig support service in partnership with Pampas Company (Torres Vedras), and it should stay prominent: it has its own menu item, and `_includes/support-teaser.html` (copy from the `teaser` in `apoio-capilar.md`) highlights it on the home page, after the "Sobre mim" bio, and on Serviços. Keep the tone discreet and caring. The highlights use `assets/uploads/apoio-fitting.jpg`, a frame from the Pampas video, cropped to 44:52 above the burned-in caption, upscaled 2x with the EDSR super-resolution model (OpenCV dnn_superres), lightly denoised, sharpened and warmed.
- The Apoio Capilar hero shows `assets/uploads/apoio-capilar.mp4`, Pampas footage of Gena at work. It is re-encoded without audio (`ffmpeg -an -crf 26 -movflags +faststart`), autoplays muted and looping, has a pause button, and stays paused under `prefers-reduced-motion`. Keep it 9:16 and uncropped: the captions are burned into the lower part. The poster is a frame taken at 14.5s.
- "Vai de Mail a Pior" is spelled that way on purpose (a pun on email). Don't correct it.
- `pen/` holds only the design: `genaramos.pen` and the images it references in `pen/images/`. Source files (originals, raw footage, flyers) don't belong in the repo; keep them outside it. `pen/images/old/` (raw downloads from the old site) and the full CV are gitignored and local only.

# TakeIntel

AI & tech, just works. Built with Jekyll and Chirpy, with **Light**, **Dark**, **Neon**, and **System** themes.

## Local Preview

```bash
bundle install
bundle exec jekyll serve --livereload
```

Include drafts while writing:

```bash
bundle exec jekyll serve --livereload --drafts
```

## Publishing a Post

1. Copy `_drafts/first-article-template.md` into `_posts/YYYY-MM-DD-your-slug.md`.
2. Fill in `title` (≤ 60 chars), `description` (120–155 chars), `date`, `categories`, and `tags`.
3. Optional: add a `1200×630` cover image under `assets/img/posts/` and set `image.path` + `image.alt`.
4. Commit and push to `main` — Cloudflare Pages rebuilds automatically.

## Deploy Free on Cloudflare Pages (`*.pages.dev`)

1. Push this repo to GitHub.
2. Open **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
3. Pick your repo and set:
   - **Framework preset**: `Jekyll` (or `None`)
   - **Build command**: `JEKYLL_ENV=production bundle exec jekyll build`
   - **Build output directory**: `_site`
4. Click **Save and Deploy**. Cloudflare gives you a free `https://<project>.pages.dev` URL with SSL and CDN.
5. Set that exact URL in `_config.yml` (`url: "https://<project>.pages.dev"`), commit, and push so canonical URLs, `sitemap.xml`, `robots.txt`, and `og:image` point to your live domain.

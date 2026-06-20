# FitWise — Site Files

A 4-page static site: homepage, About/Trust page, blog index, and one full review-post template, ready to deploy on GitHub Pages for free.

## Files
- `index.html` — homepage
- `about.html` — About + affiliate disclosure (don't skip editing this — Amazon and Google both check it)
- `blog.html` — review index page
- `post-template.html` — your review post template. Duplicate this file for every new article.
- `assets/style.css` — all styling, shared across every page

## Deploy to GitHub Pages (free, ~10 minutes)

1. Create a free GitHub account at github.com if you don't have one.
2. Click **New repository**. Name it `fitwise` (or anything). Set it to **Public**. Don't add a README.
3. On the new repo page, click **uploading an existing file** and drag in all the files from this folder (keep the `assets` folder structure intact).
4. Commit the upload.
5. Go to **Settings → Pages** in the repo.
6. Under "Build and deployment," set Source to **Deploy from a branch**, branch = `main`, folder = `/ (root)`. Save.
7. Wait 1-2 minutes. Your site will be live at `https://yourusername.github.io/fitwise/`.

To use a real domain later (e.g. `fitwise.com`), buy the domain anywhere (~$10-12/yr), then add a `CNAME` file pointing to it — GitHub's Pages docs walk through this when you're ready.

## Before you publish content

1. **Edit `about.html`** — replace generic team language with anything true and specific about you. This page builds trust with both readers and Amazon Associates reviewers.
2. **Replace `#` placeholder links** in `post-template.html` with your real Amazon Associates (or other affiliate) links once approved.
3. **Write 3-5 real articles** using `post-template.html` as your pattern before applying to Amazon Associates — they want to see live content first.
4. **Update `blog.html` and `index.html`** post lists as you add real articles — copy the `post-row` block pattern.

## Adding a new review post

1. Duplicate `post-template.html`, rename it (e.g. `creatine-review.html`).
2. Replace the title, meta description, hero text, body content, and verdict cards with your new product's content.
3. Add a `post-row` link to it in `blog.html` and (if recent) `index.html`.

## Design notes
Palette and type choices are documented as CSS variables at the top of `assets/style.css` — change `--turmeric`, `--sage`, etc. there to retheme the whole site at once.

# Developing [zqureshi.in](https://zqureshi.in/)

Edit [`dist/index.html`](dist/index.html) directly. The `dist/` directory is the source of the published site. It contains the homepage, a 404 page, and all their assets. There’s no framework, package install, or build step. The homepage uses inline CSS and JavaScript and loads no tracking scripts or third-party assets.

## Attribution

- Never include AI attribution in commits, pull requests, comments, emails, or other messages.
- Never add Co-authored-by trailers for AI assistants.
- Never include "Generated with Codex" or similar AI signatures.
- Use my configured Git identity for commits.
- If attribution is mandatory or will be added automatically, stop and inform me before committing, publishing, or sending.

## Preview locally

Run this from the repository root with Python 3, then open [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000 --directory dist
```

Save your changes and refresh the page. Stop the server with Ctrl+C.

If the images or fonts are missing, check that `dist/` is the web root. Paths such as `/bay.webp` and `/type/news.woff2` resolve from the root of the server. Opening the HTML as a local file or serving the repository root breaks those paths.

Python’s server lets you preview [the 404 page](http://localhost:8000/404.html) directly. Check the actual missing-route response, custom headers, and redirects on Cloudflare.

## Edit the homepage

- **Introduction and work.** Update the visible copy and check the page title, description, and Open Graph metadata in `<head>`. The `.current` span marks the current role.
- **Shopify systems.** Each project uses a native `<details class="entry">` element. Its `<summary>` holds the name and category. The `.story` block contains the description and references. Keep existing IDs stable so shared links still open the right project. The script at the end of the page opens a matching entry on initial load and on `hashchange`.
- **Hudi note.** Keep the button’s `title` and the text in `#hudi-note` identical. JavaScript removes the native title once the interactive tooltip takes over.
- **Elsewhere.** The footer contains the GitHub, LinkedIn, Twitter, and Notes links. Keep the email as plain text with italic *at* and *dot* separators. Leave out `mailto:` links and hidden copies of the address.

## Keep the README in sync

[`README.md`](README.md) mirrors the public homepage on GitHub. Update it by hand when changing the copy, artwork, or links in `dist/index.html`. Keep setup and deployment instructions in this file. Cloudflare serves only `dist/`.

- Use repository-relative image paths such as `dist/bay.webp`. The website uses root-relative paths such as `/bay.webp`.
- Point the navigation at the Markdown headings. For example, Systems links to `#shopify-systems` in the README and `#systems` on the site.
- Keep a blank line after each `<summary>` and before `</details>` so Markdown links render inside the disclosure.
- Keep the Hudi footnote in sync with the tooltip. The live clock and theme switcher run only on the website.

## Styles and assets

The `<style>` block defines the light palette in `:root` and overrides it in `:root[data-theme=dark]`. The layout adapts at 68, 54, 42, and 24 rem. The final media queries handle reduced motion and printing.

| File | How the page uses it |
| --- | --- |
| [`dist/bay.webp`](dist/bay.webp) | The 1056 × 528 Golden Gate Bridge engraving loads at high priority. The `.view` rules adapt the same image for each theme. |
| [`dist/cities.webp`](dist/cities.webp) | A 588 × 196 strip loads lazily. Three square crops show Lucknow, Toronto, and San Francisco from left to right. CSS adds the stamp edges and rotation. |
| [`dist/type/`](dist/type/) | The page preloads Newsreader regular (`news.woff2`), Newsreader italic (`news-i.woff2`), and Inter (`text.woff2`). Keep the preload paths and `@font-face` declarations in sync. |
| [`dist/favicon.svg`](dist/favicon.svg) | The ZQ monogram uses outlines from Newsreader Italic. |

See [the illustration notes](illustrations.md) for composition, color, and cropping details. The self-hosted Latin font subsets include the SIL Open Font License for [Newsreader](dist/type/newsreader-license.txt) and [Inter](dist/type/inter-license.txt). The three inline company marks come from Gil Barbara’s SVG Logos collection via Iconify under CC0. The brands belong to their respective owners.

## Check changes locally

- [ ] Check the desktop and narrow phone layouts. At 42 rem and below, the Systems navigation link disappears and the project list remains available below Work.
- [ ] Tab through the skip link, navigation, theme button, work section, project summaries, and footer. Check for visible focus and toggle a summary with the keyboard.
- [ ] Open [Monorail](http://localhost:8000/#monorail), [Trekkie](http://localhost:8000/#trekkie), [Seamster](http://localhost:8000/#seamster), [Merlin](http://localhost:8000/#merlin), and [Slinky](http://localhost:8000/#slinky). Try changing the hash in an open tab as well as loading a link directly.
- [ ] Hover, focus, or tap Hudi to show the note. Press Escape or click outside it to dismiss it. Check that it fits inside the paragraph on a narrow screen.
- [ ] Check both themes and reload after toggling. The browser stores the choice under `zq-theme` in local storage. Clear that key and reload to test the default. The page starts in light mode from 8 a.m. until 8 p.m. in the visitor’s local time and in dark mode otherwise. It keeps that theme while open.
- [ ] Check the clock against San Francisco time. It uses `America/Los_Angeles` and updates each minute, independently of the visitor’s time zone.
- [ ] Disable JavaScript and reload. The main text, links, and project disclosures should still work. The clock and theme button stay hidden.

## Deploy to Cloudflare Workers

Check the deployment configuration without publishing a new version. This command uses Node.js and `npx` from the repository root.

```sh
npx wrangler@4 deploy --dry-run
```

Cloudflare Workers Builds deploys pushes to `master`. The project root is the repository root, the build command is empty, and the deploy command is `npx wrangler deploy`.

| Where to make a change | What it controls |
| --- | --- |
| [`wrangler.jsonc`](wrangler.jsonc) | The `zqureshi-github-com` Worker serves `./dist` at `zqureshi.in`. The `workers.dev` address and per-version preview URLs are disabled. The `404-page` setting selects [`dist/404.html`](dist/404.html) for unknown routes. |
| [`dist/_headers`](dist/_headers) | All assets use `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`. Browsers cache the favicon for one day. Keep Cloudflare’s default revalidation for unversioned HTML and avoid immutable caching for those pages. |
| Workers Builds → Settings → Build → Branch control | Manage branch previews separately from the per-version URL setting. |
| Cloudflare zone rules | Redirect `www` to the root domain and preserve both the path and query string. When changing root-domain DNS, keep `til.zqureshi.in` and the email records intact. |

After deployment, check the [homepage](https://zqureshi.in/), a [project deep link](https://zqureshi.in/#monorail), and a missing path. Confirm the missing path returns HTTP 404 and the custom page links back to the homepage.

## Project references

The first-person accounts of Zeeshan’s work come from his biography. The links below give background on the systems. The accompanying notes identify details he supplied directly.

### Monorail

- [Shopify-Made Patterns in Our Rails Apps](https://shopify.engineering/shopify-made-patterns-in-our-rails-apps) (Shopify Engineering, July 13, 2021) covers schemas, versioning, and Kafka contracts.
- [Schematizing Deletion at Scale](https://shopify.engineering/managing-pii-shopify-scale) (Shopify Engineering, June 10, 2021) explains schema-based privacy handling, tokenization, and redaction. Zeeshan supplied and approved the descriptions of GDPR and CCPA coverage, SDK support, and his role in the work.

### Trekkie

[Real “Oh, damn!” moments from data engineers](https://medium.com/bigeye/real-oh-damn-moments-from-data-engineers-d900f1961c14) (Bigeye, October 11, 2022) briefly quotes Zeeshan on Trekkie. He supplied and approved the details about tracking pixels, per-store bundles, clickstream funnels, and the transition to Monorail.

### Seamster

- [How to Build a Production Grade Workflow with SQL Modelling](https://shopify.engineering/build-production-grade-workflow-sql-modelling) (Shopify Engineering, November 19, 2020).
- [How Shopify Is Building Their Production Data Warehouse Using DBT](https://www.dataengineeringpodcast.com/episodepage/how-shopify-is-building-their-production-data-warehouse-using-dbt) (Data Engineering Podcast, episode 171, February 9, 2021) features Zeeshan Qureshi and Michelle Ark.

### Merlin

[The Magic of Merlin: Shopify’s New Machine Learning Platform](https://shopify.engineering/merlin-shopify-machine-learning-platform) (Shopify Engineering, April 6, 2022).

### Slinky

- The [University of Toronto’s ARIA 2018 research showcase](https://www.cs.toronto.edu/dcs/graddocs/mscac/ARIA_2018.pdf#page=31) describes the in-memory behavioral query engine on page 31 and names Zeeshan as industry supervisor.
- [US11341146B2](https://patents.google.com/patent/US11341146B2/en) covers funnel queries across multiple data partitions.
- [US11341149B2](https://patents.google.com/patent/US11341149B2/en) covers bitmap filtering for funnel queries.

### Hudi

The [Apache incubation proposal](https://cwiki.apache.org/confluence/spaces/INCUBATOR/pages/109454828/HudiProposal) gives the project’s background. Zeeshan supplied and approved the note about exploring Hudi with Vinoth and the Uber team and the extent of its deployment at Shopify.

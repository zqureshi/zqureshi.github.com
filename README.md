# Zeeshan Qureshi

A single static homepage with local fonts, two illustrations, embedded CSS and small inline scripts. No tracking, third-party asset requests, framework, or build step.

## Edit and preview

Edit `dist/index.html` directly. Serve `dist/` as the web root so all asset paths resolve.

```sh
python3 -m http.server 8000 --directory dist
```

The five Shopify entries use native HTML disclosures. Direct links such as `/#monorail` and `/#seamster` open the relevant section. The Hudi note works on hover, focus, and tap. Press Escape or click outside to dismiss it.

When there's no saved preference, the page opens in light mode from 8 a.m. until 8 p.m. in the visitor's local time and dark mode otherwise. The sun or moon button switches themes immediately and saves the choice in the browser. The theme stays the same while the page is open. The clock always shows San Francisco time.

The Elsewhere footer holds all four social links. The email stays as plain text with italic separators. There is no address link or hidden machine-readable address.

## Artwork and fonts

- The Golden Gate Bridge and the Lucknow, Toronto, and San Francisco stamps use two local WebP files. The browser loads the stamp strip lazily.
- Newsreader and Inter are self-hosted Latin subsets. Their SIL Open Font License files are in `dist/type/`. The monogram is outlined from Newsreader Italic.
- The three inline company marks come from Gil Barbara’s SVG Logos collection via Iconify, published under CC0. The brands belong to their respective owners.

## Deploy to Cloudflare Workers

Cloudflare Workers Builds deploys pushes to `master` from the repository root. The build command is empty and the deploy command is `npx wrangler deploy`. The `zqureshi-github-com` Worker serves `dist/` directly at [zqureshi.in](https://zqureshi.in/).

`wrangler.jsonc` disables the production `workers.dev` address and per-version URLs. Manage branch previews separately in Workers Builds under **Settings → Build → Branch control**.

Check the deployment configuration locally before pushing.

```sh
npx wrangler@4 deploy --dry-run
```

The custom domain is configured in `wrangler.jsonc`. Manage the `www` redirect in Cloudflare’s zone rules and preserve both the path and query string.

Keep `til.zqureshi.in` and any email DNS records intact when changing the root domain.

Cloudflare serves and caches the static assets. HTML keeps Cloudflare’s default browser revalidation behavior; the favicon has a one-day browser cache. Avoid adding immutable caching to the unversioned HTML. Unknown routes use `dist/404.html`.

## Files

- `dist/index.html`: homepage, styles, and interactions.
- `dist/favicon.svg`: outlined ZQ monogram.
- `dist/404.html`: missing-page fallback.
- `dist/_headers`: static response headers.
- `wrangler.jsonc`: Cloudflare Workers deployment configuration.

## Project references

Each Shopify entry links to public references. The descriptions of Zeeshan’s involvement come from his supplied biography; these links provide background on the systems.

- Monorail: [Shopify-Made Patterns in Our Rails Apps](https://shopify.engineering/shopify-made-patterns-in-our-rails-apps), Shopify Engineering, July 13, 2021. Includes Monorail’s schemas, versioning, and Kafka contracts.
- Monorail privacy architecture: [Schematizing Deletion at Scale](https://shopify.engineering/managing-pii-shopify-scale), Shopify Engineering, June 10, 2021. Describes schema-based privacy handling, tokenization, and redaction. The GDPR/CCPA scope, SDK support, and personal contribution wording were supplied and approved by Zeeshan; the public post documents the underlying architecture.
- Trekkie: [Real “Oh, damn!” moments from data engineers](https://medium.com/bigeye/real-oh-damn-moments-from-data-engineers-d900f1961c14), Bigeye, October 11, 2022. Quotes Zeeshan describing Trekkie; this is an article mention rather than a dedicated technical write-up. The tracking-pixel interface, per-store bundles, clickstream funnel workflow, and transition to Monorail wording were supplied and approved by Zeeshan.
- Seamster: [How to Build a Production Grade Workflow with SQL Modelling](https://shopify.engineering/build-production-grade-workflow-sql-modelling), Shopify Engineering, November 19, 2020.
- Seamster podcast: [How Shopify Is Building Their Production Data Warehouse Using DBT](https://www.dataengineeringpodcast.com/episodepage/how-shopify-is-building-their-production-data-warehouse-using-dbt), Data Engineering Podcast, episode 171, February 9, 2021. Features Zeeshan Qureshi and Michelle Ark.
- Merlin: [The Magic of Merlin: Shopify’s New Machine Learning Platform](https://shopify.engineering/merlin-shopify-machine-learning-platform), Shopify Engineering, April 6, 2022.
- Slinky: [ARIA 2018 research showcase, PDF page 31](https://www.cs.toronto.edu/dcs/graddocs/mscac/ARIA_2018.pdf#page=31), University of Toronto. The Slinky abstract describes an in-memory behavioral query engine and names Zeeshan as the industry supervisor.
- Slinky patent 1: [US11341146B2](https://patents.google.com/patent/US11341146B2/en), funnel queries across multiple data partitions.
- Slinky patent 2: [US11341149B2](https://patents.google.com/patent/US11341149B2/en), bitmap filtering for funnel queries.
- Hudi: [Apache incubation proposal](https://cwiki.apache.org/confluence/spaces/INCUBATOR/pages/109454828/HudiProposal). The tooltip wording about collaboration and the extent of Shopify’s deployment was supplied and approved by Zeeshan.

<p align="right">
  <a href="#work">Work</a> ·
  <a href="#shopify-systems">Systems</a> ·
  <a href="#about">About</a> ·
  <a href="#elsewhere">Elsewhere</a>
</p>

<img align="right" src="dist/bay.webp" width="45%" alt="An engraving of the Golden Gate Bridge seen from the Marin Headlands.">

# [Zeeshan *Qureshi*](https://zqureshi.in/)

I build data infrastructure, developer tools, and engineering teams.

San Francisco, CA

<br clear="right">

## Work

### [Composio](https://composio.dev/) · Current

I lead engineering across San Francisco and India.

### dbt Labs

I led dbt open source and set up the company’s India offices.

### Shopify

I spent most of my twenties building data infrastructure at Shopify. I worked with Spark, Kafka, Presto, Parquet, dbt, Nginx, OpenResty, K8s, eBPF, and Hudi[^hudi].

[^hudi]: We explored Hudi with Vinoth and the Uber team early on, but never fully deployed it in production at Shopify.

Earlier in my career, I worked at **AWS** and **Google**.

## Shopify systems

<details>
<summary><strong>Monorail</strong> · Structured logging</summary>

I built Shopify’s structured logging system. It became the foundation for [GDPR and CCPA compliance](https://shopify.engineering/managing-pii-shopify-scale) across our streaming data.

We generated SDKs for Ruby, Go, Python, and TypeScript. Our edge SDK also exposed a pixel endpoint that worked from any language. I worked with the privacy team on how to tokenize and redact data, and they implemented those changes.

[Monorail at Shopify Engineering](https://shopify.engineering/shopify-made-patterns-in-our-rails-apps)

</details>

<details>
<summary><strong>Trekkie</strong> · Storefront analytics</summary>

I built Shopify’s storefront analytics system. Trekkie gave us one interface for tracking pixels and used tree shaking to ship only the JavaScript each store needed.

Data scientists could click through a storefront to define a funnel, then compare it with live clickstream data. Trekkie collected clicks, scrolls, and page changes for analysis after the fact.

With Monorail, we defined events up front, annotated each field with its type and privacy requirements, and collected only what we needed.

[On building Trekkie, in Bigeye](https://medium.com/bigeye/real-oh-damn-moments-from-data-engineers-d900f1961c14)

</details>

<details>
<summary><strong>Seamster</strong> · SQL modeling with dbt</summary>

I built Shopify’s SQL modeling system on top of dbt in collaboration with the dbt team. Michelle Ark and I talked about that work on the [Data Engineering Podcast](https://www.dataengineeringpodcast.com/episodepage/how-shopify-is-building-their-production-data-warehouse-using-dbt).

[How we modeled data at Shopify](https://shopify.engineering/build-production-grade-workflow-sql-modelling)

</details>

<details>
<summary><strong>Merlin</strong> · Machine learning platform</summary>

I kicked off Merlin, Shopify’s second-generation machine learning platform.

[The Magic of Merlin](https://shopify.engineering/merlin-shopify-machine-learning-platform)

</details>

<details>
<summary><strong>Slinky</strong> · Real-time query engine · Research</summary>

Michelle Ark and I worked on an in-memory query engine that let us slice behavioral data and compare funnels in real time.

[Research abstract (PDF)](https://www.cs.toronto.edu/dcs/graddocs/mscac/ARIA_2018.pdf#page=31) · Patents [1](https://patents.google.com/patent/US11341146B2/en "Funnel queries across multiple data partitions") and [2](https://patents.google.com/patent/US11341149B2/en "Bitmap filtering for funnel queries")

</details>

## About

<img align="right" src="dist/cities.webp" width="34%" alt="Rumi Darwaza in Lucknow, the Toronto waterfront, and San Francisco’s Painted Ladies.">

I grew up in Lucknow, India. I studied computer science at the University of Toronto and spent most of my adult life in the city.

I now call San Francisco home.

<br clear="right">

## Elsewhere

[GitHub](https://github.com/zqureshi) · [LinkedIn](https://www.linkedin.com/in/zeeshanq/) · [Twitter](https://x.com/zeeshanq) · [Notes](https://til.zqureshi.in/)

mail *at* zqureshi *dot* in

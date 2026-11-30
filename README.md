# Hearth & Crumb Bakery: site redesign concept

A performance-focused redesign concept for a small bakery's mobile site. The homepage is a fast static front page that sends customers into a hosted ordering platform for checkout.

This is a fictional bakery used as a public portfolio piece. It is not a live shop.

**Live demo:** https://martialsystems.github.io/bakery-site-redesign/

## Results

Measured on the live demo on 30 November 2026 (America/Chicago) with Lighthouse 13.6, mobile preset, median of three runs:

| Category | Score |
| --- | ---: |
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

Median largest contentful paint was 0.93 s. Transfer size was 92 KB.

![Lighthouse scores for the live demo](docs/lighthouse.png)

## Tech

- Static HTML, inline CSS, system fonts, no framework
- Responsive images, a preload for the hero image, and lazy-loading for the rest
- Open or closed status from the visitor's local time in the shop's time zone
- Sticky order and call bar on small screens

## License

Copyright (c) 2026 Martial Systems LLC. All rights reserved. See [LICENSE](LICENSE). Concept by Martial Systems LLC.

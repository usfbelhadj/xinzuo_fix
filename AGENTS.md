# Repository Guidelines

## Project Structure & Module Organization

This is a Shopify theme snapshot for the Xinzuo hiring task. Theme code uses standard Shopify directories:

- `layout/`: root Liquid layouts such as `theme.liquid`.
- `templates/`: JSON and Liquid page, product, collection, cart, and search templates.
- `sections/`, `blocks/`, `snippets/`: reusable Liquid UI modules. Edit the smallest relevant module.
- `assets/`: JavaScript, CSS, fonts, icons, and small theme assets.
- `config/` and `locales/`: theme settings and translations.
- `media/`, `media-manifest.json`, and `seed.json`: seed data and optimized storefront media.
- `scripts/`: Node scripts for seeding a Shopify dev store and pushing the theme.

## Build, Test, and Development Commands

There is no package manager script file. Run commands from the repository root:

- `copy .env.example .env`: create local Shopify credentials on Windows. Never commit `.env`.
- `node scripts/setup.mjs`: dry-run the full seed and theme push.
- `node scripts/setup.mjs --write`: seed content and media, then push and publish the theme.
- `node scripts/setup.mjs --write --full`: seed the full catalogue.
- `node scripts/setup.mjs --write --wipe`: wipe store content and non-main themes before reseeding.
- `node scripts/seed-to-dev-store.mjs --write`: seed content and media only.
- `node scripts/push-theme.mjs --write`: push theme files only.

## Coding Style & Naming Conventions

Follow the existing Shopify theme style. Use kebab-case filenames for Liquid, CSS, and JS modules, for example `product-card.liquid` and `sticky-add-to-cart.js`. Keep JS behavior scoped to its matching Liquid module where possible. Use two-space indentation in Liquid/JSON and preserve existing CSS custom property patterns. Avoid broad rewrites of generated-looking JSON templates.

## Testing Guidelines

No automated test suite is included. Validate in a Shopify development store after `node scripts/setup.mjs --write` or `node scripts/push-theme.mjs --write`. Check the affected page on desktop and mobile, including cart interactions, variant changes, keyboard focus, and console errors. For visual fixes, capture `before.png` and `after.png` in the repo root.

## Commit & Pull Request Guidelines

Recent commits use concise, imperative summaries such as `Fix broken storefront...` or `README: update timing...`. Keep commits focused and explain user-visible impact. For hiring-task submissions, include at least three commits, `NOTE.md`, screenshots, and a README Loom URL. PR descriptions should list the issue, fix, validation, and screenshots for UI changes.

## Security & Configuration Tips

Keep Shopify Admin API tokens only in `.env`. Required scopes are limited to products, themes, and content read/write access. Do not add customer, order, payment, refund, webhook, or app data.

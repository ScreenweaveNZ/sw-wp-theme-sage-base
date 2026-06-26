# ScreenWeave Sage Base Theme

Sage-based parent theme experiment for ScreenWeave WordPress client sites.

This theme is scaffolded from Roots Sage and customised as a ScreenWeave parent theme. It is intended to be installed into client sites by `sw-wp-site-template` through the theme manifest.

## Purpose

Use this when a WordPress project should feel closer to the ScreenWeave Payload/Next workflow:

- Tailwind CSS
- Vite-built assets
- Laravel Blade templates
- Acorn/Sage structure
- WordPress block editor support
- parent theme + client child theme model

## Install from site template manifest

```text
github|theme|screenweave-sage-base|ScreenweaveNZ/sw-wp-theme-sage-base|v1.0.0|
```

Client child themes should use:

```css
/*
Theme Name: Client Name
Template: screenweave-sage-base
*/
```

## Development

```bash
composer install
pnpm install
pnpm build
```

## Deployment note

The WordPress site template currently installs themes from GitHub zip archives during Docker build. To keep that simple, this repo commits production build output and Composer vendor files so the downloaded theme is runnable without executing Composer/Node in the site image.

Longer term, we may move to release artifacts or a dedicated theme build pipeline.

## Updating from Sage

Sage is a starter theme, not a parent theme product. This repo owns its code after scaffolding.

To review upstream Sage changes:

```bash
git fetch sage-upstream
git log sage-upstream/main --oneline -10
git diff main..sage-upstream/main
```

Apply useful changes manually, test, then tag a new ScreenWeave version.

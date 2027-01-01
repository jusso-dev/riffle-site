# Riffle website

[Visit the site](https://jusso-dev.github.io/riffle-site/) · [Riffle scanner and documentation](https://github.com/jusso-dev/riffle)

Static Astro site for Australian government and small business teams evaluating Riffle. The page explains a payroll exposure using the scanner's sample data. It runs no scans and has no embedded form or analytics.

## Development

Use Node.js 26 and npm.

```sh
npm ci
npm run dev
```

Open the local address printed by Astro with the `/riffle-site/` base path.

```sh
npm run check
npm run build
npm run preview
```

GitHub Pages publishes the static `dist/` output on pushes to `main`. For a new deployment, select GitHub Actions in Pages settings and update `site` and `base` in `astro.config.mjs` to match the destination.

## Content and assets

- Update the trial, developer contact, demo and documentation destinations in `src/links.ts`. The film and contact form open on external sites.
- Check product claims against the public scanner documentation when changing the page. Connector coverage varies. Mappings support review and do not establish compliance.
- Riffle marks and sample screens come from [Riffle](https://github.com/jusso-dev/riffle). The Australia illustration is AI-generated and depicts example data types, not infrastructure locations.
- Fonts, images and icons are served locally. See `public/` for the Riffle, Figtree, Lucide and Circle Flags notices. [SVG Logos](https://github.com/gilbarbara/logos) provides the integration marks. Trademarks belong to their owners.
- The package overrides select patched versions of two indirect SVG processing dependencies. Revisit them when upgrading Astro or SVGO.

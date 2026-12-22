---
okf_version: "0.3"
title: "oriz-read-guides-home knowledge"
description: "Repository scope, commands, and navigation for oriz-read-guides-home within the ORIZ site family."
license: AGPL-3.0-or-later
---

# oriz-read-guides-home knowledge

Oriz Food & Cooking blog hub (oriz.in/blog/food/): Indian cooking science, food labels, cookware safety, fermentation, regional food and dining rights.

## Scope and ownership

- Checkout: `subs/oriz-read/subs/oriz-read-guides/subs/oriz-read-guides-home` inside `oriz-site`.
- This repository owns its local source, commands, architecture, decisions, and review lessons. Family policy and routing belong to the [ORIZ umbrella](../../../../../../../okf/index.md).
- This checkout has no checked-out child repositories declared in its root `.gitmodules`.
- Parent bundle: [oriz-read-guides](../../../okf/index.md).

## Commands

Commands below are taken from the checked-out package manifests. Run them in the listed directory; deploy and publishing commands are not implied by a build.

### `site/food`

Source: [site/food/package.json](../site/food/package.json).

`pnpm install` installs this package.

| Command | Script |
| --- | --- |
| `pnpm run dev` | `node ../../scripts/oriz-md.mjs mdx && astro dev` |
| `pnpm run build` | `node ../../scripts/oriz-md.mjs mdx && astro build` |
| `pnpm run preview` | `astro preview` |
| `pnpm run typecheck` | `node ../../scripts/oriz-md.mjs mdx && astro check` |
| `pnpm run lint` | `biome check .` |
| `pnpm run format` | `biome check --write .` |
| `pnpm run test` | `node ../../scripts/oriz-md.mjs mdx && vitest run` |
| `pnpm run check:budget` | `node scripts/check-budget.ts` |
| `pnpm run check:files` | `node scripts/check-files.ts` |
| `pnpm run check` | `npm run typecheck && npm run lint && npm test` |
| `pnpm run deploy` | `wrangler deploy` |

### `site/home`

Source: [site/home/package.json](../site/home/package.json).

`pnpm install` installs this package.

| Command | Script |
| --- | --- |
| `pnpm run dev` | `node ../../scripts/oriz-md.mjs mdx && astro dev` |
| `pnpm run build` | `node ../../scripts/oriz-md.mjs mdx && astro build && node scripts/check-files.ts` |
| `pnpm run preview` | `astro preview` |
| `pnpm run typecheck` | `node ../../scripts/oriz-md.mjs mdx && astro check` |
| `pnpm run lint` | `biome check .` |
| `pnpm run format` | `biome check --write .` |
| `pnpm run test` | `node ../../scripts/oriz-md.mjs mdx && vitest run` |
| `pnpm run check:budget` | `node scripts/check-budget.ts` |
| `pnpm run check:files` | `node scripts/check-files.ts` |
| `pnpm run check` | `npm run typecheck && npm run lint && npm run test` |
| `pnpm run deploy` | `wrangler deploy` |

### `site/style`

Source: [site/style/package.json](../site/style/package.json).

`pnpm install` installs this package.

| Command | Script |
| --- | --- |
| `pnpm run dev` | `node ../../scripts/oriz-md.mjs mdx && astro dev` |
| `pnpm run build` | `node ../../scripts/oriz-md.mjs mdx && astro build && node scripts/postbuild.ts` |
| `pnpm run preview` | `astro preview` |
| `pnpm run typecheck` | `node ../../scripts/oriz-md.mjs mdx && astro check` |
| `pnpm run lint` | `biome check .` |
| `pnpm run format` | `biome check --write .` |
| `pnpm run test` | `node ../../scripts/oriz-md.mjs mdx && vitest run` |
| `pnpm run check:budget` | `node scripts/check-budget.ts` |
| `pnpm run check:files` | `node scripts/check-files.ts` |
| `pnpm run check` | `npm run typecheck && npm run lint && npm run test` |
| `pnpm run deploy:preview` | `wrangler deploy` |

## Local sources

- [README.md](../README.md)

Package scripts and `.gitmodules` describe this checkout. Older README names and URLs may describe a retired deployment; use the umbrella route table before deploying.

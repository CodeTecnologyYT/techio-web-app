# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `pnpm dev` — start dev server at `localhost:4321`
- `pnpm build` — production build to `./dist/`
- `pnpm preview` — preview the built site
- `pnpm astro check` — type-check `.astro` and `.ts` files (no separate lint/test tooling is configured yet)

Node `>=22.12.0` and pnpm are required (see `package.json` `engines` and the `pnpm-workspace.yaml`).

## Architecture

This is a single-package Astro 6 project bootstrapped from the official `basics` starter. There is no backend, no API routes, no client framework integration (React/Vue/Svelte), and no test suite — anything beyond static `.astro` pages will need to be added from scratch.

- `src/pages/` — file-based routes. `index.astro` composes `Layout` + `Welcome`.
- `src/layouts/Layout.astro` — root HTML shell (shared `<head>`, global styles).
- `src/components/` — reusable `.astro` components.
- `src/assets/` — imported assets (processed by Astro's build pipeline). Contrast with `public/`, which is served as-is.
- `astro.config.mjs` — empty `defineConfig({})`; any integrations (Tailwind, MDX, framework adapters, SSR adapters) must be added here, typically via `pnpm astro add <integration>`.
- `tsconfig.json` extends `astro/tsconfigs/strict` — keep code strict-mode clean.

### pnpm workspace quirks

`pnpm-workspace.yaml` carries two non-default settings worth preserving when bumping deps:

- `allowBuilds` denies `esbuild` and `sharp` postinstall scripts — re-enable explicitly if a dependency genuinely needs them.
- `minimumReleaseAgeExclude` lists `astro@6.4.7` as an exception, which implies a global `minimumReleaseAge` policy is expected (likely in user-level pnpm config). When upgrading Astro, update or remove this exclusion accordingly.

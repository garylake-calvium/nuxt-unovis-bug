# Unovis SSR Production Build Bug Repro (Nuxt 4)

A minimal reproduction of an SSR 500 error when using `@unovis/vue` in a production Nuxt 4 build.

## Versions

| Package | Version |
|---|---|
| Nuxt | 4.4.8 |
| `@unovis/vue` | 1.6.5 |
| Bun | 1.3.12 |

## The Error

Hard-refreshing (or navigating directly to) `/` in a production SSR build (`bun run build && bun start`) throws a 500 with:

```
Cannot find module '@emotion/cache' from '/Users/gary/Dev/experiments/nuxt-unovis-bug/.output/server/node_modules/@emotion/css/create-instance/dist/emotion-css-create-instance.cjs.js'
```

## Steps to Reproduce

```bash
# 1. Install dependencies
bun install

# 2. Verify dev works fine
bun dev
# → open http://localhost:3000 — chart renders, no error

# 3. Build and start production server
bun run build && bun run preview
# → open http://localhost:3000 in a new tab or hard-refresh
# → 500 error in the terminal / browser
```

Client-side navigation to the page (e.g. clicking a `<NuxtLink>` from another route) also works fine — the crash is **SSR-only**.

## Expected Behaviour

The page renders on the server and returns fine, just as it does in `bun dev`.

## Actual Behaviour

The Nitro server throws a 500 error on every SSR request to `/` because `@emotion/cache` (dependency of `@emotion/css`, itself a dep of `@unovis/ts`) does not expose a default export in ESM context? 

## Workaround

Add the affected packages to Vite/Nitro's transpile list in `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
  build: {
    transpile: ['@unovis/ts', '@unovis/vue', /@emotion\//, 'stylis'],
  },
})
```

If you hotfix only `@emotion/cache` it will do it for `stylis` too, hence the inclusion.

This seems to force Nuxt to bundle these packages and all is well.

## Setup

Make sure to install dependencies:

```bash
# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# bun
bun run dev
```

## Production

Build the application for production:

```bash
# bun
bun run build
```

Locally preview production build:

```bash
# bun
bun run preview
```
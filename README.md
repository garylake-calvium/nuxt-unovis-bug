# Unovis SSR Bug Repro (Nuxt 4)

A minimal reproduction of an SSR crash when using `@unovis/vue` in a production Nuxt 4 build.

## Versions

| Package | Version |
|---|---|
| Nuxt | 4.4.8 |
| `@unovis/vue` | 1.6.5 |
| Bun | 1.3.12 |

## The Error

Hard-refreshing (or navigating directly to) `/` in a production SSR build (`bun run build && bun start`) throws a 500 with:

```
TypeError: (0 , stylis__WEBPACK_IMPORTED_MODULE_X__.default) is not a function
    at ...
```

or a variation such as:

```
SyntaxError: The requested module 'stylis' does not provide an export named 'default'
```

This happens because `@unovis/vue` → `@unovis/ts` → `@emotion/css` → `stylis` uses a CommonJS default export that Nitro's ESM bundler cannot resolve at runtime on the server side.

## Steps to Reproduce

```bash
# 1. Install dependencies
bun install

# 2. Verify dev works fine
bun dev
# → open http://localhost:3000 — chart renders, no error

# 3. Build and start production server
bun run build && bun start
# → open http://localhost:3000 in a new tab or hard-refresh
# → 500 error in the terminal / browser
```

Client-side navigation to the page (e.g. clicking a `<NuxtLink>` from another route) also works fine — the crash is **SSR-only**.

## Expected Behaviour

The page renders on the server and returns HTML, just as it does in `bun dev`.

## Actual Behaviour

The Nitro server throws a 500 error on every SSR request to `/` because `stylis` (a transitive dependency of `@emotion/css`, itself a dep of `@unovis/ts`) does not expose a default export in ESM context.

## Workaround

Add the affected packages to Vite/Nitro's transpile list in `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
  build: {
    transpile: ['@unovis/ts', '@unovis/vue', /@emotion\//, 'stylis'],
  },
})
```

This forces Nuxt to bundle these packages through Vite's CommonJS → ESM transform so the default export is available at SSR runtime.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

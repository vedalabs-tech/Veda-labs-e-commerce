# Deploying the Admin Dashboard to Cloudflare Pages

The admin dashboard (`packages/dashboard-starter`) is a static Vite SPA and deploys to Cloudflare Pages as-is. The Rails/Spree backend keeps running on your own server (Docker, VPS, etc.); the dashboard talks to it over the Store/Admin API.

## Cloudflare Pages project settings

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | `Vite` (or None) |
| Build command | `npx pnpm@10 install --frozen-lockfile && npx pnpm exec turbo build --filter=@spree/dashboard-starter` |
| Build output directory | `packages/dashboard-starter/dist` |
| Environment variable | `NODE_VERSION` = `24` |

The `wrangler.toml` at the repo root points `wrangler pages deploy` at `packages/dashboard-starter/dist`, and the `public/_redirects` file in both dashboard packages makes client-side routes (`/orders/...`, `/products/...`) resolve to `index.html`.

## Pointing the dashboard at your backend

Set this environment variable in the Pages project (Settings → Variables):

```
VITE_SPREE_API_URL=https://your-backend.example.com
```

Your backend must allow the Pages domain as a CORS origin (the Spree starter configures this via `ALLOWED_CORS_ORIGINS`).

## Local preview

```bash
pnpm install
pnpm exec turbo build --filter=@spree/dashboard-starter
npx wrangler pages deploy packages/dashboard-starter/dist
```

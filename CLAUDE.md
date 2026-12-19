# Boko Reco: AI Recommendations by Boko (LIVE Shopify app)

Multi-tenant Shopify app (Node/Express, ES modules) used by real merchants.
- Host: Replit app **Boko-Reco-Public**, https://boko-reco-public.replit.app
- Shopify app: "AI Recommendations - By Boko" (Boko Digital Solutions partner org)
- Test store: boko-reco-test-store.myshopify.com (password protected; products tagged womens / mens / unisex)
- Staging: branch `development` → boko-reco-staging.replit.app. Live: branch `main`.

## Layout
- `web/server.js`: Express app, OAuth/token store, App Proxy routes, embedded admin dashboard (HTML in a template literal: no backticks or `${}` inside injected HTML/JS).
- `web/recommendations.js`: "You may also like" engine (heuristic score → optional LLM re-rank with a 2.5 s timeout → backfill to `limit`).
- `web/sector/`: business-category playbooks (dormant until a shop picks a Business Category).
- `web/boko-ctl2.js`: `/proxy/ctl` route (App Proxy `/apps/reco/ctl`), `CTL_DEFAULT_ENGINE = 3`, `ctl3GenderPool`, `ctl3Enrich`, `globalThis.__ctl2Pick` for Klaviyo.
- `web/boko-ctl3.js`: Complete the Look v3 stylist engine. It never guesses colour, uses approved colour pairs, allows one statement piece and one metal per look, and applies season and occasion gates. Rules: `docs/boko-ctl3-stylist-rules.md` if present.
- `web/boko-klaviyo*.js`: nightly profile sync, live send-time feed (`/feeds/:shop/ctl-live.json`), Klaviyo impact card.
- `web/boko-impact.js` (AOV card), `web/boko-cr.js` (Conversion Lift / attribution).
- `web/storefront-script.js`: legacy storefront script.
- `extensions/reco-widget/`: theme app extension.
  - Blocks: `complete-the-look.liquid`, `cart_reco.liquid`, `selected-for-you.liquid`, plus legacy `reco.liquid`.
  - Snippet: `snippets/boko-cr-beacon.liquid`.
- `extensions/boko-bundle-disc/`: Shopify Function for the automatic bundle discount (2+ items with the `_boko_reco` line property).

## Hard rules
1. This is LIVE and multi-tenant. Never change behaviour for all merchants without saying so first. Never delete `blocks/reco.liquid` unless it is confirmed unused on every client store.
2. Never write backups, notes, or any non-Liquid file inside `extensions/`. Shopify rejects the deploy. Put backups in `_backups/` (git-ignored).
3. The theme extension is close to Shopify's 100 KB Liquid limit (~101 KB). Keep storefront edits small, and check the size before deploying.
4. Snippets rendered inside `<script>` must start and end with a newline, and use non-trimming `{% render %}`. Shopify's `<!-- BEGIN app snippet -->` comment otherwise comments out the JS.
5. Don't touch `/stats`, `loadStats`, the black bundle bar, or the funnel charts unless explicitly asked.
6. Keep Klaviyo API keys server-side. Never send campaigns or test emails to real customers. Edit the existing Klaviyo blocks; don't create new ones.
7. Secrets live in Replit Secrets and must never be committed. `.env*` is git-ignored.
8. Never use the Replit AI Agent on this repo.

## Before every commit
- `node --check web/<changed>.js` for every changed JS file.
- `cd web && npm test`.
- For Liquid changes: confirm no non-`.liquid` files in `extensions/*/blocks|snippets`, and check the extension size.

## Deploying (the human runs these)
- Server code (`web/**`): push to GitHub `main`. In the Replit Shell, run `git pull origin main`, then click **Republish**.
- Theme blocks, Function, or `shopify.app.toml`: from this folder, run `shopify app deploy`. This releases to every merchant, so confirm first.
- Rollback the CTL engine: set `CTL_DEFAULT_ENGINE = 2` in `web/boko-ctl2.js` and Republish. Test a single request with `&engine=2`.

## Debug
`https://boko-reco-test-store.myshopify.com/apps/reco/ctl?anchor=<productId>&limit=8&debug=1`

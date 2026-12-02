# CLAUDE.md

Multi-branch, local-first POS and inventory app for Bangladeshi retail shops. Full spec: `docs/SPEC.md`. Read it before changing data, sync or screens.

## Stack

- `apps/pwa`: Vue 3 or React PWA, TypeScript, Vite, Tailwind, Dexie (IndexedDB)
- `apps/api`: Cloudflare Workers + Hono, D1 (SQLite), R2 for backups
- `packages/shared`: event types, validation schemas and stock calculation, used by both apps
- Tests: Vitest. Use pnpm workspaces.

## Rules that must never be broken

1. **Events are append-only.** Never update or delete an event row. Fix mistakes with a `correction` event that references the original.
2. **Stock is calculated, never stored as an editable number.** Stock per branch = sum of event quantities for that product and branch. A cached value is allowed only if it can be rebuilt from events.
3. **Every event has:** `id` (UUIDv7, generated on the device), `type`, `branch_id`, `user_id`, `device_id`, `created_at`. Sync is idempotent: the server ignores an `id` it already has.
4. **Prices are negotiated.** A sale line stores the price actually charged (`unit_price`). `list_price` is a hint only. Selling below `min_price` follows the rule in the spec.
5. **Money is integer poisha** (1 ৳ = 100 poisha). Never use floats for money.
6. **Offline first.** Every flow at the counter must work with no network. Never block a sale on a network call.
7. **Event types live only in `packages/shared`.** Device and server import them from there; never redefine them.

## Bangla UI rules

- All labels in Bangla; product names show `name_bn` first.
- Numbers via `Intl.NumberFormat('bn-BD')`; prices with ৳.
- Font: Noto Sans Bengali or Hind Siliguri. Body at least 16 px, price and total 28 px or more.
- Touch targets at least 48 px. Use buttons, not dropdowns, for five options or fewer.
- Barcode input: always focused on the sale screen, `inputmode="none"`. After a scan, focus moves to the price field.

## Working style

- Small pull requests, one flow or one concern each. Include tests for any change to stock, sync or money.
- Before writing Workers, Wrangler or D1 code, use the Cloudflare skills; for library APIs (Hono, Dexie, Vue), check current docs with Context7 rather than memory.
- Never commit secrets. Wrangler secrets and GitHub secrets only.
- Ask before adding a new dependency.

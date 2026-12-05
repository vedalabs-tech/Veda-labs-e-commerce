# Feature Mapping — veda-labs-website (Cloudflare D1) → Veda-labs-e-commerce

Extracted live (read-only) from the production D1 database on 2026-12-05.
Credentials stay in the secret env file — never committed.

## 1. What the old site is

A one-time-priced **digital services marketplace** ("websites, bug fixing, voice, and more"),
built on Cloudflare Workers + D1 (SQLite) + R2 (media) + Firebase (auth) + Razorpay
(payments) + Gemini (AI). Admin account: `ADMIN_EMAIL` from the env file (Sheelu Katiyar).

## 2. Live data inventory (34 tables)

| Table | Rows | Purpose | New-home mapping |
| --- | --- | --- | --- |
| `site_settings` | 25 | hero/section copy ("A website you will be proud to share.", pricing notes, contact copy) | Storefront content settings |
| `settings` (`site`) | 1 | design tokens: ink `#1d1d1f`, paper `#ffffff`, muted `#6e6e73`, line `#d2d2d7`, soft `#f5f5f7`, sale `#b64444` + banner | Storefront theme config |
| `settings` (`papers`) | 1 | Markdown bodies for terms/privacy/refund pages | Superseded by versioned policies (below) |
| `settings` (`schema_rev`) | 1 | `2026-12-03d` schema revision marker | Migration marker |
| `policies` | 3 | **privacy / terms / refund** with `current_version` | → versioned policies (T&C marking, §5) |
| `policy_versions` | 3 | versioned Markdown bodies ("Prices are one-time, in US dollars, for everyone…") | → policy pages + acceptance tracking |
| `acceptances` | 3 | **who accepted which T&C version, when, fingerprint, user agent, services** | → new `policy_acceptances` (§5) |
| `products` | 10 | services catalog: `price` (INR) **+ `price_usd`** (country pricing already!), `kind=service`, `scale` (small/big), `rate` (once/hour), `hours`, `final_usd`, `mrp`, `stock`, `video_key`, `banner_key`, `cod`, `show_from` | → platform products + per-country prices |
| `services` | 7 | marketing price cards: `price_label` ("$199", "$75–150"), `price_min_cents`, `price_max_cents`, `popular`, `tags`, `inr_label` | → service products + range-price UI |
| `categories` | 11 | tree: Web / Care / Edge → Full-stack web, Full-stack with AI, Basic website, Google profile, Bug fixing, Cloudflare Workers; plus E-Commerce stores, Business solutions | → platform taxonomies |
| `ratings` | 2 | product ratings: `stars`, `note`, `email` — **no photo column yet** | → ratings feature + **photo attachments (R2)** (§6) |
| `media` | 21 | R2 object registry (`key`, `mime`) | → R2-backed media library |
| `accounts` | 2 | customers: name, email, **phone**, `password_hash`, `addresses_json`, `photo_key` | → users + addresses; admin user = `ADMIN_EMAIL` |
| `faqs` | 4 | "Is there a monthly fee? No." etc. | → FAQ page |
| `clients` | 1 | showcase ("Vedika AI studio" → vedalabs.online) | → storefront showcase section |
| `messages` | 1 | contact form inbox (`handled` flag) | → admin contact inbox |
| `carts` | 1 | `cart_json` per email | → platform carts/orders |
| `mail_settings` | 1 | from_name = "Veda Labs Superintelligence", owner notify email | → mailer settings |
| `payment_settings` | 1 | Razorpay `mode`, `key_id`, `key_secret` (secrets — env only) | → Razorpay payment provider |
| **empty (16)** | 0 | `broadcasts`, `checkout_intents`, `companies`, `consents`, `discount_codes`, `email_jobs`, `email_log`, `faq` (duplicate of `faqs`), `news`, `orders`, `paper_versions`, `portal_credentials`, `sample_requests`, `seller_payouts`, `seller_products`, `sellers` | see §7 — **not deleted yet** |

## 3. Seller onboarding → admin approval (new requirement)

Old `sellers` schema (empty, never used) already defines the shape:
`name, slug, email, password_hash, description, logo_url, cover_url, status('pending'), commission_rate, delivery_methods_json, policies_json, payout_details_json`.

New flow to implement in the combined platform:

1. Seller registers with **Continue with Google** (Firebase Auth) + profile picture (R2),
   name, phone, email, **legal name**, **country + legal document** (needed to sell digital services).
2. Registration creates a record with `status = pending_review` — **login blocked** with the exact
   message: **"Your account is currently under review."**
3. Request appears as an approval queue item in the admin dashboard (admin = `ADMIN_EMAIL`).
4. Admin approves → seller becomes active; reject → rejected with reason.
5. Sellers keep `commission_rate` and `payout_details` (payout ledger like `seller_payouts`).

## 4. Country pricing + live calculator (new requirement)

Old data already carries INR (`price`) + USD (`price_usd`, `mrp_usd`, `final_usd`). New model:

- Admin can add a pricing **field per country** (any country in the world; ISO country list seeded).
- Setting one country's field value **pre-fills all other countries' fields** (default-carry),
  each still editable per country afterwards.
- **Live calculator**: `rate` (`once` / `hour`) × `hours` × `scale` multiplier, with min–max ranges
  (`price_min_cents`…`price_max_cents` like `bug-large` "$75–150"), recalculated as the customer
  changes inputs — matching the old `products.scale / rate / hours / final_usd` semantics.

## 5. Terms & Conditions — specific marking (per requirement)

The old site's versioned policy system is the model to keep exactly:

- `policies`: `privacy`, `terms`, `refund` — each with `current_version`.
- `policy_versions`: immutable bodies per version.
- `acceptances`: every acceptance stores `email`, `terms_version`, `fingerprint`, `agent`, `services`, timestamp.

Mapping: the T&C checkbox renders **only** from the current `terms` policy version, the exact
`terms_version` accepted is stamped into the acceptance record, and the version is displayed on the
policy page ("Version N, effective <date>"). Do not flatten into static pages.

## 6. Ratings with customer photos (new requirement)

`ratings` gets photo attachments (stored in R2 like `media`, up to N photos per rating),
moderated: photos visible after admin approval. Existing `stars`/`note`/email model is kept.

## 7. Empty tables — deletion report (NOT executed)

16 tables have zero rows. Two cautions before deleting anything from the live D1:

1. The old Workers app still runs on this schema — dropping tables it queries will break the live site.
2. `orders`, `sellers`, `seller_products`, `checkout_intents`, `discount_codes`, `seller_payouts`
   are **core e-commerce structures** the new platform needs conceptually — they are empty only
   because the old site never got real traffic, not because they are junk.

Proposed action: **do not drop anything now.** True junk candidates (`faq` duplicate of `faqs`,
`paper_versions` superseded by `policy_versions`, `portal_credentials`, `broadcasts`, `news`,
`email_jobs`/`email_log` if the mailer moves to the new platform) get dropped only after the new
store is live and the old Workers app is decommissioned — on explicit approval.

## 8. Browser native behaviors (pending)

The requirement is to disable all the native browser behaviors that the old repository disables.
The `veda-labs-website` repository is still not accessible to this session (private, auth denied),
so the exact list is pending. Grant the Mistral AI GitHub App access to `veda-labs-website` and
this section gets filled in from source.

## 9. Design rule

Clean, minimalist **new** storefront design (the linked Spree/Next.js storefront base). The old
site contributes **features and content only** — no design mixing, no visual copying.

## 10. Stack reality (important)

The new platform's backend is Rails (Spree) with Postgres/MySQL — it cannot read the Cloudflare D1
SQLite database directly, and it cannot run on Cloudflare Pages. Therefore:

- D1 data is **migrated** (one-time import) into the new database via the mappings above.
- Firebase Auth → Google sign-in for sellers/customers, bridged to platform sessions.
- R2 (S3-compatible) → media/review-photo storage.
- Razorpay → payment provider, keys from env only.
- `ADMIN_EMAIL` from env is the seeded admin; admin manages pricing, charges, approvals, everything.

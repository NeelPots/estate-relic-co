# Estate & Relic Co. — Build Roadmap

## Phase 1 — Concept Demo (current)
What exists today: a static, fully responsive front-end (`index.html`) showing the shop layout, category
filtering, and a client-side "basket" (stored in the browser only, via `localStorage`). No real inventory,
accounts, payments, or order storage exist yet — everything resets if the browser data is cleared, and
"Checkout" is intentionally a placeholder message rather than a working payment flow. This phase exists to
agree the look, structure and category set before building the real thing.

Also included in Phase 1: an **age-verification gate** on bladed/militaria items (flagged 🔞 on the product
card) that must be confirmed before the item can be added to the basket, plus a plain-English
`delivery-policy.html` page explaining the real-world rule it's modelling — UK law (Criminal Justice Act 1988,
Offensive Weapons Act 2019 and later amendments) requires age verification at the point of sale and a
signature-required delivery for bladed items sold online. This is a UI mockup only in Phase 1 — no real ID
check runs yet. The "Sell to Us" enquiry form is wired to Netlify Forms, so it genuinely delivers submissions
even at this stage.

## Phase 2 — Real Store Foundation
This is where the site becomes a genuine, functioning shop rather than a mockup.

- **Framework**: rebuild on Next.js so the product catalogue can be database-driven instead of hand-edited HTML.
- **Database**: Supabase (Postgres) to store products, categories, orders and customer accounts.
- **Customer accounts**: sign-up/login via Supabase Auth (or Clerk) — email + password or magic link.
  Passwords are hashed and managed entirely by the auth provider; this project never stores or handles raw
  passwords itself.
- **Checkout & payments**: Stripe Checkout or Stripe Payment Element. Card details are entered directly into
  Stripe's own secure form and never touch this site's server — this keeps PCI compliance scope minimal and
  avoids ever storing card numbers.
- **Real age verification**: a genuine ID-check service (e.g. Yoti) wired into checkout for any item flagged
  age-restricted, replacing the Phase 1 checkbox mockup. Yoti (or equivalent) has its own per-check fees, paid
  by the business directly — separate from this project's build cost.
- **Admin account for the owner**: a protected `/admin` area, only reachable by an account explicitly flagged
  as admin (checked on the server, not just hidden in the page). From here the owner can:
  - Add a new item for sale (title, description, price, category, condition notes, photos)
  - Edit or remove existing listings
  - Mark an item as sold, reserved, or back in stock
  - Upload product photos directly (stored via Supabase Storage or Cloudinary)

## Phase 3 — Orders, Shipping & Fulfilment Tracking
Once real sales are happening, this phase covers running them day-to-day.

- **Order pipeline**: every order moves through a visible status — *New → Paid → Packed → Shipped →
  Delivered* — shown in the admin dashboard so the owner always knows what still needs posting.
- **Shipping integration**: Royal Mail Click & Drop (or Evri's API) to generate a postage label and tracking
  number directly from the admin dashboard, without a separate trip to a courier's own website.
- **Automatic stock control**: the moment an item is purchased it's marked sold and removed from the shop
  automatically — prevents the same one-off item being sold twice.
- **Customer-facing tracking**: buyers can log into their account to see order status and tracking number.
- **Notifications**: automatic email (via Resend) — and optionally SMS (via Twilio) — when an order is
  confirmed, packed, and shipped.

## Security, Ongoing (applies from Phase 2 onward)
- HTTPS by default (handled automatically by the hosting provider — Vercel/Netlify).
- Authentication handled entirely by a managed provider (Supabase Auth/Clerk) — no hand-rolled password
  storage anywhere in this project.
- Admin routes protected server-side by role, not just by hiding a link in the UI.
- All payment/card data handled by Stripe — this project's own servers never see or store raw card details.
- Secrets (API keys, database credentials) kept in the hosting provider's environment variables, never
  committed to the code.
- Automatic, regular backups of the product and order database.
- Rate-limiting on login and checkout endpoints to reduce abuse/bot risk.
- Clear privacy policy and GDPR-aware handling of customer names, addresses and order history, including
  the ability to delete a customer's data on request.

## What Phase 2/3 Actually Requires From the Client
Before Phase 2 can start for real, a few business decisions need to be made (not technical ones):
- A Stripe account in the business's name, for taking real payments and receiving payouts.
- A Royal Mail Click & Drop or Evri business account, for the shipping label integration.
- Final decision on the brand name (this demo uses "Estate & Relic Co." as a placeholder).
- Real product photos, once real stock is ready to list.

Phase 2/3 is a proper development project in its own right — priced and scoped separately from the Phase 1
demo, once the above is confirmed.

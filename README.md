# CORVION — Premium Marketplace

A responsive, bilingual (Bangla/English) multi-category shopping storefront for Bangladesh, using a black, white and gold visual theme.

## Current repository files

- `index.html` — storefront UI, category filtering, search, sample products, cart counter and Supabase product loading.
- `config.js` — public frontend configuration placeholders for Supabase.

## Supabase setup (next step)

1. Open `config.js`.
2. Set `SUPABASE_URL` to the Project URL from Supabase Dashboard → Project Settings → API.
3. Set `SUPABASE_ANON_KEY` to the publishable/anon public key from the same page.
4. Do **not** use a `service_role` key, secret key, or database password in browser code.
5. The storefront reads from the existing `public.products` table using a read-only `SELECT`. The table must have a public SELECT policy for products intended to be displayed.

The page recognizes common product fields: `name`, `product_name` or `title`; `category` or `category_name`; `price`; `image_url`; and optional `description`. Adjust field names in the page if the actual table schema differs.

## Deploy with Cloudflare Pages

Connect this GitHub repository to Cloudflare Pages. Use the repository root as the build output directory. No build command is required for this static HTML site.

## Important scope note

This is the storefront foundation. Cart display is currently a browser-side demo; customer accounts, secure order creation, checkout/payment, inventory updates and admin management require additional backend tables, policies and implementation before accepting real orders.

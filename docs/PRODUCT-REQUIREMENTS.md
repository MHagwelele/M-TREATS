# M Treats — Product Requirements

Version 1.0 | 5 December 2026

## Objective and scope
A responsive browser-based shop serving customers and business administrators, initially in Kasama, Zambia (actual service area to be confirmed). Customers browse and order products without needing a native app. Initial categories: cakes, cakes in cups, cupcakes and scones. Categories must be extensible for snacks, meals, drinks and other goods. Do not imply future categories are already stocked.

## Agreed business decisions
| Area | Requirement |
|---|---|
| Branding | Broad, welcoming, configurable identity; client can change logo |
| Pricing | Both fixed prices and custom quotations |
| Payments | Manual submission and staff verification; no automatic gateway in V1 |
| Fulfilment | Customer collection and delivery |
| AI | Inspiration and recommendations, not image generation or autonomous orders |

## Customer experience
- Homepage: configurable branding, banners, featured products, categories and clear calls to action.
- Explore: category filters, search, product cards, availability, fixed prices or request-quote labels; product detail with images, description, available sizes/variants and quantity. Favorites, sharing and ratings are secondary; never fabricate ratings.
- Fixed-price ordering: cart, quantity changes, server-validated totals, fulfilment choice, contact details, review and order submission. Show delivery charge and total before confirmation, or clearly require a quote if fee is unknown.
- Custom requests: occasion, preferences, size, quantity, requested date, optional budget and reference image; staff provide a quote with validity and clear inclusions. Customer accepts before the quote becomes an order. Avoid mixing unapproved quote items into payable fixed-price totals.
- Manual payments: show staff-configured instructions, allow transaction reference/proof where appropriate, show pending verification until staff confirm. Protect proof and payment details from public access. Never ask for PINs or OTPs.
- Fulfilment: collection instructions or delivery address/service area, fees and requested slot; staff confirm availability. Track order and payment separately. Show order history, contact support and status updates. WhatsApp/SMS links may be configured; do not claim messages were sent without integration.
- Accounts: customer sign-in and profile in Phase 3; guest checkout is a proposed option requiring client approval. Provide authorized access to order history and private data.
- AI inspiration: suggest catalogue options using occasion, budget, preferences and quantities. Display estimates explicitly; only verified catalogue prices count toward checkout. Suggest custom quote when appropriate. Never claim allergy safety, stock or delivery availability without verified information. No automatic order placement; user reviews suggestions.

## Administration
Role-protected dashboard with order counts, verified revenue, products, quotations, payments, fulfilment, customers, notifications, activity logs and basic analytics. Manage categories, product images, prices, variants, availability, branding, banners, contact details, business hours, promotions, payment instructions and delivery settings. Staff review quotations, verify/reject payment proof, update fulfilment and record reasons for significant changes. Revenue metrics exclude unverified or cancelled payments. Owner/admin roles and staff permissions are proposed; finalize with client.

## Proposed data model and workflow
Entities: profiles, roles, categories, products, variants, product_images, carts, orders, order_items, quotations, quotation_items, payments, fulfilment, brand_settings, promotions, notifications and audit_events. Use stable IDs, timestamps, foreign keys and immutable order price snapshots. Final schema belongs to Phase 3.
Order states (proposed): submitted → confirmed → preparing → ready for collection / out for delivery → completed; cancelled where allowed. Payment states: unpaid → pending verification → verified or rejected. Quote states: requested → offered → accepted / declined / expired. Enforce valid transitions on server; log privileged actions. Exact cancellation/refund policy needs client approval.

## Quality and safety
Responsive mobile/desktop; accessible forms, loading/empty/error states; secure authentication and RLS; private proof uploads; minimum necessary customer data; rate limiting for public/AI endpoints; server-side validation. Do not use real customer or payment data in fixtures. Avoid claims of delivery times or stock unless configured. PWA installability is a possible enhancement, not required for first storefront preview.

## Client decisions outstanding
Final logo, name/tagline, product photos, stock, prices, contacts, service area, delivery fees, payment accounts, lead times, cancellation/refund policies, staff roles and any guest checkout. Use clearly labeled demo data before these are supplied. Do not publish a production store until confirmed.

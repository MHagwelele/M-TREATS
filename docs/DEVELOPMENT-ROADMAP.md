# Roadmap
0. Planning and references: approved concept, requirements and design tokens (this package).
1. Foundation: scaffold Next.js/TypeScript/Tailwind; responsive customer and admin UI shells, reusable components, theme defaults, navigation, clearly labeled demo fixtures and accessibility checks. No fake backend claims. Acceptance: lint/typecheck/build, responsive checks, visual comparison with references.
2. Supabase foundation: migrations, Google Auth, roles/MFA, RLS/storage policies, settings, security tests. Acceptance: customers cannot read each other's orders or write admin data.
3. Product/admin management: dynamic categories, image uploads, product variants, availability, branding preview/publish/restore, live catalogue. Acceptance: owner changes appear in storefront without redeployment.
4. Orders and manual payments: cart, quotes, dates, fulfilment, payment verification and order history. Acceptance: end-to-end test of fixed and custom orders; duplicates and invalid price changes rejected.
5. AI: grounded recommendations, vision-assisted product metadata, external inspiration fallback, quotas and errors. Acceptance: no invented catalogue data and real provider tests when configured.
6. PWA and messaging: cache public catalogue, drafts, push, SMS queue, WhatsApp/SMS links. Acceptance: offline drafts distinguish unsent from submitted; provider delivery verified or explicitly pending.
7. QA and launch: mobile/desktop, security, accessibility, performance, backup, commercial hosting, domain and owner handover. Acceptance: launch checklist and verified production integrations.

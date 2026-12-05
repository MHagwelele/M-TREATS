# M Treats — Development Plan

Version 1.0 | 5 December 2026 | Proposed implementation roadmap

## Approach
Use GitHub Codespaces and Codex for incremental delivery. Proposed stack: Next.js, TypeScript, Tailwind CSS, Supabase, Gemini and Vercel. Start with a functional preview using isolated demo data, then add production integrations. Phase completion depends on evidence rather than a fixed schedule.

## Phase 1 — Foundation and UI
- Inspect existing repository and visual references; scaffold compatible Next.js application only if needed. Configure TypeScript, styling, lint and build scripts.
- Implement shared brand tokens, reusable components, responsive navigation, homepage, category browsing, product cards and product detail preview. Provide honest placeholders for later features; mark demo products.
- Include accessible loading, empty and error states where applicable. Add README setup and preview instructions.
- Exit: app starts locally, homepage/catalogue render at mobile and desktop sizes, navigation works for implemented routes, brand matches available references, lint/typecheck/build pass. No production credentials required.

## Phase 2 — Commerce flows
- Implement fixed-price cart, variant selection, quantity changes, quotation request, checkout review and fulfilment selection using a replaceable local/demo data layer.
- Keep quotation totals separate from payable cart; test rounding, unavailable products and form validation. Demo orders must not appear as real orders.
- Exit: fixed-price and custom request flows are testable end-to-end in preview; totals and validation tests pass; no fake payment success.

## Phase 3 — Backend and administration
- Design and migrate Supabase schema; authentication, role-based permissions, RLS and storage policies. Replace demo repositories with real data access for supported flows. Add server-side price validation and order creation.
- Build admin dashboard, product/category management, quotation workflow, branding CMS (including logo replacement), order/customer views and activity audit. Add secure account/order history. Document environment setup and seed process.
- Exit: persistence verified, customer isolation and admin access tested, product and branding changes reflected in storefront, quotation acceptance and order snapshots verified. Unconfigured integrations fail clearly. No production secrets committed.

## Phase 4 — Manual payment and fulfilment
- Implement configurable payment instructions, private proof/reference submission, admin verification and independent payment status. Implement pickup/delivery settings, service-area and fee rules, order status tracking and configured notifications.
- Exit: pending proof never auto-verifies, staff can verify/reject, unauthorized access blocked, fulfilment and pricing rules tested, customer status reflects real records. Client confirms payment and fulfilment rules.

## Phase 5 — AI inspiration
- Add server-side Gemini integration with structured recommendations grounded in active products, budget and occasion; fallback when unavailable. Rate-limit, validate outputs and avoid unnecessary personal data.
- Show estimates, explain limitations and route suggestions to user-reviewed cart or quotation request. No image generation or autonomous purchase.
- Exit: valid recommendations and fallback tested, no invented verified price/availability, API key absent from client, live test recorded if credentials exist.

## Phase 6 — Testing and launch
- End-to-end customer/admin tests, authorization review, upload safety, mobile/desktop accessibility and performance checks, backups and migration rehearsal. Confirm final product data, client policies, branding, domain, support contacts and hosting configuration. Consider PWA installability if approved.
- Deploy preview first; production only after client authorization. Document operations, rollback and handover.
- Exit: release checklist signed off, no critical defects, real orders and manual verification tested in an authorized environment, client approves launch.

## Working rules
Each phase starts with repository inspection and ends with a change report and evidence of lint, typecheck, tests and build. Commit coherent changes only when authorized; do not overwrite unrelated work. Record assumptions and blockers. Keep secrets in environment variables and use demo data until client configuration is supplied.

## Immediate next action
Upload these files to the repository root and `docs/`, place approved visual assets in `references/`, then give Codex a Phase 1-only prompt referencing `AGENTS.md`. Preview on phone and desktop before Phase 2.

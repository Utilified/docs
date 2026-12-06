# Documentation project instructions

## About this project

- This is the published documentation site for the **Utilified Utility Management System (UMS)**, plus a guide for retailers using the **Energy Marketplace (EMP)**, built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter. Configuration lives in `docs.json` — every page must be referenced there to appear in the navigation.
- Scope is **UMS, plus a guide for EMP retailers**. For EMP (`emp-web`), document only the retailer-facing side (`src/app/(retailer)/`, `src/app/(auth)/`, `src/components/retailer/`). Never document broker workflows (`src/app/(broker)/`): broker-side EMP is internal and stays undocumented. The white-label portal (`ums-portal`) end-user docs are deferred; only UMS-side portal configuration (Portal & Domain, SSO under Settings) is documented here.
- The product source lives in `ums-web/` in the `Utilified/utilified-platform` monorepo, which checks this repo out as its `platform-docs` submodule (`src/app/(main)/` route groups, `src/config/navigationRegistry.tsx`). The EMP retailer source is in `emp-web/` (`src/config/navigation.ts` for the retailer sidebar). Verify feature names and UI labels against the app before documenting them. Many EMP components branch on `recording` (a broker recording an offer on a parallel run): document only the retailer branch.

## Terminology

- Use **Australian English**: "Organisation" (never "Organization"), "Optimise", "Centre". The product UI uses AU spelling — match it.
- **UMS** — Utility Management System (the product). **UtiliRead** — the OCR/vision invoice extraction feature (note the capital R).
- **NMI** — National Meter Identifier (electricity). **MIRN** — Meter Installation Reference Number (gas). **ABN/ACN** — Australian Business/Company Number.
- Entity vocabulary (do not invent synonyms): **Account** (business entity) → **Site** (physical location) → **Connection** (meter point) → **Meter → Register → Reads**. **Agreement** (energy contract), **Retail Account** (retailer's account reference), **Tariff** (rate structure), **Invoice**, **Brokerage**.
- "Connection" ≠ "Site" ≠ "Account" — keep the hierarchy precise. See `getting-started/key-concepts.mdx`.

## Style preferences

- Use active voice and second person ("you").
- Keep sentences concise — one idea per sentence.
- Use sentence case for headings.
- Bold for UI elements: Click **Settings**.
- Code formatting for file names, commands, paths, field names, and identifiers (NMI, ABN).
- Use `<Steps>` for sequential walkthroughs, `<Frame>` to wrap screenshots, `<Note>/<Tip>/<Warning>/<Info>` for asides, `<Tabs>` to mirror tabbed UIs, `<Update>` for changelog entries.

## Content boundaries

- Document **user-facing UMS features** and **retailer-facing EMP features** only. Do not document internal admin tooling, backend implementation, Celery queues, API internals, or developer setup.
- Permission/feature-flag-gated modules (e.g. ESG): document them, but state plainly that the section only appears when enabled for the organisation.
- Document EMP for retailers only (the `emp/` pages); no broker workflows. Defer white-label portal end-user workflows; do cover the UMS-side configuration an operator performs.
- Tax wording on EMP pages: the product is moving to per-country tax names. Write "ex GST" or "inc GST" only where the UI literally shows it for Australian tenders, and phrase it generally otherwise ("ex tax, shown as ex GST for Australian tenders").
- Verify against `ums-web` source before stating column names, field labels, or workflow steps — don't guess.

## Structure

- The `docs.json` navigation mirrors the UMS app sidebar's groups: Home and inbox, Portfolio, Operations, Commercial, Billing, Insights, then Settings and tools. Put a page in the group where its screen lives in the app. Guides go in that group's guides sub-group. EMP retailer pages live in `emp/` and go in the **EMP for retailers** group, before What's new.
- Keep `navigation.groups` at the top level of `docs.json`: don't move to `tabs`. `ums-web/scripts/sync-docs-pages.mjs` in the platform repo walks `navigation.pages`/`groups` only and would find no pages.
- Removing or renaming a page needs an entry in `docs.json` `redirects`, and every inbound link updated. `mint broken-links` must pass.
- Preview locally with `mint dev` (serves http://localhost:3000; install the CLI with `npm i -g mint`), and run `mint broken-links` before pushing.
- Module pages follow this order: where to find it (sidebar group › item › tab), what it's for, tabs and views (a table), actions, statuses, related guides.
- Every module page and guide lists the app routes it documents in frontmatter, for example `ums_routes: ["/connections", "/connections/[id]"]`. Mintlify ignores the key. Drift checks use it to find the page to update when those routes change. EMP pages use `emp_routes` (emp-web routes) instead, so the UMS drift check doesn't read them.
- Name buttons by their label, such as **New Connection**. Don't write "+".

## Screenshots

- Capture screenshots only from the local seeded stack (`dev:local` with demo data), never from production. Production holds customer data.
- When the UI a screenshot shows has changed and you can't recapture it, add `{/* screenshot-stale */}` above its `<Frame>` rather than leaving it unmarked.

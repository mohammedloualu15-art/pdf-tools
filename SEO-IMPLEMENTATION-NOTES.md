# PDF Craft SEO implementation notes

## Changes in this build
- Reworked the localized home page around a clear H1, search, popular tools, category filters, workflow discovery, learning guides, and trust links.
- Added a Learning Center and four original practical guides.
- Added guide URLs to the generated sitemap.
- Guide pages include canonical metadata, descriptive titles, breadcrumbs, and contextual links to the relevant working tool.
- Search and category filtering use the configured tool catalogue; no fictitious tools or URLs are generated.

## Before publishing
1. Run `npm install` and `npm run build` in the project environment.
2. Verify each generated `/en/tools/<slug>/` route and each guide route.
3. Check that every tool description accurately reflects its actual behavior and file-processing location.
4. Verify privacy, terms, contact details, and file-retention statements against the deployed implementation.
5. Connect Google Search Console, submit `/sitemap.xml`, and inspect canonical/indexing reports.
6. Add further languages only after each language has complete, reviewed, genuinely localized content and correct hreflang/canonical handling.

## Editorial policy
Do not publish automatically generated near-duplicate pages for keyword variants. Each new guide should answer a distinct user question, include practical steps and limitations, and link to a relevant working tool.

## Phase 2 — individual tool-page SEO (December 2026)

- Rewrote the English content for all 25 currently published tools in `src/config/tool-content/en.ts`.
- Each published tool now has an intent-specific title, meta description, keyword set, concise explanation, three usage steps, two practical use cases, and three FAQs.
- Content distinguishes similar tasks (for example split vs extract, crop vs redaction, visual signature vs certificate-based digital signature, and metadata removal vs content redaction).
- Removed blanket SEO keyword claims such as `private`, `secure`, `no registration`, and `browser-based` from the tool metadata generator because those claims should only be used when product behavior has been verified.
- Existing related-tool navigation and FAQ/how-to structured-data generation are retained.
- The published tool set remains exactly 25; no additional locales were enabled.

### Validation status

- Static consistency check: 25 unique content entries; exact match with the 25 IDs in the published `KEEP` set; all entries include how-to, use-case and FAQ sections.
- Production build and automated tests were not run because dependencies (`node_modules`) are not installed in this environment. Run `npm install`, `npm run lint`, `npm test`, and `npm run build` before deployment.
- Review each tool's actual UI against its copy before publishing, particularly options and behavior that can vary by implementation.

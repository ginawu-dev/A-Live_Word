# A-Live Word Website Development and Deployment Report

Date: 2026-11-29

## Delivery

- Local website directory: `/Users/gina/Projects/A-Live_Word_Website/`
- GitHub repository: `https://github.com/ginawu-dev/A-Live_Word`
- Commit: `fed70ea` — `Build official multilingual A-Live Word website`
- Push: completed to `origin/main`
- Expected public URL: `https://ginawu-dev.github.io/A-Live_Word/`
- Current deployment status: BLOCKED — GitHub Pages is not enabled for the repository.

## URLs after Pages is enabled

- Landing page: `https://ginawu-dev.github.io/A-Live_Word/`
- Privacy: `https://ginawu-dev.github.io/A-Live_Word/privacy.html`
- Support: `https://ginawu-dev.github.io/A-Live_Word/support.html`
- FAQ: `https://ginawu-dev.github.io/A-Live_Word/faq.html`

## Implemented

- 8 localized static page sets: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, and Italian.
- Localized landing, support, FAQ, and privacy pages with correct `lang`, canonical, hreflang, Open Graph, and Twitter metadata.
- Language selector with subpath-safe navigation and no flags in the website UI.
- Responsive desktop, tablet, and mobile CSS with keyboard focus states and reduced-motion support.
- Sitemap, robots.txt, 404 page, `.nojekyll`, and SoftwareApplication structured data.
- Coming Soon App Store messaging; no invented App Store URL or identifier.
- Contact address consistently set to `ginawuwriter@outlook.com`.
- Supplied icon, promotional artwork, and two supplied iPhone screenshots.

## Asset note

The supplied promotional artwork was preserved without alteration. The approved artwork contains an embedded row of national flags. No flags were added to the website language selector or other interface. If the product owner requires the promotional artwork to contain no flags, a replacement approved asset is needed; the current asset was not silently edited.

## Privacy findings

Read-only inspection of the iOS implementation found local `UserDefaults` storage for learning progress, mastery, session history, preferences, background preferences, and display language. No network requests, CloudKit/iCloud synchronization, account registration, analytics SDK, advertising SDK, tracking code, or payment service were found in the inspected project. The website adds no analytics, advertising, cookies, accounts, or contact form.

## Verification

- 33 HTML files generated: 32 public localized pages plus 404.
- Local-link check: PASS.
- Asset/subpath check: PASS.
- Representative local HTTP smoke test: PASS for landing, privacy, support, FAQ, localized pages, sitemap, and robots.txt.
- Repository contains only website files and supplied marketing assets; no iOS source or vocabulary database was added.
- Expected public URL currently returns HTTP 404 because Pages is not enabled.

## Remaining manual action

In GitHub repository settings, open **Pages**, set **Build and deployment** to **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save. After GitHub publishes the branch, verify the four English URLs and representative localized URLs publicly. No repository or application code change is required for this setting.

The iOS application project and unrelated repositories were not modified.

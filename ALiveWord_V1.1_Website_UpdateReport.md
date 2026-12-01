# A-Live Word v1.1 Website Update Report

Date: 1 December 2026

## Deployment

- Repository: `https://github.com/ginawu-dev/A-Live_Word`
- Website: `https://ginawu-dev.github.io/A-Live_Word/`
- Implementation commit: `ac17821` (`Update A-Live Word website with App Store download and lifetime Pro`)
- Public deployment: verified from served pages after the push
- GitHub Pages REST endpoint: returned HTTP 404 in this environment; live URL checks are the deployment evidence

## Changes

- Replaced all eight homepage pre-launch placeholders with working App Store download links to `https://apps.apple.com/au/app/a-live-word/id6835023273`.
- Updated the free-learning message to explain that vocabulary and core learning remain free, ads may appear outside active learning in version 1.1, and gameplay remains ad-free.
- Added localized A-Live Word Pro sections describing lifetime ad removal, the one-time purchase, restore behavior, and region-based pricing without hardcoding a price.
- Replaced the English and localized FAQ content with current availability, advertising, Pro, restore, offline-learning, and download information.
- Expanded Support content with purchase, restore, entitlement, advertising/privacy-choice, download, and translation-reporting guidance.
- Replaced the previous privacy disclosures that said the app had no advertising SDK or payment service. The updated policy describes AdMob, UMP consent/privacy choices, StoreKit 2 entitlement behavior, local learning data, offline limitations, and official Google and Apple privacy links.
- Updated the SoftwareApplication structured data with the official App Store URL, download URL, free download offer, and version 1.0 product metadata without publishing a Pro price.
- Preserved canonical URLs, hreflang paths, responsive design, supplied promotional assets, language navigation, robots.txt, sitemap structure, and app-ads.txt.

## Languages and pages

Regenerated the English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, and Italian homepage, FAQ, Privacy, and Support pages. The generated site contains 33 HTML files including the 404 page.

## Evidence from the iOS implementation

Read-only inspection of the app source confirmed:

- `Word Drop/Advertising.swift` imports Google Mobile Ads and User Messaging Platform.
- Ads are allowed only when consent is ready, the user is not in an active learning session, and the user is not Pro-entitled.
- `Word Drop/StoreKitManager.swift` uses StoreKit 2, the non-consumable product `com.gina.wordbubbles.removeads`, verified entitlement state, and purchase restoration through `AppStore.sync()`.
- Learning progress and entitlement caching use local `UserDefaults`; no account or cloud synchronization was added to the website disclosures.

## Validation

- Generator syntax check: PASS.
- Local generated HTML validation: PASS.
- 33 HTML files generated; 32 localized public pages plus 404.
- Local relative-link and asset check: PASS; no broken local links found.
- Pre-launch phrase search across generated HTML: PASS; no `Coming Soon`, outdated initial-release, or old no-advertising/payment claims remain.
- Official App Store URL present in all eight localized homepages: PASS.
- Public English homepage, Privacy, FAQ, and Support: HTTP 200.
- All 32 localized public page URLs: HTTP 200.
- App Store URL: HTTP 200.
- Developer `app-ads.txt`: HTTP 200 and exact record present:

  `google.com, pub-3728287444345690, DIRECT, f08c47fec0942fa0`

- Existing developer-level `app-ads.txt` repository was not modified.
- Existing promotional assets were preserved without alteration.
- No iOS project, Swift source, vocabulary, StoreKit configuration, or unrelated repository was modified.

## Limitations

The public GitHub Pages API query returned HTTP 404, so the deployment state was not obtained from that API. The published HTML itself was fetched successfully from every required localized route and returned HTTP 200. Browser visual testing was not performed in this environment; responsive behavior was checked through the existing CSS and unchanged page structure.

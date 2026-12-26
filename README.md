# Hourvia website v0.1 — approved landing and updated legal/support pages

English (US). Positioning: Hourvia: Shift & Tip Tracker. The approved landing page, artwork and corrected screenshot aspect ratios are unchanged; internal navigation now works from a local copy as well as the deployed site.

## Contents and public URLs

| File | Public URL |
| --- | --- |
| index.html | https://hourvia-app.github.io/index.html |
| privacy-policy.html | https://hourvia-app.github.io/privacy-policy.html |
| terms-of-use.html | https://hourvia-app.github.io/terms-of-use.html |
| support.html | https://hourvia-app.github.io/support.html |

The three supplementary pages share assets/hourvia-v1/legal.css and the landing page's existing fonts, app icon and design language. Privacy and Terms are updated December 26, 2026. Support provides direct email and self-service FAQs without a form or account.

## Deploy to existing GitHub Pages
1. Extract the ZIP and open index.html locally. Review each linked page on desktop and mobile.
2. Copy the four HTML files and assets/hourvia-v1/ into the existing Pages publishing root. Keep repository configuration and unrelated files. Preserve existing legacy legal/support URLs if older app releases or store listings still reference them.
3. Publish through the existing GitHub Pages workflow. Verify every public URL returns HTTP 200 without authentication and that in-app Settings, App Store Connect and Google Play Console link to the live appropriate URLs. The new site's three supplementary URLs returned HTTP 404 before this update; this package has not been deployed.
4. Keep the Apple Standard EULA link in the App Store description if applicable. Confirm the developer/contact email (xassets.info@gmail.com, retained from the old legal pages), app store IDs and current live offerings.

## Owner review before publication

Content follows the frozen English ASO metadata and supplied Final Product Review for Hourvia 1.3.2. It is a proposed policy and terms update, not a legal opinion or verification of the signed binaries. Confirm privacy disclosures against both actual release builds: bundled SDKs, network activity, permissions, platform diagnostics, purchase processing, device backups, privacy manifests, App Store privacy labels, and Google Play Data safety. The no-third-party-advertising/analytics SDK statement is retained from the prior Privacy Policy; it must be verified on actual release builds. Confirm the support retention practice and jurisdiction-specific rights/terms. Update the policy date if published later and any statement if real behavior differs.

Free: 15 non-voided work records, one non-archived workplace, CSV and compatible backup/restore. Pro: unlimited work records/workplaces and PDF reports. One active shift at a time. No hard-coded prices. Actual marketplace offers control; existing subscriptions and one-time purchases are distinguished. Quick Tracking availability is qualified. No bank integration, payroll processing, tax calculation, automatic payment, cloud sync, or promises to restore incompatible legacy backups. Work records are designed to remain local. Historical void/archive behavior is distinct from physical deletion.

Landing screenshots are original December 26, 2026 native iOS Debug captures with synthetic data, not signed Release capture evidence. Hero is the AI-generated editorial photo for the ASO redesign. Inter fonts are redistributed with included SIL Open Font License. App icon and store badge markup are reused from the previous Hourvia landing.

## QA scope
Static validation of all four HTML pages, internal relative routes, file and anchor references, and the ZIP structure. Landing image assets retained byte-for-byte. Browser rendering of the new pages and live deployment must be verified separately.

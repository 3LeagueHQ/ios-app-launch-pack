---
name: App Store review pre-check
description: Use before an App Store or TestFlight external submission to pre-check the app against the App Review Guidelines: privacy nutrition labels, the privacy manifest and required-reason APIs, account deletion, metadata accuracy, in-app purchase rules, and common rejection traps.
---

# App Store review pre-check

Run this before anyone clicks Submit for Review. Get the owner's explicit yes before you change App Store Connect metadata, privacy answers, or reviewer notes, and before you upload a build. Guidelines last checked: Apple's page dated October 16, 2026.

## Completeness and metadata (2.1, 2.3)

- [ ] The build is a finished candidate: no placeholder text, no empty support or marketing URLs, no obvious crashes. Test on a real device, not only the simulator (2.1(a)).
- [ ] If the app has a login, provide a non-expiring demo account in App Review Information, and make sure the backend is up. A demo mode needs Apple's prior approval (2.1(a)).
- [ ] In-app purchases that reviewers must see are visible, complete, and working. If a configured product cannot be reviewed in the app, explain why in the review notes (2.1(b)).
- [ ] Notes for Review describe new features and how to reach them with specificity. Generic notes can be rejected (2.3.1(a)).
- [ ] The name, subtitle, description, screenshots, previews, and privacy answers match what the app actually does (2.3). Screenshots show the app in use, not only a logo or splash (2.3.3).
- [ ] Featured IAP items, levels, or subscriptions are clearly marked as requiring purchase (2.3.2).
- [ ] What's New lists significant changes. Generic text is only appropriate for simple bug, security, or performance fixes (2.3.12).
- [ ] Metadata does not include prices, trademark stuffing, competitor names, or claims you cannot verify (2.3.7).

## Privacy

- [ ] A privacy policy URL is in App Store Connect and easy to open inside the app (5.1.1(i)). It states what is collected, how it is used, who it is shared with, retention and deletion, and how to withdraw consent.
- [ ] Privacy Nutrition Labels in App Store Connect cover data you collect and data collected by third-party SDKs you ship. Update the answers when practices change; you can edit them without a new app version.
- [ ] `PrivacyInfo.xcprivacy` is in the app bundle. Declare collected data types and, for each required-reason API you (or a linked SDK) use, an approved reason. Starting May 1, 2024, App Store Connect rejects uploads that use required-reason APIs without those reasons. Categories include UserDefaults, disk space, file timestamp, system boot time, and active keyboards. Use only reasons that match actual use. Third-party SDKs need their own manifests; your app manifest does not cover their code.
- [ ] If the app creates accounts, people can start a permanent account deletion from inside the app (5.1.1(v)). Temporary deactivation alone is not enough. The flow is easy to find, explains billing if subscriptions exist, and explains any data you are legally required to keep. Everyone can use it, not only people in some regions. A website step is allowed if the in-app path links directly to that page.
- [ ] Purpose strings exist for every permission you request. Features still work, with a reduced path, when a permission is denied (5.1.1(ii–iv)).
- [ ] If you track for advertising, the App Tracking Transparency prompt is implemented correctly. Fingerprinting is not allowed even if tracking permission is granted.

## In-app purchases and login (3.1, 4.8)

- [ ] Digital features and content unlock only through in-app purchase, with a working restore mechanism (3.1.1). See the StoreKit 2 skill.
- [ ] Subscription paywalls state what you get, for how long, and the renewal price before purchase (3.1.2(c)).
- [ ] If a third-party or social login is used for the primary account, also offer an equivalent login that limits collection to name and email, can hide the email address, and does not collect in-app interactions for advertising without consent (4.8). Sign in with Apple meets those conditions. 4.8 does not require a second login when you only use your own account system.

## Common rejection traps

- Crashes, incomplete flows, or a review account that does not work (2.1)
- Screenshots or copy that oversell or show features the build does not include (2.3)
- Missing restore, missing subscription disclosures, or a hidden paywall product (3.1)
- Minimum functionality: a thin website wrapper or a very small feature set with no lasting value (4.2)
- Requiring an account when the app has no significant account features (5.1.1(v))
- Inaccurate privacy labels, a missing privacy manifest, or required-reason APIs with no approved reason
- An account-creating app with no in-app deletion path

Do not submit until every applicable box is checked or the owner has accepted a documented risk.

## Sources

- App Review Guidelines (dated October 16, 2026): https://developer.apple.com/app-store/review/guidelines/
- Account deletion 5.1.1(v): https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion/
- App privacy details (nutrition labels): https://developer.apple.com/app-store/app-privacy-details/
- Manage app privacy: https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy/
- Privacy manifest files: https://developer.apple.com/documentation/bundleresources/privacy-manifest-files
- Required-reason APIs: https://developer.apple.com/documentation/bundleresources/describing-use-of-required-reason-api
- TN3183: https://developer.apple.com/documentation/technotes/tn3183-adding-required-reason-api-entries-to-your-privacy-manifest

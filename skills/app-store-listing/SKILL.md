---
name: App Store listing
description: Use when writing or updating an App Store product page: app name, subtitle, keywords, description, promotional text, What's New, and screenshot sizes. Apply current character and byte limits and a keyword strategy that will not get the listing rejected.
---

# App Store listing

Write metadata that is accurate, specific, and easy to scan. Get the owner's explicit yes before saving live App Store Connect fields. Recheck the cited help pages before a submission; sizes and limits change with new devices.

## Field limits

From App Store Connect help (app information and platform version information):

| Field | Limit | Notes |
| --- | --- | --- |
| Name | 2 to 30 characters | Shown on the product page and at install. Editable until first submission; later, when a new version allows editing. |
| Subtitle | 30 characters | Appears under the name. Indexed for search. |
| Keywords | 100 bytes | Required. Each keyword must be more than two characters. Apple's marketing pages also say "100 characters"; the Connect help cap is 100 bytes. Use 100 bytes as the limit that blocks a save. Accented letters and emoji cost more than one byte. |
| Promotional text | 170 characters | Appears above the description. Editable without a new submission. Not used for search ranking. |
| Description | 4,000 characters | Required. Plain text only; line breaks allowed, HTML is not. The first lines show before "Read More." |
| What's New in this Version | 4,000 characters | Required on every version after the first. Guideline 2.3.12: list significant changes with specificity. |
| Review notes | 4,000 bytes | Not customer-visible. `UNVERIFIED` as a character count; the official unit is bytes. |
| Support URL | Required | Must lead to real contact information. |
| Marketing URL | Optional | Full URL, including the protocol. |
| Copyright | Required | Year plus rights holder; the copyright symbol is added for you. |

## Keyword strategy

- Separate terms with commas and no spaces around the commas. Spaces are allowed inside a multi-word phrase (`Real Estate`).
- Do not repeat words already in the app name, subtitle, or company name. Those are already indexed.
- Skip plurals of a word you already included, category names, the word "app," filler words, and special characters unless they are part of the brand.
- Do not use competitor app names, trademarked terms you do not have the right to use, celebrity names, irrelevant terms, or offensive terms. Guideline 2.3.7 flags metadata stuffing; Apple may edit keywords.
- Prefer specific feature words a customer would type over a very popular generic word you will not rank for.

## Screenshots and previews

You must include at least one screenshot, and you may upload up to 10 per device size, as JPEG, JPG, or PNG, with no alpha channel or transparency.

Required to submit (current screenshot specifications):

- iPhone: at least one screenshot for iPhone with Dynamic Island (medium display): 1179 x 2556 or 1206 x 2622 pixels (portrait), or the swapped landscape sizes.
- iPad, if the app supports iPadOS: at least one screenshot for the 13-inch iPad display. Recheck the specifications page for the accepted 13-inch pixel sizes before exporting.

If you only supply the highest required size, App Store Connect can scale down to smaller iPhone sizes. Supply native screenshots when the UI differs.

Other accepted iPhone sizes (optional unless you want a non-scaled asset):

- Dynamic Island, large display: 1260 x 2736, 1290 x 2796, or 1320 x 2868 (portrait)
- Face ID, large display: 1284 x 2778 or 1242 x 2688
- Face ID, medium display: 1170 x 2532, 1125 x 2436, or 1080 x 2340
- Home Button, large: 1242 x 2208; medium / SE class: 750 x 1334

iPhone Duo (from the same specifications page):

- Outer display: 1398 x 2034 (portrait) or 2034 x 1398 (landscape)
- Inner display: 2007 x 2853 (portrait) or 2853 x 2007 (landscape)
- Apple's October 5, 2026 news post says that starting April 2027, any apps or games submitted will need iPhone Duo screenshots. The specifications page says this requirement applies to apps using the iOS 27.1 SDK or later. If you will submit on or after that date, plan to include both displays. Until April 2027 they remain optional and, if uploaded, can show a "made for iPhone Duo" badge. Recheck both sources before you treat the requirement as started.

Guideline 2.3.3 and Apple's screenshot reference: more than half of the screenshots for each device size must show the app in use, not only title art, a login wall, or a splash. Overlays and marketing frames are allowed if they do not hide or misrepresent the UI. Update screenshots when the UI changes. You may add up to three app previews per localization, per device size.

## Copy quality

- Name: memorable, easy to spell, not generic, not a copy of another app.
- Subtitle: the value of the app, not "the best app."
- Description: lead with what the app does. Do not put prices in the description (they vary by storefront). Do not stuff keywords.
- Promotional text: timely news, not a second keyword list.

## Sources

- App information (name, subtitle): https://developer.apple.com/help/app-store-connect/reference/app-information/app-information/
- Platform version information (promo, description, keywords in bytes, What's New, review notes): https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/
- Creating your product page: https://developer.apple.com/app-store/product-page/
- App Store search (keyword practice; "100 characters" wording): https://developer.apple.com/app-store/search/
- Screenshot specifications: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/
- App preview specifications: https://developer.apple.com/help/app-store-connect/reference/app-information/app-preview-specifications/
- Guideline 2.3.3: https://developer.apple.com/help/app-review/guideline-reference/2-3-3-screenshots/
- iPhone Duo product-page news (October 5, 2026): https://developer.apple.com/news/?id=kkphp5qo
- App Review Guidelines 2.3.7 and 2.3.12: https://developer.apple.com/app-store/review/guidelines/

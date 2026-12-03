---
name: StoreKit 2 purchases
description: Use when adding, testing, or fixing StoreKit 2 in-app purchases or auto-renewable subscriptions, including product loading, purchase, Transaction.updates, restore, refunds, and StoreKit Testing configuration.
---

# StoreKit 2 purchases

Implement purchases with StoreKit 2, not the deprecated observer-only flow as the primary path. Get the owner's explicit yes before creating or changing products in App Store Connect, turning on Family Sharing, or charging a real Apple ID.

## Product setup

1. Choose the right type: consumable, non-consumable, auto-renewable subscription, or non-renewing subscription. Family Sharing applies only to auto-renewable subscriptions and non-consumables.
2. Create products in App Store Connect, or start with a local StoreKit configuration file if products are not live yet. Keep product IDs stable; treat them as public API.
3. For auto-renewable subscriptions, put related plans in one subscription group so a customer cannot be subscribed to overlapping variants by accident (Guideline 3.1.2(b)). The subscription period must be at least seven days (Guideline 3.1.2(a)).
4. Family Sharing: once you turn it on for an in-app purchase in App Store Connect, you cannot turn it off. Confirm that sentence against the current help page, then get the owner's yes before clicking Turn On. If you cannot confirm it, mark the claim `UNVERIFIED` and stop.

## Runtime flow

5. At app launch, start a `Transaction.updates` listener and keep it running for the life of the process. For each update, verify the transaction, grant or revoke access, then call `finish()` on verified transactions. If `revocationDate` is set, remove the entitlement (unless another current entitlement still covers it).
6. Load products with `Product.products(for:)`. Show the App Store price and locale from the `Product`, never a hard-coded price string.
7. Purchase with `Product.purchase()`. Handle `.success`, `.userCancelled`, and `.pending`. On success, verify, grant, and `finish()`.
8. On launch and after purchase, derive entitlements from `Transaction.currentEntitlements` (active non-consumables and subscriptions). Do not treat a finished consumable as a current entitlement.
9. Restore: Guideline 3.1.1 requires a restore mechanism for restorable purchases. Offer a visible Restore control (or an equivalent Apple ID sign-in that refreshes entitlements) and implement it with `Transaction.currentEntitlements` (and `Transaction.updates`). A control that does nothing will fail review.
10. Refunds: support a system refund request with `Transaction.beginRefundRequest` (or the current StoreKit refund API) from an appropriate account or purchase-history screen. Handle the revoked transaction when it later arrives in `updates`.
11. Before the subscribe button, describe what the customer gets, the duration, the price, and that the subscription renews until canceled (Guideline 3.1.2(c) and Schedule 2 of the Apple Developer Program License Agreement). Provide a way to manage or cancel in Settings (link to the system subscription management page).

## Testing

12. Add a `.storekit` configuration file (File > New > File from Template, then StoreKit Configuration File). Use a local file to invent products, or a synced file (Xcode 14+) to pull existing App Store Connect products. Enable it in the scheme: Run > Options > StoreKit Configuration.
13. Use the Xcode transaction manager to test purchase, renew, expire, refund, and failed purchase. Local receipts are not valid in production. Disable the configuration file (set it to None) before sandbox or production testing.
14. Then test in the App Store sandbox with a Sandbox Apple ID. Confirm restore, Family Sharing (if enabled), upgrades and downgrades, and expired-subscription paywall behavior.
15. Never test with the owner's personal paid Apple ID.

## Guardrails

- Digital features and content must use in-app purchase, not license keys, QR codes, or a side payment flow (Guideline 3.1.1). United States storefront linking rules under 3.1.1(a) are an exception: do not rely on them unless the owner has chosen that path and you have re-read the current guideline.
- Purchased credits or in-game currency may not expire (Guideline 3.1.1).
- Get the owner's yes before any App Store Connect product change. Recheck Family Sharing: it cannot be turned off after it is on (https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/turn-on-family-sharing-for-in-app-purchases/).

## Sources

- `Transaction.updates`: https://developer.apple.com/documentation/storekit/transaction/updates
- `Transaction.currentEntitlements`: https://developer.apple.com/documentation/storekit/transaction/currententitlements
- StoreKit Testing in Xcode: https://developer.apple.com/documentation/xcode/setting-up-storekit-testing-in-xcode
- Testing refund requests: https://developer.apple.com/documentation/storekit/testing-refund-requests
- Family Sharing (StoreKit): https://developer.apple.com/documentation/storekit/supporting-family-sharing-in-your-app
- Family Sharing (App Store Connect, includes the irreversible toggle): https://developer.apple.com/help/app-store-connect/configure-in-app-purchase-settings/turn-on-family-sharing-for-in-app-purchases/
- App Review Guidelines 3.1.1 and 3.1.2: https://developer.apple.com/app-store/review/guidelines/

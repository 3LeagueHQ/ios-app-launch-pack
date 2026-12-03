---
name: TestFlight release checklist
description: Use when uploading a TestFlight build, inviting internal or external testers, answering export compliance, or writing a per-build What to Test note. Covers build numbers, Beta App Review, the 90-day expiry, and release-note style test notes.
---

# TestFlight release checklist

Get the owner's explicit yes before you upload a build, change export compliance, add testers, create a public link, or submit a build for Beta App Review.

## Version and build numbers

1. Set `CFBundleShortVersionString` (the user-facing version, such as 1.2.0) and `CFBundleVersion` (the build string) in Xcode.
2. Every upload to App Store Connect needs a new, higher `CFBundleVersion` than any build already uploaded for that app. Do not reuse a build number.
3. Confirm both values on the built binary before uploading (Xcode organizer or `agvtool`). Do not claim a version was uploaded until App Store Connect shows it.

The exact comparison rules for purely numeric versus dotted build strings are easy to get wrong. If you use a non-integer build string, re-read Apple's current build-string documentation or treat the increment rule as `UNVERIFIED` until you confirm it.

## Export compliance

4. If the build status is Missing Compliance, testers cannot start. Answer the export-compliance questions in TestFlight, or set `ITSAppUsesNonExemptEncryption` in the Info.plist so you are not asked on every upload.
5. Set `ITSAppUsesNonExemptEncryption` to `NO` only if the app and every linked library use no encryption, or only encryption that is exempt (including standard encryption provided by the system), as described in Apple's export-compliance overview. Set `YES` if you use non-exempt encryption, then upload documentation and add the `ITSEncryptionExportComplianceCode` Apple returns. Do not guess; a wrong `NO` is a legal risk.
6. You can also attach previously approved encryption documentation from the TestFlight build page.

## Internal vs external testers

7. Internal testers: up to 100 App Store Connect users who already have access to the app. Add the build to an internal group. Internal testing does not require Beta App Review.
8. External testers: up to 10,000 people, by email or public link, in external groups. The first build of the app added to an external group is sent to App Review (TestFlight App Review / Beta App Review) and must follow the App Review Guidelines. A review is required for that first build; later builds of the same version may not need a full review. Significant updates should be submitted for Beta App Review (Guideline 2.2).
9. You can submit up to six builds for TestFlight App Review in a 24-hour period, and only one build of each version can be in review at a time.
10. After you add a build to an external group, fill in What to Test. You can choose to notify testers automatically, or wait and distribute after approval.
11. Managed Apple Accounts created in reserved domains cannot be used to test builds.
12. Do not compensate testers for TestFlight use (Guideline 2.2).

## What to Test (required for every build)

Write a plain, release-note style note for every build, even an internal-only build. Testers should learn what changed and what to try, in a minute or less.

Suggested shape:

- What is new in this build (features, fixes, or experiments)
- What to try, in concrete steps
- What not to worry about yet, or known issues
- Where to send extra feedback, if you have a channel besides TestFlight

Keep the tone factual. Do not promise a store date. Do not include secrets, account passwords, or unreleased partner names unless the testers already have them.

A hard character limit for What to Test was not stated on the TestFlight overview or "Invite external testers" help pages checked for this pack (`UNVERIFIED`). Stay concise anyway. The separate, app-level Test Information (beta description, feedback email, review contact) is filled once per app and updated when it changes.

## 90-day expiry

13. A build can be tested for up to 90 days, then it becomes unavailable. Upload a new build to continue testing. App Store Connect shows the expiry date on the build.
14. You can expire a build sooner with Expire Build, which stops new installs by internal and external testers.
15. If you do not expire a build and later release it on the App Store, invited testers can still test that beta until the 90 days end.

## Before you upload

- [ ] Owner approved this upload and the tester audience (internal only, or external / public link)
- [ ] Version and build numbers are set and the build number is new
- [ ] Export compliance is answered or baked into the Info.plist
- [ ] What to Test is written for this build
- [ ] The binary was given a visual sweep on a small and a large iPhone (see the Dynamic Type and SwiftUI skills)
- [ ] You are not distributing a TestFlight build in exchange for payment

## Sources

- TestFlight overview (90-day testing, internal 100, external 10,000, first-build review): https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/
- Invite external testers (What to Test, six reviews per 24 hours, later builds may not need full review): https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers/
- Export compliance for beta builds: https://developer.apple.com/help/app-store-connect/test-a-beta-version/provide-export-compliance-information-for-beta-builds/
- `ITSAppUsesNonExemptEncryption`: https://developer.apple.com/documentation/bundleresources/information-property-list/itsappusesnonexemptencryption
- Overview of export compliance: https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance/
- Expire a build: https://developer.apple.com/help/app-store-connect/test-a-beta-version/stop-testing-a-build/
- App Review Guidelines 2.2: https://developer.apple.com/app-store/review/guidelines/

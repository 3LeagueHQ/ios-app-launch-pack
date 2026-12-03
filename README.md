# iOS App Launch Pack

A skills-only pack for shipping a native iOS app to the App Store. It covers SwiftUI polish, StoreKit 2 purchases, Dynamic Type and accessibility QC, App Review pre-checks, listing metadata, TestFlight releases, and an Apple Search Ads starter checklist.

There is no hosted MCP server in this pack. A coding agent that can load `skills/*/SKILL.md` can use it as-is.

## Who it is for

Indie developers and small teams building SwiftUI apps who want an Apple-grade bar before TestFlight and App Review. It assumes you already have an Apple Developer Program membership and an Xcode project. It does not replace Apple's documentation.

## How these skills work

Load a skill when the task matches its description. Follow the checklists, then verify every claim against the Apple URLs cited in that skill. Apple changes these rules. If a number, limit, or policy could not be confirmed against current Apple docs while this pack was written, the skill marks it `UNVERIFIED`.

Standing rules for any agent using this pack:

- Set an Apple-grade native bar for every user-facing screen. Use system navigation, sheets, typography, and controls unless a custom treatment is clearly better and still feels native.
- Do a full visual sweep of every changed screen before you call a build done.
- Get the owner's explicit yes before any build upload, App Store Connect change, tester invite, or advertising spend. Do not spend money or start a paid trial on the owner's behalf.
- Verify facts before claiming them. If you have not checked it, do not state it as true.
- Write a "What to Test" note for every TestFlight build, in plain release-note style.
- Some App Store Connect toggles cannot be undone. Family Sharing for an in-app purchase is one: once turned on, it cannot be turned off. Confirm irreversible settings with the owner first, and mark any such claim `UNVERIFIED` if you cannot confirm it from current Apple docs.

## Skills

| Skill | Use it when |
| --- | --- |
| [SwiftUI screen polish](skills/swiftui-screen-polish/SKILL.md) | You are building or polishing a SwiftUI screen and need native navigation, sheets, haptics, Reduce Motion, and smooth motion. |
| [StoreKit 2 purchases](skills/storekit2-purchases/SKILL.md) | You are adding, testing, or fixing in-app purchases or auto-renewable subscriptions with StoreKit 2. |
| [Dynamic Type and accessibility QC](skills/dynamic-type-accessibility-qc/SKILL.md) | You need to QC every user-facing screen at default, XXXLarge, and AX5 on a small and a large iPhone. |
| [App Store review pre-check](skills/app-store-review-precheck/SKILL.md) | You are about to submit for App Review and need a guidelines, privacy, and metadata pass. |
| [App Store listing](skills/app-store-listing/SKILL.md) | You are writing the product page: name, subtitle, keywords, description, and screenshots. |
| [TestFlight release checklist](skills/testflight-release-checklist/SKILL.md) | You are uploading a beta, inviting testers, or writing "What to Test" notes. |
| [Apple Search Ads starter](skills/apple-search-ads-starter/SKILL.md) | The owner wants a first App Store search campaign and has not approved spend yet. |

## How to add this pack

1. Copy the `skills/` folder into the skills directory your agent already loads, keeping each `skills/<name>/SKILL.md` path intact.
2. Confirm the agent can see each skill by name and description. The YAML `description` field is what the agent uses to decide when to run a skill.
3. To list the pack on the community Grok Bot Directory (https://grok-bot.directory/submit?kind=app), use a public GitHub repository that follows the Open Plugins layout (`skills/*/SKILL.md`) and submit the repo URL. Submission is sign-in gated. Exact form fields, review timing, and any fee were not confirmed without signing in (`UNVERIFIED`).

## License

License: MIT. See [LICENSE](LICENSE). Copyright (c) 2026 iOS App Launch Pack contributors.

## Sources

Limits, review rules, screenshot sizes, and TestFlight policies in these skills were checked against Apple Developer documentation and App Store Connect help in December 2026. Re-check the cited URLs before a submission or a paid campaign. This pack is not legal, tax, or advertising advice.

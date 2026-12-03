---
name: Dynamic Type and accessibility QC
description: Use when QC'ing or fixing user-facing iOS screens for Dynamic Type and accessibility. Check every screen at default, the largest standard size, and AX5 on a small iPhone (SE class) and a large iPhone. Fix truncation, clipping, and orphans in the layouts themselves, never only in test baselines. Also check VoiceOver labels and contrast.
---

# Dynamic Type and accessibility QC

Do not ship a screen that only looks right at the default text size. Fix the layout when type grows. Do not shrink copy, disable scaling, or loosen a snapshot baseline to hide a failure.

## Sizes to test

Use Settings > Display & Brightness > Text Size, and enable Larger Accessibility Sizes when you reach the accessibility range. In SwiftUI these map to `DynamicTypeSize`:

| Label in this skill | Typical control | SwiftUI value |
| --- | --- | --- |
| Default | The system default (Large) | `.large` |
| Largest standard | The top of the standard slider (XXXLarge) | `.xxxLarge` |
| AX5 | The largest accessibility size | `.accessibility5` |

Apple's Larger Text evaluation criteria note that Dynamic Type exceeds 200% at AX3 and body text can exceed 300% at AX5. Testing at AX5 is what catches truncation, overlap, and clipping.

If a platform control's default size is not Large, mark that assumption `UNVERIFIED` and test whatever the device currently uses as default plus `.xxxLarge` and `.accessibility5`.

## Device matrix (required)

For every user-facing screen, including empty, loading, error, paywall, settings, and legal screens:

1. Small iPhone (SE class) at default, XXXLarge, and AX5
2. Large iPhone (Pro Max class) at default, XXXLarge, and AX5

Run the same pass in Light and Dark Mode at least at AX5 on the small phone, where clipping shows up first.

## What to look for

- Truncation that hides meaning (titles, buttons, chips, tab labels, empty states)
- Clipping of ascenders, descenders, diacritics, or the last line of a label
- Overlap of adjacent controls or text
- Orphans: a single leftover word, badge, or button sitting alone after a wrap in a way that looks broken
- Horizontal rows that should become a stack at large sizes
- Fixed-height rows, fixed-width chips, or `lineLimit(1)` that should wrap or move to a detail screen
- Hit targets that become unusable, or primary actions pushed off screen with no scroll
- Text that stays tiny because it used a fixed font size instead of a text style

## How to fix

1. Use system text styles and allow wrapping. Prefer `ViewThatFits`, stacks that change axis at a `dynamicTypeSize` threshold, and scroll views for content that must grow.
2. At accessibility sizes, stack sideways elements vertically. Apple's Larger Text criteria show this pattern (sender, receiver, and date going from a row to a column).
3. If a label must truncate in a list, the full string must be available on a detail screen or with VoiceOver.
4. Navigation bars and tab bars may stay compact; use Large Content Viewer for tab items that do not scale. Do not claim "Supports Larger Text" if primary content still overlaps or is severely truncated. Do not rely on Zoom to justify that claim.
5. Fix production layouts. Updating a test baseline without a layout change is not a fix.

## VoiceOver and contrast

6. VoiceOver: every meaningful control has a label, a correct trait, and a value when the state matters. Images that are decorative are hidden from accessibility. Focus order matches the visual reading order. After a modal appears, focus moves into it.
7. Contrast: check text and essential controls against Apple's current Sufficient Contrast evaluation criteria, in Light and Dark Mode, and with Increase Contrast enabled. Re-read that page before you quote a numeric ratio. A specific ratio is `UNVERIFIED` here if you have not confirmed it on the current page.
8. Do not convey meaning with color alone. Provide a second cue (text, icon, or shape).

## Sources

- DynamicTypeSize, including `accessibility5`: https://developer.apple.com/documentation/swiftui/dynamictypesize
- Larger Text evaluation criteria (AX3 / AX5, truncation, wrapping): https://developer.apple.com/help/app-store-connect/manage-app-accessibility/larger-text-evaluation-criteria/
- Typography HIG: https://developer.apple.com/design/human-interface-guidelines/typography
- Layout HIG: https://developer.apple.com/design/human-interface-guidelines/layout
- Accessibility HIG: https://developer.apple.com/design/human-interface-guidelines/accessibility
- Sufficient Contrast evaluation criteria: https://developer.apple.com/help/app-store-connect/manage-app-accessibility/sufficient-contrast-evaluation-criteria/

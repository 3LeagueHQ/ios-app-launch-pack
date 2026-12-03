---
name: SwiftUI screen polish
description: Use when building or polishing a SwiftUI screen so it meets an Apple-grade native bar: system navigation and sheets, typography, haptics, Reduce Motion, Dark Mode, and smooth 60 fps motion (120 fps on ProMotion as a quality goal).
---

# SwiftUI screen polish

Build every user-facing screen as if it shipped in a first-party Apple app. Prefer system components over custom chrome. Do a full visual sweep on a small iPhone and a large iPhone before you call the screen done.

## Native structure

1. Use `NavigationStack` (or the current system navigation container) with `navigationTitle`, `toolbar`, and the system back gesture. Do not replace the system back control with a custom button that breaks swipe-back.
2. Use a sheet for a short, focused task; use `fullScreenCover` only when the flow is a distinct, full-screen experience. Follow the Sheets HIG: provide a way to dismiss (typically Cancel) and a way to confirm (typically Done). Do not show Cancel, a Back-style control, and Done together if the HIG pattern is Cancel plus Done.
3. Use `confirmationDialog` or `alert` for destructive or irreversible choices. Use the system share sheet and system pickers instead of a custom facsimile.
4. Honor safe areas, the Home Indicator, Dynamic Island / notch, keyboard avoidance, and landscape if the app supports it. Keep primary actions reachable with the thumb.
5. Use the system font and text styles (`title`, `headline`, `body`, `caption`, and so on) so type scales with Dynamic Type. Use SF Symbols with a text style, not a fixed point size, unless a glyph must stay optically constant (and then still check it at large sizes).
6. Support Light and Dark Mode with semantic colors (`primary`, `secondary`, `background`, and semantic fills). Do not hard-code only light or only dark colors.

## Motion, haptics, and performance

7. Keep scrolling and interactive animation smooth at 60 fps on all supported devices. On ProMotion displays, prefer 120 fps by using system animations and avoiding main-thread stalls. Apple does not require 120 fps; treat it as a quality goal, not a review rule.
8. Read `accessibilityReduceMotion`. When it is enabled, replace large moves, parallax, and bounce with fades or instantaneous state changes. See the Motion and Accessibility HIG.
9. Play haptics only when they confirm a discrete result (a toggle, a successful purchase, a snapped control). Keep them short and aligned with the visible change. Do not haptic-spam on scroll or on every pointer movement. Use SwiftUI `sensoryFeedback` or the system feedback generators, and respect the system haptic setting.
10. Avoid layout thrash: do not hide and recreate large view trees on every frame, and do not block the main thread with image decode, file I/O, or network work.

## Visual sweep (required each build)

On a small iPhone (SE class) and a large iPhone (Pro Max class), in Light and Dark Mode, check:

- [ ] No clipping, overflow, or controls under the nav bar, tab bar, keyboard, or Home Indicator
- [ ] No truncated titles, buttons, or chips that hide meaning
- [ ] No orphaned labels or single leftover words that look accidental
- [ ] Hit targets remain usable; primary actions are still obvious
- [ ] Empty, loading, error, and offline states exist and look native
- [ ] Reduce Motion is honored on the new animations

If something fails, fix the layout. Do not paper over it with a one-off font size or a test-only baseline.

## Sources

- Sheets: https://developer.apple.com/design/human-interface-guidelines/sheets
- Modality: https://developer.apple.com/design/human-interface-guidelines/modality
- Motion: https://developer.apple.com/design/human-interface-guidelines/motion
- Playing haptics: https://developer.apple.com/design/human-interface-guidelines/playing-haptics
- Accessibility (Reduce Motion, layout): https://developer.apple.com/design/human-interface-guidelines/accessibility
- Typography: https://developer.apple.com/design/human-interface-guidelines/typography
- Layout: https://developer.apple.com/design/human-interface-guidelines/layout

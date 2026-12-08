---
name: gemini-mobile-design
description: Design and build polished native-feeling mobile apps for iOS and Android tailored to the brief. Use when creating or redesigning mobile screens in SwiftUI, UIKit, Jetpack Compose, Flutter, or React Native, covering first screen, navigation, layout, color, typography, touch ergonomics, states, and motion.
license: Apache-2.0
metadata:
  author: Nhatttk
  origin: community
  version: "1.0.0"
---

# Gemini Mobile Design

Strong mobile design feels native to the hand and to the platform, opens on the
screen where the user's real task begins, and lets **typography, spacing, color,
content, and motion** carry the experience rather than decorative chrome. A
phone screen is small, held in one hand, and used in short interrupted sessions:
every element must earn its place. Establish a clear direction up front, sustain
that craft across every screen and state, and verify the result on a real
simulator or device before finishing.

## 1. Commit to a Platform-Aware Visual Direction

-   **Honor explicit style requests; otherwise derive the aesthetic from the
    subject**:
    -   When the user asks for a specific look, mood, or level of restraint,
        lean into it wholeheartedly.
    -   When the aesthetic is open, draw palette, contrast, and rhythm from the
        **subject's real materials, environment, and audience** rather than
        category reflexes.
    -   **Explore beyond the default app look**: Models often reach
        automatically for a white screen with a purple-to-blue gradient header,
        or a near-black screen with neon accents and glassmorphism cards, for
        every app. Unless the brief calls for those, explore a wider range:
        confident flat color, deep ink or forest darks, warm paper lights, or a
        single saturated brand color used with discipline.
-   **Respect the platform before inventing**:
    -   In an existing codebase, respect its established architecture, design
        tokens, and component library. Reuse existing views before creating new
        ones.
    -   On iOS, follow system conventions: navigation bars with large titles
        where they fit, tab bars at the bottom, sheets with detents, swipe-back
        from the leading edge, SF Symbols for iconography.
    -   On Android, follow Material 3 conventions: top app bar, navigation bar
        or navigation rail, bottom sheets, predictive back, Material Symbols,
        and edge-to-edge drawing behind system bars.
    -   In cross-platform code (Flutter, React Native, Compose Multiplatform),
        adapt navigation, back behavior, pickers, and haptics per platform
        rather than shipping one platform's idiom to both.
-   **Purposeful color with real semantic tokens**:
    -   Define a small token set: screen background, elevated surface, primary
        text, secondary text, separator, one deliberate accent, and semantic
        success/warning/destructive colors. Name tokens by role, never by hue.
    -   Design **light and dark appearance together** from the start. Every
        token needs both values, and dark mode is not an inverted light mode:
        raise surface lightness with elevation instead of adding shadows.
    -   Meet WCAG AA contrast (`4.5:1` body text, `3:1` large text and
        essential icons) in both appearances. Never encode meaning by color
        alone.
-   **Typography with strict scale discipline**:
    -   Use **at most 2 font families**. The system font (SF Pro, Roboto) is a
        strong default; choose a custom display face only when it serves the
        subject's character, and keep body text on a highly legible family.
    -   Build on the platform's text styles (`Font.TextStyle`,
        `UIFont.TextStyle`, Material type scale) so text responds to **Dynamic
        Type and system font scale**. Never hardcode a fixed point size that
        ignores the user's setting.
    -   Lock **at most 4 text sizes per screen** (title, body, secondary,
        caption) and differentiate with **weight and color** rather than
        inventing in-between sizes. Keep body text at `16-17pt/sp` and never go
        below `11pt/sp` for anything a user must read.
    -   Use sentence case for labels and buttons, and
        tabular figures for prices, timers, and counters.

## 2. Open on the Task, Not on a Brochure

-   **The first screen is the product**: After launch, land the user directly
    on live content or the primary action: the feed, the scanner, the
    dashboard, today's entry. Do not put a marketing hero, a feature carousel,
    or a "Welcome to" banner between the user and their task.
-   **Keep onboarding short and earned**: Use at most 3 onboarding screens,
    each with one idea and a visible skip. Prefer teaching in context (an empty
    state that explains itself, a first-run hint on the real control) over a
    slideshow.
-   **Ask for permissions in context**: Request camera, location,
    notifications, or tracking only at the moment the feature needs it,
    preceded by a plain sentence explaining the benefit. Never stack system
    permission prompts at first launch.
-   **One primary action per screen**: Make it obvious and place it within
    thumb reach: a prominent bottom button, a floating action button, or the
    trailing bar item. Secondary actions go in menus, swipe actions, or the
    navigation bar.
-   **Navigation that matches the information architecture**:
    -   Use a bottom tab or navigation bar for **3 to 5 peer destinations**.
        Label every tab with text plus icon. Never hide primary destinations
        behind a hamburger menu.
    -   Use push navigation for hierarchy, and modal sheets for self-contained
        tasks that the user finishes or cancels.
    -   Keep the back gesture working everywhere. Never trap the user in a
        screen with no visible exit.

## 3. Layout for Thumbs, Safe Areas, and Every Screen Size

-   **Touch targets**: Give every tappable element a hit area of at least
    `44x44pt` on iOS and `48x48dp` on Android, with at least `8pt/dp` between
    adjacent targets. A small icon can keep its visual size while its hit area
    grows.
-   **Thumb zone**: Place frequent and primary actions in the lower two thirds
    of the screen. Reserve the top corners for infrequent or destructive-safe
    actions such as close, edit, or settings.
-   **Safe areas and system bars**: Let backgrounds, lists, and imagery extend
    edge to edge, and keep text and controls inside safe-area insets (status
    bar, Dynamic Island, home indicator, gesture navigation bar, display
    cutouts). Bottom buttons sit above the home indicator, never under it.
-   **Spacing on a consistent grid**: Use a `4pt/dp` base with a small step set
    (`4, 8, 12, 16, 24, 32`). Keep `16-20pt/dp` horizontal screen margins. Group
    with whitespace and separators rather than nesting cards inside cards.
-   **Lists over card grids for scannable content**: Rows with a clear leading
    element, a title, one line of secondary text, and a trailing value or
    chevron scan faster than a wall of shadowed cards. Use cards only when
    items are genuinely distinct objects.
-   **Keyboard-aware forms**: Keep the focused field and the submit button
    visible above the keyboard. Set the correct keyboard type, content type,
    and return-key action for every field, and advance focus on return.
    Dismiss the keyboard only from empty non-interactive areas or by scrolling,
    never by intercepting taps on controls.
-   **Adaptive layout**: Verify on the smallest supported phone and the
    largest. Support landscape and tablet or foldable widths when the app
    targets them, switching to a two-pane or navigation-rail layout rather than
    stretching a phone layout.

## 4. Design Every State, Not Just the Happy Path

-   **Loading**: Show content-shaped skeletons or a quiet inline indicator for
    waits over `300ms`. Never block the whole screen with a spinner for a
    partial refresh, and never shift layout when content arrives.
-   **Empty**: Explain what belongs here in one sentence and offer the single
    action that fills it. An empty state is the best onboarding surface.
-   **Error and offline**: Say what went wrong in plain language, keep any
    already-loaded content visible, and offer retry. Place validation messages
    next to the field they concern, not in a generic alert.
-   **Success and destructive actions**: Confirm with inline change plus a
    brief haptic rather than a blocking alert. Reserve confirmation dialogs for
    irreversible actions, and prefer undo over "Are you sure?".
-   **Long and extreme content**: Test with long names, large numbers,
    right-to-left languages, long translated strings, and the largest
    accessibility text size. Text wraps or truncates deliberately; it never
    clips or overlaps.

## 5. Calibrated Motion, Haptics, and Imagery

-   **Motion explains, it does not decorate**:
    -   Use the platform's standard transitions for push, modal, and sheet
        navigation. Custom transitions are for one or two signature moments
        where they clarify where an element came from or went.
    -   Keep interactive feedback immediate (press states within `100ms`) and
        transitions brisk (`200-350ms`). Prefer spring animations that respond
        to gesture velocity, and keep gestures interruptible.
    -   Animate transform and opacity, avoid idle looping animations, and honor
        **Reduce Motion** (iOS) and **Remove animations** (Android) with a
        cross-fade fallback.
-   **Haptics with restraint**: Use light impact for selection changes,
    success and error notifications for task outcomes, and nothing for routine
    scrolling or navigation. Haptics that fire constantly stop meaning
    anything.
-   **Imagery and icons**:
    -   Use one icon family at one weight throughout: SF Symbols on iOS,
        Material Symbols on Android. Do not mix outlined and filled styles
        except to show selected state.
    -   Where imagery earns its place and an image-generation tool is
        available, generate custom assets saved in the project at the required
        scales, with consistent lighting and palette. Otherwise use vector
        illustrations or user-supplied assets. Never reference guessed remote
        URLs or machine-local paths.
    -   Reserve fixed aspect-ratio space for remote images, show a placeholder
        while loading, and never let an image load reflow the list.

## 6. UI & Copy Patterns to Avoid

-   **No web layout on a phone**: No hero banners, no multi-column marketing
    sections, no footers with link columns, no hover-dependent interactions,
    and no tiny text links as primary actions.
-   **No decorative chrome**: No gradient headers on every screen, no badge or
    chip that is not interactive or genuinely semantic, no shadow on every
    surface, no card inside a card, and no custom-drawn controls that
    duplicate a system control (switches, pickers, segmented controls, date
    pickers) without a real reason.
-   **No button walls**: At most one filled primary button per screen. Use
    segmented controls, menus, pickers, or toggles for mode and filter
    choices rather than rows of bordered buttons.
-   **No fake telemetry or filler**: No synthetic "LIVE" dots, invented
    statistics, placeholder testimonials, or lorem ipsum left in shipped
    screens.
-   **Direct, human copy**: Buttons name the action (`"Save entry"`, not
    `"Submit"` or `"OK"`). Titles are short nouns. Cut filler (*"seamless"*,
    *"elevate"*, *"unlock"*) and exclamation marks. Keep every user-facing
    string localizable and preserve user-supplied text verbatim.
-   **No dark patterns**: Paywalls show the price, the billing period, and a
    visible close control. Never disguise the dismiss action, pre-select the
    most expensive plan deceptively, or block core flows behind a rating
    prompt.

## 7. Pre-Delivery Checklist & On-Device Critique

1.  **Audit your code and copy against every item before finishing**:
    -   [ ] **First screen fit**: The app opens on live content or the primary
        task, onboarding is `<= 3` skippable screens, and permission prompts
        appear only in context.
    -   [ ] **Platform fidelity**: Navigation, back behavior, sheets, pickers,
        and icons follow the target platform's conventions, and existing
        project components and tokens are reused.
    -   [ ] **Touch and layout**: Every target is `>= 44x44pt` / `48x48dp`,
        primary actions sit in thumb reach, content respects safe areas, and
        spacing follows the `4pt/dp` grid.
    -   [ ] **Typography and color**: At most `2` font families and `4` text
        sizes per screen, text scales with the system setting, and all text
        meets WCAG AA contrast in both light and dark appearance.
    -   [ ] **States**: Loading, empty, error, offline, and long-content states
        exist for every data-driven screen, with no layout shift on load.
    -   [ ] **Accessibility**: Every interactive element has an accessibility
        label and correct trait or role, reading order is logical for VoiceOver
        and TalkBack, and Reduce Motion is honored.
    -   [ ] **Clutter and copy hygiene**: One filled primary button per screen,
        zero decorative chips or nested cards, zero placeholder content, and
        action-named button labels.

2.  **Inspect the running app across devices and settings**:
    -   When simulator, emulator, or screenshot tools are available, build and
        run the app and capture each changed screen on **a small phone and a
        large phone, in light and dark appearance, and at the largest
        accessibility text size**. Inspect the screenshots directly rather
        than trusting the code.
    -   Verify zero clipped or overlapping text, zero controls under the
        status bar or home indicator, the keyboard never covering the focused
        field or submit button, and a working back path from every screen.
        Apply any fixes in a single focused pass.
    -   If the app cannot be built or run in the current environment, state
        plainly which checks were not performed.

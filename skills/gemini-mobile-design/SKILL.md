---
name: gemini-mobile-design
description: Design, implement, or refine native-feeling iOS and Android app screens, components, navigation, and accessibility in SwiftUI, UIKit, Jetpack Compose, Flutter, or React Native. Covers first screen, layout, insets, color, typography, touch ergonomics, states, and motion. Not for mobile websites or tasks without UI changes.
license: Apache-2.0
metadata:
  author: Nhatttk
  origin: community
  version: "1.1.0"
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
    -   On iOS, use system chrome: `NavigationStack` with `.navigationTitle`
        (large title on tab roots, inline on pushed screens), `TabView`, sheets
        with detents, swipe-back from the leading edge, SF Symbols. On iOS 26
        and later, leave bars, sheets, and controls on the system Liquid Glass
        material: no custom bar backgrounds, and apply `glassEffect` only to a
        few floating controls, never to content, behind an `#available`
        fallback.
    -   On Android, use Material 3 components already in the project's Compose
        BOM: `Scaffold`, `TopAppBar`, `NavigationBar`, modal bottom sheets,
        predictive back, Material Symbols.
    -   In cross-platform code (Flutter, React Native, Compose Multiplatform),
        adapt navigation, back behavior, pickers, capitalization, and haptics
        per platform rather than shipping one platform's idiom to both.
-   **Purposeful color through semantic tokens, never literals**:
    -   Define a small token set: screen background, elevated surface, primary
        text, secondary text, separator, one deliberate accent, and semantic
        success/warning/destructive colors. Name tokens by role, never by hue.
    -   Map tokens to the platform. iOS: asset-catalog color sets with Any and
        Dark variants, or system semantic colors (`Color(.systemBackground)`,
        `.primary`, `.secondary`). Android: `MaterialTheme.colorScheme` roles
        (`surface`, `surfaceContainer*`, `onSurfaceVariant`, `primary`,
        `error`); choose a brand scheme or `dynamicColorScheme` (API 31+) once
        and say which. Keep **zero color literals in view code**.
    -   Design **light and dark appearance together**. Dark mode is not an
        inverted light mode: raise surface lightness with elevation instead of
        adding shadows.
    -   Contrast: `4.5:1` for ordinary text including labels and placeholders;
        `3:1` for large text (`18pt` regular or `14pt` bold and up) and for the
        visual cues that identify controls, states, and meaningful icons. Check
        against the actual adjacent colors in both appearances, and never
        encode meaning by color alone.
-   **Typography on the platform's text styles**:
    -   Use **at most 2 font families**. The system font (SF Pro, Roboto) is a
        strong default; choose a custom display face only when it serves the
        subject's character, and keep body text on a highly legible family.
    -   Use semantic text roles so text follows the user's size setting.
        SwiftUI: `.font(.body)` and siblings, custom fonts via
        `Font.custom(_:size:relativeTo:)`, never `.system(size:)` for reading
        text. UIKit: `UIFontMetrics` plus `adjustsFontForContentSizeCategory`.
        Compose: `MaterialTheme.typography.*` with sizes in `sp`, never `dp`.
        Flutter and React Native: keep text scaling enabled and never multiply
        sizes by hand.
    -   Use **at most 4 text styles in a screen's content area** (system bars
        and tab labels are exempt) and differentiate with **weight and color**
        rather than in-between sizes.
    -   At accessibility sizes, reflow rather than truncate: switch horizontal
        rows to vertical (`ViewThatFits`, `dynamicTypeSize.isAccessibilitySize`,
        or a font-scale check), and avoid fixed-height containers around text.
    -   Capitalization follows the platform: title-style on iOS for buttons,
        bar titles, menu items, and alert buttons; sentence case on Android.
        Use tabular figures for prices, timers, and counters.

## 2. Open on the Task, Not on a Brochure

-   **The first screen is the product**: After launch, land the user directly
    on live content or the primary action: the feed, the scanner, the
    dashboard, today's entry. Do not put a marketing hero, a feature carousel,
    or a "Welcome to" banner between the user and their task.
-   **Keep onboarding short and earned**: Aim for at most 3 onboarding screens,
    each with one idea and a visible skip, then resume the intended task or
    deep link. Prefer teaching in context (an empty state that explains itself,
    a first-run hint on the real control) over a slideshow.
-   **Ask for access in context, and handle "no"**: Request camera, location,
    notifications, or tracking only when the feature needs it. Add your own
    explanation only when the reason is not obvious from the action. Prefer
    system pickers (photo picker, document picker) that need no permission.
    Design the denied and limited-access states with a path to Settings. Never
    stack system prompts at first launch.
-   **One primary action per screen, placed the native way**:
    -   iOS: the trailing navigation-bar item for add, compose, or done; a
        bottom toolbar or full-width bottom button for the main commit action.
        No floating action button.
    -   Android: a FAB for the screen's one constructive action, otherwise a
        bottom button.
    -   Secondary actions go in menus, swipe actions, or the bar. Any
        swipe-only action also needs a visible alternative.
-   **Navigation that matches the information architecture**:
    -   Use a system tab bar or Material navigation bar for **3 to 5 peer
        destinations**, each labeled with text plus icon. Never hide primary
        destinations behind a hamburger menu.
    -   Use push navigation for hierarchy, and modal sheets for self-contained
        tasks that the user finishes or cancels.
    -   Each tab keeps its own stack and scroll position
        (`NavigationStack(path:)` per tab; Compose `popUpTo(start) { saveState
        = true }`, `launchSingleTop = true`, `restoreState = true`).
    -   Keep navigator-owned back and native dismissal intact, with a visible
        Back or Close on every non-root screen. Never hide the system back
        button, since that kills swipe-back. Intercept back only for unsaved
        edits, through supported APIs (AndroidX back handling, Compose
        `PredictiveBackHandler`, Flutter `PopScope`), and test both commit and
        cancel of the gesture.

## 3. Layout for Thumbs, Insets, and Every Screen Size

-   **Touch targets**: Aim for hit areas of `44x44pt` on iOS and `48x48dp` on
    Android, with about `8dp` between adjacent targets. A small icon keeps its
    visual size while its hit area grows. Verify hit areas do not overlap.
-   **Thumb zone**: Keep frequent actions in the lower two thirds of the
    screen. The top corners hold the platform's standard bar actions (close,
    done, add, edit, settings).
-   **Edge-to-edge with insets applied once**: Android enforces edge-to-edge at
    target SDK 35 and later, so design for it. Let backgrounds, lists, and
    imagery bleed under system bars, and apply bar, cutout, and keyboard insets
    exactly once per edge.
    -   SwiftUI: pin bottom actions with `.safeAreaInset(edge: .bottom)`; use
        `.ignoresSafeArea()` only on backgrounds; never size from
        `UIScreen.main.bounds` or fixed screen widths.
    -   UIKit: `safeAreaLayoutGuide` and `keyboardLayoutGuide`.
    -   Compose: `enableEdgeToEdge()`, consume `Scaffold`'s `innerPadding`,
        pass insets to lists as `contentPadding`, and add `imePadding()` to
        form containers.
    -   Flutter: `SafeArea` and `Scaffold` keyboard resizing. React Native:
        the project's safe-area provider and keyboard avoidance.
-   **Scrolling and lists**: Use one vertical scroll container per screen, and
    lazy lists for dynamic collections. SwiftUI: `List` or `ScrollView {
    LazyVStack }` over `Identifiable` data. Compose: `LazyColumn` with `key =`
    and `contentPadding`; never nest a `LazyColumn` inside a `verticalScroll`
    column (it crashes at runtime). React Native: `FlatList`, not `ScrollView`
    plus `map`. Flutter: `ListView.builder`. Keep sample data in a model or
    preview fixture, not in the view.
-   **Spacing on a consistent grid**: Use a `4pt/dp` base with a small step set
    (`4, 8, 12, 16, 24, 32`) and `16-20pt/dp` horizontal screen margins. Group
    with whitespace and separators rather than nesting cards inside cards.
-   **Lists over card grids for scannable content**: Rows with a leading
    element, a title, one line of secondary text, and a trailing value or
    chevron scan faster than a wall of shadowed cards. Use cards only when
    items are genuinely distinct objects.
-   **Keyboard-aware forms**: Keep the focused field and the submit button
    visible above the keyboard. Set the keyboard type, content type, and
    return-key action for every field, and advance focus on return. Dismiss
    the keyboard by scrolling or from empty non-interactive areas, never by
    intercepting taps on controls.
-   **Adaptive layout**: Verify on the smallest and largest supported phones.
    On Android, always handle widths of `600dp` and up through window size
    classes (`NavigationSuiteScaffold`; list-detail from `840dp`), because
    recent Android versions ignore orientation and resize locks on large
    screens. On iPad, use `NavigationSplitView` or
    `.tabViewStyle(.sidebarAdaptable)` rather than a stretched phone layout.

## 4. Design Every State, Not Just the Happy Path

-   **Loading**: Every async load renders a content-shaped placeholder
    (`.redacted(reason: .placeholder)`, skeleton rows) or a quiet inline
    indicator. Use the system pull-to-refresh (`.refreshable`,
    `PullToRefreshBox`). Never block the whole screen for a partial refresh,
    and never shift layout when content arrives.
-   **Empty**: Explain what belongs here in one sentence and offer the single
    action that fills it. An empty state is the best onboarding surface.
-   **Error and offline**: Say what went wrong in plain language, keep any
    already-loaded content visible, and offer retry. Place validation messages
    next to the field they concern, not in a generic alert.
-   **Success and destructive actions**: Confirm with inline change rather
    than a blocking alert. Reserve confirmation dialogs for irreversible
    actions, and prefer undo over "Are you sure?".
-   **Interruption**: Preserve drafts, scroll position, and navigation state
    across backgrounding, rotation, and process death (`rememberSaveable`,
    `ViewModel` with saved state, `@SceneStorage`).
-   **Long and localized content**: Test long names, large numbers, long
    translated strings, right-to-left layout, and the largest accessibility
    text size. Use leading and trailing rather than left and right, plural and
    format APIs rather than string concatenation, and keep every user-facing
    string localizable.

## 5. Calibrated Motion, Haptics, and Imagery

-   **Motion explains, it does not decorate**:
    -   Use the platform's default transitions and durations for push, modal,
        and sheet navigation. Reserve custom transitions for one or two
        signature moments that clarify where an element came from or went.
    -   Give press feedback immediately, prefer springs that respond to
        gesture velocity, and keep every transition interruptible. No idle
        looping animations.
    -   Scope animations: SwiftUI `.animation(_, value:)` tied to one value;
        Compose animations inside `graphicsLayer { }` so they skip
        recomposition and layout.
    -   When reduced motion is requested (`accessibilityReduceMotion`, the
        Android animator scale), remove spatial movement in favor of a fade or
        an instant change.
-   **Haptics with restraint**: System controls already play their own. Add
    selection feedback only to custom pickers and steppers
    (`.sensoryFeedback(.selection, trigger:)`, `UISelectionFeedbackGenerator`,
    Compose `LocalHapticFeedback`), and success or error feedback to task
    outcomes. Nothing for routine scrolling or navigation.
-   **Imagery and icons**:
    -   Use one icon family at one weight: SF Symbols on iOS, Material Symbols
        on Android. Mix outlined and filled only to show selected state. Never
        use emoji as icons.
    -   Use only symbol names you have confirmed exist. A wrong SF Symbol name
        renders blank, and a wrong `Icons.*` name fails to compile.
    -   Where imagery earns its place and an image-generation tool is
        available, generate custom assets saved in the project at the required
        scales, with consistent lighting and palette. Otherwise use vector
        illustrations or user-supplied assets. Never reference guessed remote
        URLs or machine-local paths.
    -   Reserve fixed aspect-ratio space for remote images and show a
        placeholder, so an image load never reflows the list.

## 6. UI & Copy Patterns to Avoid

-   **No hand-rolled system chrome**: No custom tab bar built from an `HStack`
    or `Row`, no custom header replacing `.navigationTitle` or `TopAppBar`, no
    drawn status bar or fake "9:41" clock, and no custom-drawn switch, picker,
    segmented control, or date picker that duplicates a system control without
    a real reason.
-   **No generated-app tells**: No "Good morning, Alex" greeting with avatar
    header, no dashboard of identical rounded shadowed cards each holding a
    progress ring, no gradient header on every screen, no gradient pill
    buttons, no single corner radius stamped on everything, and no decorative
    badge or chip that is neither interactive nor semantic.
-   **No tap gestures standing in for buttons**: Use `Button`, `IconButton`,
    or `Pressable` so the element gets press state, a hit area, and
    accessibility traits. Not `.onTapGesture` or a bare `Modifier.clickable`
    on a container.
-   **No stale or mixed APIs**: No `NavigationView`, no `foregroundColor`, no
    Material 2 `BottomNavigation`, no mixed `material` and `material3`
    imports, and no deprecated system-bar helper libraries.
-   **No button walls**: At most one filled primary button per screen. Use
    segmented controls, menus, pickers, or toggles for mode and filter
    choices rather than rows of bordered buttons.
-   **No fake telemetry or filler**: No synthetic "LIVE" dots, invented
    statistics, placeholder testimonials, or lorem ipsum in shipped screens.
-   **Direct, human copy**: Buttons name the action (`"Save Entry"`, not
    `"Submit"` or `"OK"`). Titles are short nouns. Cut filler (*"seamless"*,
    *"elevate"*, *"unlock"*) and exclamation marks, and preserve user-supplied
    text verbatim.
-   **No dark patterns, and store-compliant paywalls**: A paywall shows the
    price, billing period, trial length, and renewal price next to the
    purchase button, with prices read from StoreKit or Play Billing, never
    hardcoded. Include Restore Purchases, Terms, and Privacy links and a
    visible close control. Never disguise the dismiss action, pre-select a
    plan deceptively, or block core flows behind a rating prompt.

## 7. Pre-Delivery Checklist & On-Device Critique

1.  **Audit the code. Each search below must return zero hits in the files
    you touched** (adapt the pattern to the framework in use):
    -   [ ] Color literals in views: `Color(0x`, `Color(red:`, `Color.white`,
        `UIColor(red:`, hex strings.
    -   [ ] Fixed type and screen sizing: `.system(size:`, `fontSize = N.dp`,
        `UIScreen.main`, fixed heights around text.
    -   [ ] Gesture-as-button and stale APIs: `onTapGesture` on a control,
        `NavigationView`, `navigationBarBackButtonHidden`, Material 2 imports.
    -   [ ] Hardcoded user-facing strings and concatenated sentences.
2.  **Confirm by reading the code**:
    -   [ ] The app opens on live content or the primary task, and permission
        requests appear only in context with a denied state.
    -   [ ] Every `Scaffold` padding parameter is consumed, every lazy list
        has stable keys, and each inset is applied once.
    -   [ ] Every icon-only control has an accessibility label or content
        description, custom controls expose state and value, decorative images
        are hidden from assistive tech, and native semantics are not
        overridden with redundant labels.
    -   [ ] Loading, empty, error, and offline states exist for every
        data-driven screen.
    -   [ ] One filled primary button per screen, placed per platform, and
        contrast computed from token values meets the ratios in section 1.
    -   [ ] Previews exist for dark appearance and large text
        (`@PreviewLightDark`, `@PreviewFontScale`,
        `.environment(\.dynamicTypeSize, .accessibility3)`).
3.  **Inspect the running app**, unless project instructions restrict
    building or running:
    -   Build and run on a simulator or emulator and capture each changed
        screen on **a small phone and a large phone, in light and dark
        appearance, and at the largest text size**. Useful switches: `xcrun
        simctl ui booted appearance dark`, `xcrun simctl ui booted
        content_size accessibility-extra-extra-extra-large`, `adb shell cmd
        uimode night yes`, `adb shell settings put system font_scale 2.0`.
    -   In the screenshots, verify zero clipped or overlapping text, zero
        controls under the status bar or home indicator, the keyboard never
        covering the focused field or submit button, and a working back path
        from every screen.
    -   Where possible, walk the main flow with VoiceOver or TalkBack and
        check focus order and focus placement after navigation, sheet
        dismissal, and errors. Screenshots cannot prove these.
    -   Apply fixes in a single focused pass, then **state plainly which of
        these checks were not performed**.

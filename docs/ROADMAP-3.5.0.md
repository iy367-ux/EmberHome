# EmberHome 3.5.0 — Widgets & Living Themes

**Release direction:** Improve the experience across the existing Android 4.4.4+ device range while introducing major new features for Android 6.0+.

**Compatibility policy:** EmberHome 3.5.x continues to support Android 4.4.4 and newer. Devices below Android 6.0 receive maintenance, stability, performance, compatibility and visual refinements only; they do not receive the new 3.5.0 feature set. Android 6.0 (API 23) is the minimum for the new widgets, living themes and expanded customization features. With EmberHome 4.0.0, the minimum supported version will move to Android 6.0, and Android 4.4.4 support will end. The implementation must remain TV-first, remote-friendly, lightweight, privacy-respecting, and usable without Google Play Services.

## 1. Home-screen widgets

### Widget experience
- Add a **Widgets** section to home customization.
- Let users add, remove, reorder, resize (within supported TV grid/row constraints), and configure widgets using the D-pad and Select/Back keys.
- Offer compact, standard, and wide TV-friendly placements where the selected layout permits.
- Provide a widget picker with preview, category, size, and a short permissions/refresh explanation.
- Persist widget placement and configuration across restarts and launcher style changes.
- Include a dedicated widget focus state that is clearly visible from sofa distance.

### Built-in widgets (first-party)
1. **Clock & date** — 12/24-hour format, optional date, configurable size.
2. **Weather** — optional location, current conditions and high/low; clear offline/unavailable state; refresh interval and cached last result.
3. **Calendar agenda** — optional calendar permission, upcoming events, privacy-conscious event details toggle.
4. **Now / Continue watching** — only where a supported app or Android TV integration exposes reliable data; never fabricate viewing progress.
5. **Quick controls** — shortcuts to selected launcher settings and supported device settings; do not promise unsupported system toggles.
6. **Favourite apps** — user-selected app shortcuts in a compact widget.
7. **Streaming & video hub** — a configurable media widget that can show content from YouTube and supported installed TV apps, with source-specific rows and shortcuts.

### Streaming & video hub (YouTube, TizenTube, Parky and CinemaHQ)
- Let users choose which providers and content rows appear: YouTube, TizenTube, Parky, CinemaHQ, and any future supported provider.
- Support configurable rows such as Watch Later, playlists, subscriptions/channels, saved items, continue watching, recently added, favourites, and provider home/search — only when the provider exposes that data through a supported interface.
- YouTube: support public/user-created playlists and channel content where permitted by the official YouTube Data API; allow users to add video links manually to an EmberHome local watch queue.
- **YouTube Watch Later limitation:** the official YouTube Data API does not allow apps to list Watch Later items. Do not promise a live Watch Later feed through the official API, scrape YouTube pages, or rely on undocumented/private endpoints. Instead, provide a one-press shortcut that opens Watch Later in the installed YouTube app, plus an optional local EmberHome queue that users can populate themselves. If a future supported YouTube interface makes Watch Later available, it can be added as a provider capability.
- For TizenTube, Parky and CinemaHQ, first detect whether each app is installed and inspect its supported launch intents/deep links or documented integration surface. Show in-widget content only where a stable supported interface exists; otherwise provide reliable app-launch, search or user-configured deep-link shortcuts. Never assume all three apps expose a public content API.
- Use provider adapters so one provider failing or being uninstalled cannot break the widget or launcher.
- Every tile should open the matching installed provider when possible; otherwise show a clear unavailable state and offer the app's launch shortcut if available.
- Allow users to enable/disable providers, choose rows, reorder them, and control thumbnail density and refresh behaviour using the TV remote.
- No account credentials stored by EmberHome. Any provider sign-in must use the provider's official authorization flow; tokens, if ever required, must be stored securely and be revocable.
- Do not scrape authenticated pages, capture app screens, or use private APIs. Respect each provider's terms and platform restrictions.

### Native Android AppWidget support
- Add optional Android AppWidgetHost support on builds/devices where the platform exposes the required APIs and binding flow.
- Use the system's widget picker/bind permission flow; never silently bind third-party widgets.
- Treat native widgets as optional enhancements, not a dependency for the launcher.
- Handle missing providers, provider removal, crashes, stale RemoteViews, unsupported widget sizes, and device-specific limitations.
- Fire TV and OEM firmware may restrict widget providers or binding. Show a helpful explanation and keep built-in widgets available independently.
- Keep the main launcher usable if a widget fails. Provide remove/retry actions and isolate refresh work.

### Performance and privacy
- No continuous polling. Use lifecycle-aware refresh, scheduled work where supported, caching, and sensible minimum refresh intervals.
- Avoid background location access. Weather location should be user-selected or permission-based, with manual city fallback.
- Calendar access is opt-in; allow hiding event titles/details.
- No analytics, ads, or tracking.
- Widget data should remain local unless a feature explicitly needs a network request (for example weather).

## 2. Monet-inspired living themes

Build an EmberHome-owned palette engine inspired by dynamic colour design; do not copy Google's branding or require Android's Monet APIs.

### Palette sources
- Extract a restrained palette from the user's selected wallpaper on supported versions (Android 8.1/API 27+ where WallpaperColors is available).
- On Android 6.0–8.0, use a bundled lightweight colour extraction/fallback path.
- On Android 11 / Fire OS 8, run EmberHome's own palette generation; do not depend on Android 12 system Monet.
- Always offer manual colour selection and curated presets.
- If wallpaper extraction fails, retain the last valid palette and provide a safe default.

### Theme controls
- **Monet / Wallpaper** — derive the accent and supporting surfaces from the chosen wallpaper.
- **Ember** — signature warm ember/copper palette.
- **Sage** — muted botanical green.
- **Ocean** — calm blue/teal.
- **Rose** — muted rose and plum.
- **Graphite** — neutral monochrome.
- **Custom** — choose an accent and choose whether surfaces follow it.

### Theme behaviour
- Apply a coherent palette to backgrounds, cards, focus rings, selection states, chips, widget surfaces, settings and overlays.
- Provide dark, light and system/device-aware modes where supported.
- Preserve contrast and legibility on televisions viewed at a distance.
- Focus indication must remain obvious regardless of palette.
- Include a preview before applying; changing theme must not rearrange or delete the user's home screen.
- Add an optional wallpaper dim/blur overlay for readability.
- Keep wallpaper image and theme palette independent so users can use a wallpaper without recolouring the whole interface.


## 2A. App UI direction — Smoked Glass & Frosted Light

The launcher must have two complete, first-class visual modes, not a dark theme plus an unfinished light variant.

### Smoked Glass (dark)
- Deep warm charcoal / smoked graphite foundations, layered translucent-looking surfaces, restrained warm highlights and soft borders.
- Cards should separate through tonal layering rather than heavy outlines or bright gradients.
- Copper/ember is an accent for selected actions and small highlights, never a large saturated wash.
- Keep wallpapers visible through controlled surface opacity; preserve readability over bright and busy wallpapers.

### Frosted Light (light)
- Warm ivory / parchment backgrounds, soft stone and oat surfaces, muted charcoal text, gentle shadows and subtle frosted panels.
- Avoid pure-white full-screen surfaces, cold blue-grey, hard black dividers and excessive outlines.
- Use the same layout, spacing, typography, card geometry and focus hierarchy as Smoked Glass. Only semantic colour tokens change.
- Focus rings and selected states must remain highly visible at sofa distance, including on bright wallpapers.

### Mode selection and behaviour
- Add **Appearance** in Settings with **System**, **Light**, and **Dark** options.
- System follows the device night-mode signal only where reliable; otherwise retain the user's last explicit choice and explain the fallback.
- Provide side-by-side or D-pad-switchable previews before applying.
- Theme changes apply immediately and persist after restart, without reordering apps, widgets, rows or wallpaper.
- Keep wallpaper and palette independent. Wallpaper-derived accents are optional and must never reduce text/focus contrast.
- Use shared semantic tokens for home, settings, widget cards, dialogs, app rows, overlays, empty states and focus states; avoid one-off hard-coded colours.
- Keep transitions subtle, short and disableable. No expensive blur on low-memory devices: simulate frosted glass with translucent fills and restrained borders/shadows, with a reduced-effects fallback.
- Ensure the same UI remains usable at 720p, 1080p and 4K, with overscan-safe spacing and remote-first focus navigation.
- On Android 4.4.4–5.1 maintenance builds, retain the compatible existing appearance; do not expose the new appearance controls unless the implementation is fully supported there.


## 2B. Reference direction — native EmberHome interpretation

The supplied launcher feature description is a design/capability reference, not a request to copy its branding or claim its features already exist. EmberHome keeps its own name, identity, architecture and visual language. Use the reference to guide the ambition and interaction quality of the interface.

### App-wide visual system
- Build a consistent, native Java UI system in the active Android source project. Do not add a Kotlin or AndroidX runtime dependency just to achieve the visual treatment.
- Treat Liquid Glass as a visual language: layered translucent surfaces, restrained specular edges, soft tonal depth, readable content and strong remote focus. Do not depend on expensive real-time blur; provide lightweight translucent/gradient fallbacks.
- Preserve the two complementary appearance directions: **Night Scenes** (cinematic wallpaper-led home) and **Classic / Clear Glass** (structured, crisp TV home), each with both **Smoked Glass dark** and **Frosted Light** colour modes where supported.
- Add a central Appearance Studio for appearance mode, palette, wallpaper, scene/clock treatment, dock geometry and preview. Changes must not reset home layout or user data.
- Use a shared semantic design-token layer so home, settings, dialogs, widgets, dock and overlays remain visually coherent.

### Home and navigation
- Explore a resizable multi-row dock with configurable scale and row count, subject to TV safe-area and focus-navigation testing.
- Add a consistent system-wide applications overlay, a macOS-inspired Applications popup, universal search overlay, recent-apps overlay and glass quick-settings/notifications panel.
- Make every overlay remote-first: deterministic D-pad focus order, visible focus, Back dismissal, sensible focus restoration, no touch-only gestures.
- Keep media controls and notification access capability-gated by Android version and device permissions; explain permission requirements and provide graceful unavailable states.

### Dashboard and personalization
- Build a configurable widget row/dashboard with the agreed first-party widgets and streaming hub. Network-backed modules (weather, news, cinema, sports, prayer times or similar regional content) must be optional, clearly attributed, cached, and disabled or hidden when unavailable. Do not bundle a large set of network integrations as mandatory dependencies.
- Provide wallpaper modes for single image, user-selected multi-image rotation and folder shuffle where supported. Online/community wallpaper sources must be opt-in, have source/refresh controls, and never silently download large files.
- Keep foreground depth cutouts and parallax optional, with a static low-resource fallback.
- Provide per-app icon/name customization only where Android APIs and storage permissions allow it; use the system document picker and never imply arbitrary package replacement.

### Security and system controls
- Treat app/profile PIN locks as optional local access controls, with clear limitations: they are not a substitute for Android user security or encryption. Avoid storing PINs in plaintext; use a vetted platform-appropriate salted verifier and rate limiting.
- Do not promise reliable interception of every remote key, notification dismissal, force-stop, RAM cleaning, silent installs, or OEM input switching. These are restricted or device-specific and must be capability-tested with explicit permission explanations.
- Any ADB/debloating functionality must be a separate, advanced, opt-in tool with secure defaults, a preview of exact package actions, reversible steps where possible, and no one-click destructive cleanup. Never keep network ADB enabled by default.
- No automatic update installation unless the OS permits it and the user has explicitly enabled the relevant install permission. Prefer notification + user-confirmed system installer.
- Do not claim a fixed APK size, zero background CPU, or universal 1 GB RAM performance until measured on release builds and real target devices.

### Scope discipline
- The 3.5.0 release remains anchored on widgets, the streaming hub, theme/palette engine, Appearance Studio, and core TV usability. Larger system-level utilities and integrations are evaluated separately and must not compromise reliability, privacy, security, or the low-resource target.


## 2C. Explicit upstream reference repository

The user's named reference project is **[techgenius1/tvOS-Launcher](https://github.com/techgenius1/tvOS-Launcher)**. Use its public README, feature documentation, architecture documentation, screenshots and source as the concrete reference when planning EmberHome's UI and capability design. This is more specific than a generic tvOS/macOS inspiration.

Reference areas to study:
- Night Scenes and Classic home layouts, Liquid Glass dock treatments, status row and home dashboard.
- Search, Applications/Other Apps, Control Center, notifications/media controls and Recent Apps overlays.
- First-run setup, settings information architecture, appearance controls, profiles and remote-first focus behaviour.
- Java-only Android SDK build approach, resource/rendering strategy, lifecycle and low-memory performance techniques.

Implementation rules:
- EmberHome remains an independent launcher with its own product name, iconography, copy, colour identity, layout decisions and roadmap priorities. Do not copy tvOS Launcher branding or present its features as already implemented in EmberHome.
- Recreate the interaction quality and visual principles using EmberHome's own design system; adapt rather than blindly clone layouts, assets, exact measurements or platform-specific behaviours.
- The upstream repository declares **Apache License 2.0**. Before copying or adapting any source code or assets, verify the exact file's ownership and license; preserve required copyright/license notices, include applicable NOTICE material and document modifications. Do not assume every third-party asset or dependency is covered by the repository license.
- Prefer independently implementing EmberHome's own components when a design reference is sufficient. Keep upstream attribution clear whenever code is reused.
- Do not import the upstream project's feature claims as EmberHome guarantees. Verify each feature against Android API restrictions, device capabilities, privacy/security requirements and real TV hardware.

## 3. Additional 3.5.0 improvements

- Unified home customization screen for styles, widgets, app rows, wallpaper and theme.
- Per-style layout settings without resetting other styles.
- Reorder and hide home sections.
- Better D-pad focus restoration after opening settings, app details, widget configuration or returning from another app.
- Empty, loading, offline and error states for all dynamic content.
- Better scaling for 720p, 1080p and 4K TVs, overscan-safe margins and different aspect ratios.
- Respect reduced animation / low-resource mode; keep motion subtle and disableable.
- More reliable app-change detection and refresh after installing, updating or removing apps.
- Add a first-run setup that can be skipped and never blocks access to the home screen.

## 4. Proposed release scope

### 3.5.0 core
- Widget framework and widget placement model.
- Built-in clock/date, favourites and quick-settings widgets.
- Configurable streaming & video hub for YouTube, TizenTube, Parky and CinemaHQ, using supported provider integrations and graceful app-launch fallbacks.
- Optional weather and agenda widgets with explicit setup.
- Wallpaper-derived palette engine and six curated palettes.
- Theme preview and persistent theme settings.
- D-pad navigation, accessibility, error handling and performance pass.

### Follow-up / capability-dependent
- Third-party native Android AppWidgetHost support after device compatibility testing.
- Continue-watching integrations only for apps that expose stable supported data.
- Additional widgets and community theme packs.

This split avoids promising native widget support on Fire TV or OEM builds before it has been tested.

## 5. Compatibility and staged support

### Android 4.4.4 through Android 5.1 (API 19–22) — maintenance track within 3.5.x
- Continue to install and run EmberHome 3.5.x on supported legacy devices.
- Deliver bug fixes, crash/stability fixes, app-list and package-change reliability improvements, performance and memory optimizations, remote-navigation fixes, layout/readability refinements, and compatibility maintenance where feasible.
- Do not expose or advertise the new 3.5.0 widgets, wallpaper-derived Monet themes, or expanded customization features on these versions.
- Keep legacy code paths isolated and avoid calling newer APIs without version checks or compatible fallbacks.

### Android 6.0+ (API 23+) — full 3.5.x feature track
- Receive the new built-in widgets, wallpaper-derived palette engine, curated themes, expanded customization and other 3.5.0 features.
- Android 6.0–8.0: curated/manual palettes plus fallback extraction.
- Android 8.1–11: WallpaperColors extraction where available plus manual palettes.
- Android 12+: EmberHome palette engine; optionally follow system colour, but never require it.
- Fire OS 8 / Android 11: EmberHome-generated palette; no Android 12 Monet dependency. Native widget support must be verified on device.

### Android 4.0.0 policy
- EmberHome 4.0.0 will require Android 6.0 (API 23) or newer.
- Android 4.4.4–5.1 devices will remain on the final compatible 3.5.x release line and will not receive 4.0.0 feature updates.

| Platform | 3.5.x availability | 3.5.x new features | 4.0.0 |
| --- | --- | --- | --- |
| Android 4.4.4–5.1 | Yes | No — maintenance/improvements only | Not supported |
| Android 6.0–8.0 | Yes | Yes, with palette fallbacks | Supported |
| Android 8.1–11 | Yes | Yes, wallpaper-aware palettes | Supported |
| Android 12+ | Yes | Yes; optional system colour integration | Supported |
| Fire OS 8 / Android 11 | Yes | Yes; EmberHome palette engine | Supported, subject to device testing |

## 6. Acceptance criteria

- All primary interactions work with a TV remote; no touch-only setup path.
- Widgets can be added, configured, moved, removed and restored after restart.
- Streaming hub providers and rows can be selected independently; unsupported provider data degrades to app-launch shortcuts rather than broken/empty promises.
- YouTube Watch Later is clearly labelled as an app shortcut/local queue unless a supported official interface becomes available; no scraping or private API dependency.
- A broken or unavailable widget cannot crash or block the launcher.
- Weather and calendar are optional and explain their permissions.
- Palette generation works without Google Play Services and has a manual fallback.
- Theme changes preserve widget and app placement.
- Text, icons and focus states remain legible at 720p and 1080p and scale cleanly to 4K.
- No ads, analytics, tracking, mandatory account, or always-on location access.
- Memory and CPU usage are measured on a low-memory Android TV device before release.
- Test the legacy 3.5.x maintenance build on at least one Android 4.4.4–5.1 device.
- Test the full 3.5.0 feature build on Fire OS 8 / Android 11 and at least one Android TV / Google TV device before calling the release stable.
- Verify that Android 4.4.4–5.1 never displays unavailable 3.5.0 feature entry points.

## 7. Engineering note

The public repository currently stores the active v2.0.0 Android project as a ZIP archive at `source/EmberHome-v2.0.0.zip`; the only directly editable Java project in the repository is the preserved Android 4.4.4 legacy project. The 3.5.0 implementation must be made in the active Android source project, not by adding modern features to the legacy project. Extract and bring the active source into a maintainable source tree before implementing the release.

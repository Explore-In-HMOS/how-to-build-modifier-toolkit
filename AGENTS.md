# How to Build Modifier Toolkit

HarmonyOS smart watch codelab for a live theme engine built on ArkUI modifiers. The home screen is a round `ArcList` with one row per theme (Sport, Casual, Formal): a theme button, an "Open Showcase" button, a themed `Divider` and, on the active row, a themed `SymbolGlyph`. Picking a theme restyles everything at once. The showcase page shows a `Gauge` replaced by a themed ring through a content modifier, a card with theme-specific drawing (Sport stripes behind, Formal frame in front) through a `DrawModifier`, and an area where a horizontal swipe cycles themes through a gesture modifier. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`, 466 px round layout |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ComponentV2`, `@ObservedV2`/`@Trace`, `@Param`, `@Monitor`), `Navigation` with a singleton `NavPathStack` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`AttributeModifier`, `ContentModifier`, `DrawModifier`, `GestureModifier`, `SymbolGlyphModifier`, `ArcList`, `ComponentContent`, `CircleShape`), ArkGraphics 2D (`drawing.Brush`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_modifier_toolkit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Home.ets` | `@Entry`; `Navigation`, round background, `ArcList` theme picker with `ComponentContent` header |
| `entry/src/main/ets/pages/ShowcasePage.ets` | `NavDestination` with the content, draw and gesture demos |
| `entry/src/main/ets/modifiers/` | `ThemedButtonModifier` (normal and pressed), `ThemedContentModifier` (Gauge), `ThemedDrawModifier`, `ThemedDividerModifier`, `ThemedGestureModifier`, `createThemedSymbol` |
| `entry/src/main/ets/model/ThemeRepository.ets` | The three `ThemeDefinition`s (colors, radius, font sizes, divider, symbol, draw style) |
| `entry/src/main/ets/viewmodel/ThemeViewModel.ets` | Singleton with `@Trace currentType`, `setTheme`, `cycleTheme` |
| `entry/src/main/ets/navigation/NavigationService.ets` | Singleton `NavPathStack`, `Page.SHOWCASE_PAGE` |
| `entry/src/main/ets/components/` | `ThemedCard` (rebuilds its draw modifier on theme change); `ThemedButton` is defined but not used |
| `entry/src/main/resources/base/element/color.json` | Per-theme color tokens (`sport_*`, `casual_*`, `formal_*`) |

## How theming works

- Components read `ThemeViewModel.getInstance().theme`; changing `currentType` re-renders every reader. Modifiers are plain objects, so they are recreated with the new theme (inline in `Home.ets`, via `@Monitor('theme')` in components).
- `ThemedDrawModifier` gets `DrawContext.size` in vp and converts with `uiContext.vp2px` before drawing; keep that when adding shapes.
- To add a theme: add a `ThemeType`, a definition in `ThemeRepository` (also in `getAllTypes`), the color tokens and a `theme_*` string. The divider is hidden after `ThemeType.Formal`, which assumes Formal is last.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK API 20); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Theme values live in `ThemeRepository` and `color.json`; do not hard-code colors in pages.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.

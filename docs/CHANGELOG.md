# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.9.3] - 2026-12-13](#193---2026-12-13)
- [[1.9.2] - 2026-11-25](#192---2026-11-25)
- [[1.9.1] - 2026-11-24](#191---2026-11-24)
- [[1.9.0] - 2026-11-23](#190---2026-11-23)
- [[1.8.0] - 2026-11-17](#180---2026-11-17)
- [[1.7.0] - 2026-11-17](#170---2026-11-17)
- [[1.6.0] - 2026-11-16](#160---2026-11-16)
- [[1.5.1] - 2026-11-16](#151---2026-11-16)
- [[1.5.0] - 2026-11-13](#150---2026-11-13)
- [[1.4.4] - 2026-10-30](#144---2026-10-30)
- [[1.4.3] - 2026-10-25](#143---2026-10-25)
- [[1.4.2] - 2026-10-21](#142---2026-10-21)
- [[1.4.1] - 2026-10-20](#141---2026-10-20)
- [[1.4.0] - 2026-10-13](#140---2026-10-13)
- [[1.3.0] - 2026-10-13](#130---2026-10-13)
- [[1.2.0] - 2026-10-13](#120---2026-10-13)
- [[1.1.9] - 2026-10-13](#119---2026-10-13)
- [[1.1.8] - 2026-10-09](#118---2026-10-09)
- [[1.1.7] - 2026-09-27](#117---2026-09-27)
- [[1.1.6] - 2026-09-24](#116---2026-09-24)
- [[1.1.5] - 2026-08-24](#115---2026-08-24)
- [[1.1.4] - 2026-08-19](#114---2026-08-19)
- [[1.1.3] - 2026-08-19](#113---2026-08-19)
- [[1.1.2] - 2026-08-19](#112---2026-08-19)
- [[1.1.1] - 2026-08-18](#111---2026-08-18)
- [[1.1.0] - 2026-08-04](#110---2026-08-04)
- [[1.0.15] - 2026-07-29](#1015---2026-07-29)
- [[1.0.14] - 2026-07-29](#1014---2026-07-29)
- [[1.0.13] - 2026-07-16](#1013---2026-07-16)
- [[1.0.12] - 2026-07-09](#1012---2026-07-09)
- [[1.0.11] - 2026-07-03](#1011---2026-07-03)
- [[1.0.10] - 2026-06-13](#1010---2026-06-13)
- [[1.0.9] - 2026-04-14](#109---2026-04-14)
- [[1.0.8] - 2026-04-14](#108---2026-04-14)
- [[1.0.7] - 2026-04-01](#107---2026-04-01)
- [[1.0.6] - 2026-03-31](#106---2026-03-31)
- [[1.0.5] - 2026-03-23](#105---2026-03-23)
- [[1.0.4] - 2026-03-12](#104---2026-03-12)
- [[1.0.3] - 2026-03-12](#103---2026-03-12)
- [[1.0.2] - 2026-03-12](#102---2026-03-12)
- [[1.0.1] - 2026-03-12](#101---2026-03-12)
- [[1.0.0] - 2026-03-11](#100---2026-03-11)

## [Unreleased]

### Documentation

- REQ-RUNTIME-004: new "Runtime settings" section in docs/CONFIGURATION.md. None of the settings is DB-capable: they
  are compile-time wiring (services, routes, assets, theme) or security and privacy controls (`icon_sets`, `source`,
  `use_iconify_collection`, the CSP nonce and `iconify_http_timeout`, the bound on an outbound call to the fixed Iconify
  host), so the bundle has no settings port and no `runtime_settings` option. No code change.

## [1.9.3] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

[1.9.3]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.9.3

## [1.9.2] - 2026-11-25

### Fixed

- **The Emoji tab no longer pushes the page content down** (Beacon report 2026-11-25, WikiBundle page edit). The Icons tab opens a floating panel, but the Emoji tab drew its search, filters and grid in the normal flow, so every field and button below the picker moved down while it was open (and on page load when the value was an emoji). The Emoji tab now works like the Icons tab: a trigger button (the selected emoji and its name, or "No emoji selected") opens a floating panel (`.icon-selector-emoji-panel`, laid out like `.icon-selector-panel`: same anchor, width, `--icon-selector-panel-z` and maximum height with internal scroll). It closes on Escape (focus back to the trigger), on an outside click, on a pick (focus back to the trigger) and when the tab changes. No host CSS is needed. The emoji trigger and panel have their own classes, so host selectors for `.icon-selector-trigger` / `.icon-selector-panel` still match the icon part only.
- **Panels are no longer clipped by their container, and open upwards when there is no room below** (audit ZBM-L3). While open, the icon panel and the emoji panel are manual popovers in the top layer (Popover API, Firefox included), so an ancestor with `overflow: hidden` (a UiKit `.nowo-ui-card`, a scroll box) no longer cuts them. Their `top` / `left` / `width` are written through the CSSOM (`element.style.setProperty`, allowed by a strict `style-src`, unlike `style` attributes) and follow scrolls and resizes; they are removed when the panel closes, so a closed widget still has no `style` attribute. Without the Popover API the panel keeps the `position: absolute` layout. When the panel does not fit below the field and there is more room above, it opens above the trigger (`data-icon-selector-placement="above"`). The panels are capped at `--icon-selector-panel-max-height` (new token, default `min(32rem, 85vh)`) and scroll inside beyond it.
- **Turbo Drive cache snapshots** (audits ZBC-D-I3, ZBM-L1, ZBM-L2, ZBM-I3). Turbo caches a clone of the page before leaving it; the clone kept the "initialised" markers but not the listeners or Tom Select instances, so its widgets stayed inert on a back/forward restore. The widgets are now disposed on `turbo:before-cache` (the cached markup goes back to its server-rendered state) and set up again on `turbo:load` and `turbo:frame-load` (idempotent), which also covers a frame navigation promoted to a visit (`data-turbo-action="advance"`), where the page stays on screen. The hooks are registered once per page by the script (Option A) and by the first widget the Stimulus controller connects (Option B). A Turbo preview (`html[data-turbo-preview]`) is not initialised by either path. The Stimulus controller's `disconnect()` now disposes whatever widget is on the element, also one set up again by these hooks.
- **Emoji trigger a11y / tab switch** (audit ZBM-I1, ZBM-I2). The emoji trigger has `aria-haspopup="true"` like the icon trigger; switching to the Emoji tab with the keyboard closes an open icon panel through its widget, so its placement tracking stops too.

[1.9.2]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.9.2

## [1.9.1] - 2026-11-24

### Fixed

- **Script loaded twice initialises once** (REQ-ASSETS-005 once-guard). When `icon-selector.js` runs more than once on a page (two `<script>` tags, Turbo, a fragment that re-adds the tag), only the first copy boots: one `📦 [icon-selector] script loaded` console line, one `window.NowoIconSelector` object, one discovery pass and one MutationObserver. Before, every copy logged its own line, replaced `window.NowoIconSelector` and started another observer. The logger remembers announced names per page in `globalThis.__nowoScriptBanners` (the registry UiKit uses too; a clobbered global falls back to a module-scope set and never throws), and the entry claims the page through `globalThis.__nowoIconSelectorBooted`. Covered by Vitest (`logger-once.test.ts`, `icon-selector-boot.test.ts`) and a browser test that adds the script twice more under the strict CSP (`tests/E2eCsp/playwright/tests/once-guard.spec.ts`).
- **Turbo Drive visits after the once-guard** (audit ZBC-L2). Turbo Drive replaces `<body>` on each visit and the script it re-executes in the new body is a no-op since the once-guard, so the MutationObserver bound to the old body left the new widgets uninitialised. A shallow observer on the children of `<html>` now moves the body observer to the new `<body>` and initialises its widgets. A browser test swaps in a fetched `<body>` twice and expects every widget initialised and still one console line.

### Changed

- CI: new `TypeScript (Vitest + asset build)` job runs the Vitest suite with its coverage thresholds and checks that `pnpm run build` reproduces the committed assets and `build-info.json` (audit ZBC-I4). CI only.
- Code style: `@PER-CS` + `@PER-CS:risky` replace `@PSR12` (REQ-CS-009); the Flex-managed demo `config/bundles.php` and `config/reference.php` are excluded from the fixer. No file changed.
- Dependencies (dev / demo locks only, REQ-SEC-004): root lock `symfony/ux-icons` 2.36.3, `twig/twig` 3.31.1, `twig/extra-bundle` 3.31.0; demo lock also `symfony/http-client` 8.1.11, `symfony/mime` 8.1.10, `twig/html-extra` 3.31.1, `symfony/ux-icons` 3.8.1 (`composer audit --locked` clean). No constraint change.
- `specs/001-baseline`: the code inventory maps every tracked `src/` file (72/72) and the spec gains FR-ICONSRC-001, FR-THEME-001, FR-EMOJI-001..003 and FR-TWIG-003 (REQ-SPECKIT-001, REQ-SPECKIT-003). README coverage figures updated.

[1.9.1]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.9.1

## [1.9.0] - 2026-11-23

### Changed

- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The background-load page's inline script moved to `public/demo-background.js`. Demo only, no bundle change.
- **Console**: the script-loaded line of `icon-selector.js` now reads `📦 [icon-selector] script loaded, build: 2026-11-23 14:05 UTC`: a readable UTC build time instead of the opaque source hash. The time comes from the committed `build-info.json` (`{sourceHash, builtAt}`): the source hash stays the change detector, `builtAt` is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no git date).

### Added

- **Console**: quiet switch for the script-loaded line: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing. The default is unchanged.

[1.9.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.9.0

## [1.8.0] - 2026-11-17

Target: 1.8.0 (Beacon / WikiBundle feedback on the page icon picker).

### Added

- **`theme` option** (bundle configuration and per field): `uikit` draws the picker from the UiKit design tokens
  (`--nowo-ui-surface`, `--nowo-ui-text`, `--nowo-ui-muted`, `--nowo-ui-border`, `--nowo-ui-primary`, `--nowo-ui-radius`
  ...) with CSS system colours (`Canvas`, `CanvasText`, `GrayText`) as fallbacks and no Bootstrap class; `bootstrap`
  keeps the 1.7 markup; `auto` (default) is `uikit` when `NowoUiKitBundle` is registered, else `bootstrap`. The UiKit
  theme follows dark mode through `prefers-color-scheme` and UiKit's `data-theme="dark|light"`. The widget carries
  `data-icon-selector-theme-value`; every part has a semantic `icon-selector-*` class and `--icon-selector-*` custom
  properties hosts can override.
- **Neutral picker class** `icon-selector-picker-widget` on the set-up picker of both widgets, whatever the icon
  source; `icon-selector-iconify-widget` and `icon-selector-widget-dropdown` stay as aliases for host CSS.
- **Translated filter texts**: "All", "Category:", and the accessible names of the set / category button groups
  (`filter.*` keys, 7 locales) instead of hard-coded English; the server passes every picker text to the browser in
  `data-icon-selector-labels`.
- Trigger `aria-haspopup` / `aria-expanded`, icon buttons `aria-pressed` and an accessible name, Escape closes the panel
  and gives the focus back to the trigger; the panel search box has an accessible name.

### Fixed

- **Raw translation keys with a host `translation_domain`** (Beacon, WikiIconPickerType): the trigger, the search box,
  the loading skeleton and the emoji labels were looked up in the field's domain and showed `search_placeholder`. The
  picker's own texts now always come from `NowoIconSelectorBundle`; only a `placeholder` / `search_placeholder` the host
  passes (a value other than the bundle key) is translated in the field's domain (or printed as is with
  `translation_domain: false`). The texts are resolved in `IconSelectorType`, so every shipped form theme gets them.
- **A submit while the picker loads was lost** (Beacon: the page form's Save button sits outside the `<form>` and names
  it with `form="…"`): the form guard disabled only the buttons inside the form and silently cancelled any other
  submit. It now disables every button of the form (`form.elements`, including outer ones), holds a submit made
  meanwhile and sends it again with the same submitter once the widget is ready; a widget whose set-up fails, or that
  is not ready after 10 s, no longer holds the form.
- **Search results overwritten by the first page of icons**: when the search box was used before the first SVG batch
  arrived, the older render could replace the filtered grid; each render now discards results of an older one.
- **No inline styles at all**: the widgets no longer set `element.style` (panel position and visibility, icon box
  sizes, emoji tab colours, emoji grid layout); everything is in `icon-selector.css` and the state is carried by the
  `hidden`, `aria-selected` and `aria-pressed` attributes. The JavaScript no longer contains Bootstrap fallback colours
  (`#ced4da`, `#6c757d`).
- The icon trigger shows the placeholder (not `emoji:…`) when the stored value is an emoji.

### Changed

- The trigger of the grid / search picker shows the `placeholder` text ("Choose icon...") instead of the search
  placeholder when nothing is selected.
- The loading spinner uses `currentColor` instead of fixed grey borders.

[1.8.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.8.0

## [1.7.0] - 2026-11-17

### Added

- **`source` option** (`iconify` | `bundle` | `ux_icons_local`, enum, default `null`): where the picker reads its icon
  list and SVG previews from. With `bundle` and `ux_icons_local` the **browser** fetches nothing but the bundle
  endpoints (`/api/icon-selector/config`, `/icons`, `/icons/svg`). This is a browser guarantee: with `bundle` and
  `ux_icons.iconify.on_demand: true`, the **server** still fetches icons that are not on disk from Iconify. `null` resolves to `iconify` when
  `use_iconify_collection` is `true`, else to `bundle`. The config endpoint now returns `source`, and `iconify_base`
  is `null` unless the source is `iconify`.
- **`ux_icons_local` source**: the picker offers only the SVG files committed under the Symfony UX Icons directory
  (`assets/icons/<prefix>/<name>.svg` → `<prefix>:<name>`), limited to the prefixes of `icon_sets` (and of the field
  option `icon_prefixes`). Submitted ids outside that list are refused without asking the icon renderer, so no
  on-demand fetch is triggered. New option **`ux_icons_dir`** (default: `ux_icons.icon_dir`, else
  `%kernel.project_dir%/assets/icons`). The directory is read per call (no state kept between requests in worker mode).
- **`icon-selector.css`**: the widget styles (Tom Select styles, field skeleton, icon boxes) are now a stylesheet
  asset next to `icon-selector.js`. New option **`include_stylesheet`** (default `true`): the form themes link it with
  `<link rel="stylesheet">` (asset package `nowo_icon_selector`); set `false` when your layout loads it.
- Warning for sets without a static list (only `heroicons`, `bootstrap-icons`, `lucide` and `tabler` have one)
  while the source is `bundle`: container compiler log at build time (once, not on every request).
- **`stylesheet_nonce` option** (default `false`, opt-in): the stylesheet `<link>` carries the CSP nonce from the
  `csp_nonce` request attribute (HttpHardening convention), else from NelmioSecurityBundle `getNonce('style')`. Off by
  default because asking Nelmio creates a style nonce, which makes browsers ignore `'unsafe-inline'` page-wide.
- Strict-CSP browser test (`tests/E2eCsp`, `make test-e2e-csp`, CI job *E2E strict CSP*): Playwright under
  `default-src 'self'; style-src 'self' 'nonce-…'; script-src 'self' 'nonce-…'; connect-src 'self'` asserts zero
  CSP violations and zero third-party requests for the `bundle` and `ux_icons_local` sources in the three modes.

### Changed

- **Default: no third-party requests from the browser.** With `use_iconify_collection: false` (the default) the
  browser no longer calls `api.iconify.design`; the icon list and the SVGs come from the bundle endpoints. To keep
  the full Iconify collections and search in the browser, set `source: iconify` (or `use_iconify_collection: true`).
- `IconSelectorConfigProviderInterface::getConfig()` shape gains `source` and `iconify_base` becomes `string|null`.
  The browser only contacts Iconify when `source` is `iconify` and `iconify_base` is non-empty.

### Fixed

- **Strict CSP (nonce-only `style-src`)**: `icon-selector.js` no longer injects a `<style>` element (the Tom Select
  CSS is extracted to `icon-selector.css`), the default form theme no longer emits an inline `<style>` block nor a
  `<noscript><style>` (replaced by `@media (scripting: none)` in the stylesheet), and the Tom Select option/item
  markup no longer carries `style=` attributes (classes instead). The server no longer passes a `style` attribute to
  the icon renderer (the sanitizer always removed it, so rendered icons are unchanged). Remaining dynamic styles use
  the CSSOM (`element.style`), which CSP allows.
- **Third-party requests despite `use_iconify_collection: false`** (all releases 1.0.0–1.6.0): the config endpoint
  always returned `iconify_base: https://api.iconify.design` and the browser widget used it for collections
  (`/collection?prefix=…`), search and SVG bodies whatever the configuration said. Signed-in pages leaked the
  visitor's IP, user agent and referrer to a third party and broke under `connect-src 'self'`.
- Bundle SVG endpoint results rendered by the grid widget: icons rendered by UX Icons without `xmlns` were dropped by
  the browser sanitizer (placeholder shown); the namespace is now added before sanitizing.
- SVG sanitizers (server `SvgSanitizer` and browser `svg-sanitizer.ts`): `fill`, `stroke`, `mask` and `clip-path`
  follow an allowlist grammar (a keyword such as `none`/`currentColor`, a hex colour, `rgb()`/`rgba()`/`hsl()`/`hsla()`
  with numeric arguments, or `url(#id)`); any backslash (CSS escapes such as `\75 rl(`) and any other function
  (`image-set()`, external `url()`) drop the attribute. On the server, `href`/`xlink:href` keep only a strict `#id`
  fragment (before, any value starting with `#` was kept).
- `ux_icons_local` directory scan: an unreadable subdirectory is skipped instead of failing every request; only
  `<dir>/<prefix>/` is walked for the allowed prefixes (real directories, no symlinks), and the icons-by-set listing
  uses one walk instead of one per set.
- The `nowo_icon_selector` asset package is only prepended when `symfony/asset` is installed; without the package the
  fallback stylesheet URL keeps the request base path.
- `tom_select`: a stored icon id that is no longer a choice stays the selected option (server-rendered and in Tom
  Select), so a re-save submits it (accepted, or refused with a form error) instead of silently clearing the field.
- Shipped `icon-selector.js` rebuilt; new `icon-selector.css`.

[1.7.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.7.0

## [1.6.0] - 2026-11-16

### Added

- **Emoji mode** (opt-in per field): `IconSelectorType` option `emoji: true` adds an accessible *Icons | Emoji* tab pair
  (ARIA tabs, roving focus in the emoji grid, search by CLDR name/keyword, category filter, skin-tone selector). Selected
  emoji are stored as `emoji:<grapheme>` (e.g. `emoji:🚀`), next to the existing `prefix:name` icon ids. Default unchanged.
- Bundled, versioned emoji dataset (Unicode Emoji 18.0 `emoji-test.txt` + CLDR 49 English annotations, Unicode License v3,
  see `src/Resources/emoji/LICENSE-UNICODE.txt`): `src/Resources/public/emoji-data.json` for the picker (static asset,
  no runtime CDN) and `src/Resources/emoji/emoji-data.php` for the server. Regenerate with `scripts/emoji/build-emoji-data.mjs`.
- Server-side validation: with `emoji: true` a submitted `emoji:` value is accepted only when it is exactly one RGI emoji
  (fully- or minimally-qualified sequence: ZWJ sequences, skin tones, flags, keycaps, VS16), at most 64 bytes; text,
  control, bidi and invisible characters are rejected. Emoji values are never handed to the icon renderer.
- `EmojiIcon` constraint (`Nowo\IconSelectorBundle\Validator\Constraints\EmojiIcon`, option `emojiOnly`) for entities and
  DTOs (requires `symfony/validator`, now suggested).
- Twig helpers `nowo_icon_selector_render(value, attrs)` (function and filter), `nowo_icon_selector_is_emoji(value)` and
  `nowo_icon_selector_emoji_name(value)`: icons render through UX Icons + the SVG sanitizer, emoji as escaped text in
  `<span class="nowo-icon-emoji" role="img" aria-label="…">`.
- Port `EmojiCatalogInterface` (aliased to the immutable `EmojiCatalog`, loaded once — worker-safe with kernel reset off).
- Config `emoji_data_url` (default `null` = `/bundles/nowoiconselector/emoji-data.json?v=<emoji version>`) and field option
  `emoji_data_url`.
- Field option `icon_prefixes` (e.g. `['tabler']`): restricts the icon list, the submitted ids and the browser widgets to
  those prefixes (the restriction travels in the config URL fragment, never sent to the server).
- `tom_select` mode with `emoji: true` keeps a stored emoji as the selected `<option>` (re-saving no longer clears it),
  and the Tom Select initial-value loader never asks Iconify for `emoji:` values or ids outside `icon_prefixes`.
- Translations for the emoji picker labels and validation messages (en, es, fr, de, it, pt, nl).
- Demo page `/{locale}/demo/emoji`; the saved value is shown with `nowo_icon_selector_render()`.

[1.6.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.6.0

## [1.5.1] - 2026-11-16

### Security

- SVG sanitization (server `SvgSanitizer` and browser `svg-sanitizer.ts`): only allowlisted elements, allowlisted attributes and text are kept. Processing instructions, comments, CDATA sections and doctypes are now removed; entity references are removed from text, and the server writes attribute values back in their expanded (validated) form; before, some of them were passed through and could be reinterpreted when the sanitized SVG was inserted into the page. `<title>` and `<desc>` keep text only, and elements outside the SVG namespace are dropped. The browser sanitizer now builds its output from the sanitized tree with explicit escaping instead of `XMLSerializer`. Affects the server sanitizer up to 1.5.0 and the Iconify browser sanitizer from 1.3.0 to 1.5.0. Shipped `icon-selector.js` rebuilt.

### Changed

- Development: `jsdom` added as a dev dependency for a Vitest suite that inserts sanitized SVG with `innerHTML` (spec-compliant HTML parser).
- Spec Kit: `specs/001-baseline/code-inventory.md` maps the three 1.5.0 service interfaces (47/47 files) (REQ-SPECKIT-001/003)
- README: Tests and coverage marks Python as N/A (REQ-TEST-007)
- CI: Dependabot npm updates for the bundle assets (`/`) and `demo/symfony8/e2e` (REQ-GH-002)

[1.5.1]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.5.1

## [1.5.0] - 2026-11-13

### Added

- **Ports (REQ-ARCH-001 rules 1 and 5):** `Service\IconCatalogInterface`, `Service\IconSelectorConfigProviderInterface` and `Service\SvgSanitizerInterface`. `IconListProvider`, `IconSelectorConfigProvider` and `SvgSanitizer` implement them, the interfaces are aliased in the container, and `IconSelectorType` and the three API controllers depend on the interfaces, so a host can serve its own catalogue by overriding one alias. Strictly additive; class service ids and defaults unchanged.
- `docs/ARCHITECTURE.md`: SPI table and a "Standard Symfony and DDD hosts" section. Tests: alias override through the container, and a plain-DTO form bound to a host catalogue.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015)

### Tests

- Tests: kept-alive worker test `WorkerKeptAliveKernelTest` (one kernel or one kept set of services, never reset, 1,200 alternating iterations, memory bound) and `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed for v1.4.4; no runtime change.

[1.5.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.5.0

## [1.4.4] - 2026-10-30

Bundle routes are opt-in again: controllers are no longer autoconfigured, so a host's routing.controllers import does not expose them (REQ-SF-004 rule 7). See [UPGRADING](UPGRADING.md#to-144).

### Security

- **API routes registered without the route import:** on Symfony >= 7.3 the `#[Route]` attributes on the autoconfigured `IconListController`, `IconConfigController` and `IconSvgController` services gave them the `routing.controller` tag, so the host's default `controllers: { resource: routing.controllers }` exposed `/api/icon-selector/icons`, `/api/icon-selector/icons/svg` and `/api/icon-selector/config` even when the host never imported `@NowoIconSelectorBundle/Resources/config/routes.yaml` (ignoring any prefix set on that import). The controller services are no longer autoconfigured (explicit `controller.service_arguments` tag); the routes exist only through the documented import (REQ-SF-004 rule 7). Unauthenticated endpoints, public by design (no sensitive data), but now only exposed when the host opts in. Regression test with a kernel that only loads `routing.controllers`.

### Changed

- Docs: USAGE states that host and demo forms are Symfony Form Types rendered with `form_start` / the `not child.rendered` child loop / `form_end`, and that raw `<form>` / `<input>` must not be reintroduced; `check-no-raw-html-form` enforces it in `release-check` (REQ-TWIG-005 rule 9).
- Developer tooling: `check-no-raw-html-form` allowlists the eleven shipped form themes file by file instead of the whole `src/Resources/views/Form/` directory, so any new raw control (even in a new file there) fails `release-check` (REQ-TWIG-005 rule 10).

[1.4.4]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.4.4

## [1.4.3] - 2026-10-25

Reproducible JS bundle: the build stamp is a hash of the sources instead of the build time. See [UPGRADING](UPGRADING.md#to-143).

### Changed

- **Assets:** reproducible bundle build. `__ICON_SELECTOR_BUILD_TIME__` now holds a build id (a hash of the TypeScript/CSS sources and `pnpm-lock.yaml`) instead of the build time, so rebuilding unchanged sources (`make assets`, `make release-check`) no longer rewrites the committed JS; the console line reads `script loaded, build: <id>`.
- Demo: `icon_demo/_background_fragment.html.twig` renders the form through the child loop instead of `form_row(form.icon)`, and the `icon_demo/show.html.twig` loop skips already-rendered children (REQ-TWIG-003).

[1.4.3]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.4.3

## [1.4.2] - 2026-10-21

Release-check chain, translation key parity, autoconfigured services, CI coverage gate, demo smoke workflow. See [UPGRADING](UPGRADING.md#to-142).

### Changed

- `release-check` runs sequentially, starts with `ensure-up` and adds `check-no-raw-html-form` and `validate-translations` (REQ-MAKE-002).
- `validate-translations` no longer calls the missing `bin/console`: it checks key parity across the seven locales (`.scripts/check-translation-key-parity.py`) and parses the YAML with Symfony Yaml (REQ-MAKE-004).
- Services: the Twig extension and the form type rely on autoconfigure, the API controllers on autowiring (no manual tags or argument wiring) (REQ-SF-003).
- CI: the coverage job fails below 99% PHP line coverage (REQ-TEST-003); new `Demo smoke` workflow (`make demo-smoke`, tags / weekly / manual) (REQ-TEST-011).
- Demo: `release-check` starts the demos and runs `update-bundle` first (REQ-DEMO-007); `update-bundle` uses non-interactive `exec -T`; the smoke follows redirects and requires a final HTTP 200 and reads PORT from `.env.example` when `.env` is missing; `make up` prints the canonical "Demo started at" line after the app answers (REQ-DEMO-005); `.pnpm-store/` ignored (REQ-GITIGNORE-003).

### Fixed

- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

[1.4.2]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.4.2

## [1.4.1] - 2026-10-20

Dependency refresh (bundle and demos), php-cs-fixer ParallelConfig(2). See [UPGRADING](UPGRADING.md#to-141).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — README documentation list order, CONTRIBUTING Cursor Agent settings and post-release-commit trailer check, CODEOWNERS / pull request / issue templates cleaned up, `demo/README.md`, demo compose project name `icon-selector-bundle-demo-symfony-8`, demo `.env.example` comments, doc TOCs, Spec Kit inventory refresh (44/44).

[1.4.1]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.4.1

## [1.4.0] - 2026-10-13

### Fixed

- `docs/SECURITY.md` summary table no longer mentions the SVG regex fallback removed in 1.2.0 (the sanitizer fails closed).
- Form themes (direct/search/tom_select, all 11 themes): the wrapper `<div>` and the inner `<input>`/`<select>` no longer share the field id — the wrapper is now `id="<field id>_icon_selector"` and the field id belongs to the control the label targets. The inner control no longer repeats the form `attr` (it used to get `data-controller="icon-selector icon-selector"`, the `icon-selector-widget` class and duplicate `id`/`name` attributes); `data-controller` and the `icon-selector-widget` class are added only once (also by `IconSelectorType::buildView()`).
- Accessibility: the picker (`data-icon-selector-target="picker"`) is no longer `aria-hidden="true"` once the trigger button and panel are rendered inside it (the attribute was removed from the themes and is dropped by the script on setup, for custom themes); decorative SVGs in the trigger are `aria-hidden`.
- Iconify mode: when the Iconify `/collection` requests fail (HTTP 429, network error, CORS) the widget falls back to the bundle icon list (`/api/icon-selector/icons`, i.e. the server-side Iconify list or the static default list) and to the bundle SVG endpoint for icons Iconify cannot serve. When no list can be loaded at all, the trigger is still rendered and the panel shows a translated empty state (`no_icons`, new key in the 7 bundled languages, always read from the `NowoIconSelectorBundle` domain; `data-icon-selector-empty-text`) instead of leaving the field without a control. Shipped `icon-selector.js` rebuilt.

[1.4.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.4.0

## [1.3.0] - 2026-10-13

### Security

- Iconify mode: icon bodies fetched from `api.iconify.design` are now sanitized in the browser before being injected via `innerHTML` (new `svg-sanitizer.ts`: XML `DOMParser`, element/attribute allowlist mirroring the server `SvgSanitizer`, `href`/`url()` limited to `#fragment`, fail closed on malformed markup); dimensions from the API are coerced to numbers. Shipped `icon-selector.js` rebuilt.

### Fixed

- Twig templates pass `composer twig:lint` again (unquoted `class` hash key, trailing commas; 22 errors).

### Changed

- Development: `vitest` and `@vitest/coverage-v8` upgraded to 4.x, `happy-dom` to 20.x and `vite` to 8.x (required by vitest 4; build output is equivalent). The Tom Select constructor mock now uses a `function` implementation.

[1.3.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.3.0

## [1.2.0] - 2026-10-13

### Security

- `SvgSanitizer` now fails closed: markup that cannot be parsed as an XML document with an `<svg>` root returns `''` instead of going through a best-effort regex cleanup (which could miss unquoted handlers such as `<svg onload=alert(1)>`).
- Tom Select mode only preloads/renders icons that are part of the field `choices`; an arbitrary submitted value is no longer passed to the icon renderer (which could trigger on-demand Iconify fetches).

### Changed

- Minimum Symfony version raised from 6.0 to **6.4** (`^6.4 || ^7.0 || ^8.0`): the controllers use `Symfony\Component\Routing\Attribute\Route` (6.2+). CI now also tests Symfony 6.4.
- `symfony/ux-icons` constraint fixed to existing releases: `^2.17 || ^3.0` (there is no 1.x).

[1.2.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.2.0

## [1.1.9] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Repository: `.twig-cs-fixer.cache` is now git-ignored.

[1.1.9]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.9

## [1.1.8] - 2026-10-09

### Changed

- Dev dependencies (Dependabot + lock refresh): PHPStan 2.3.1 (+ phpunit/symfony extensions 2.1), PHPUnit 11.5.57, Rector 2.7.0, `igor-php/igor-php` 0.10.1, `nowo-tech/phpstan-frankenphp` 1.2.3; Twig 3.30.0.
- Demo (Symfony 8): Twig 3.30.0, `twig/extra-bundle` 3.29.0, HotReloadBundle 1.5.5, TwigInspectorBundle 1.1.7; regenerated `config/reference.php`.

[1.1.8]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.8

## [1.1.7] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.1.7]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.7

## [1.1.6] - 2026-09-24

### Fixed

- **FrankenPHP worker mode (no `kernel.reset`):** `IconSelectorType` wraps its choice loader and value callback with `ChoiceList::loader()` / `ChoiceList::value()` (keyed by the effective icon sets and a hash of the choices), so Symfony's `form.choice_list_factory.cached` reuses one list and one view per distinct icon list instead of caching a new, never reused view on every render.
- **Iconify fallback:** `IconifyCollectionLoader` now sets real cache lifetimes (24 h on success, `FAILURE_CACHE_TTL` = 5 min for failed, non-200 or empty responses) instead of passing `86400` as the stampede-protection `beta` argument (which left entries without expiry), and `IconListProvider` falls back to the static icon list when a collection comes back empty.

### Documentation

- **FrankenPHP worker audit:** [`docs/FRANKENPHP-WORKER-AUDIT.md`](docs/FRANKENPHP-WORKER-AUDIT.md) — full scenario B (no reset) review; W-01 and W-02 resolved.
- Spec baseline: `FR-WORKER-001` / `FR-WORKER-002` for cacheable choice lists and Iconify failure TTL.

### Notes

- **No API or configuration changes** for integrators unless noted above.
- Worker audit: safe under FrankenPHP worker with kernel **not** reset between requests (scenario B). See [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md).

[1.1.6]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.6

## [1.1.5] - 2026-08-24

### Changed

- Raise minimum PHP to **8.2** and sync README badge (REQ-SF-001).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.1.5]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.5

## [1.1.4] - 2026-08-19

### Security

- **Flex recipe:** ship `security_nowo_icon_selector.yaml` access rules (REQ-SEC-004). Prefer **`^1.1.4`** over `v1.1.3`.

## [1.1.3] - 2026-08-19

### Security

- **Flex recipe:** `security.access_control` for icon selector routes (REQ-SEC-004).

## [1.1.2] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

[1.1.2]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.2

## [1.1.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.1.1]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.1

## [1.1.0] - 2026-08-04

### Added
- **REQ-TWIG-004:** require `twig/extra-bundle` + `twig/string-extra`; `make check-twig-extra` in `release-check`; demos register `TwigExtraBundle`.
- **Twig-CS-Fixer:** `vincentlanglet/twig-cs-fixer`, `.twig-cs-fixer.php`, `composer twig:lint` / `twig:fix`.

[1.1.0]: https://github.com/nowo-tech/IconSelectorBundle/releases/tag/v1.1.0

## [1.0.15] - 2026-07-29

### Added

- **REQ-CS-005:** `phpstan.neon.dist` includes `nowo-tech/phpstan-frankenphp` `ruleset-classic` and `ruleset-worker` (dev dependency was already present in 1.0.14).

### Fixed

- **PHP CS Fixer:** Style alignment in `IconifyCollectionLoader` and its unit test.

### Documentation

- [UPGRADING.md](UPGRADING.md): 1.0.15 notes.
- [RELEASE.md](RELEASE.md): release target **1.0.15**.

## [1.0.14] - 2026-07-29

### Added

- **Named asset package** `nowo_icon_selector` (`base_path` `/bundles/nowoiconselector`) registered via Framework prepend; prefer `asset('icon-selector.js', 'nowo_icon_selector')`.
- **Config** `iconify_http_timeout` (float, default `15.0`) for Iconify collection HTTP timeouts.
- **Frontend disposers**: widgets / Tom Select / Stimulus container init return cleanup (`destroy` / disposer) so FrankenPHP worker / Turbo re-entry does not leak listeners or polls.
- **Tooling**: `make coverage-check` (≥99% PHP lines), `make check-open-prs`, `make demo-smoke`, Compose V2-aware `COMPOSE_BIN`, optional open-PR gate in `release-check`.
- **Dev**: `nowo-tech/phpstan-frankenphp` for FrankenPHP-aware static analysis.

### Fixed

- **SvgSanitizer**: Correctly strips unsafe `xlink:href` / external `href` on `<use>` and keeps safe `#fragment` references (namespaced attribute removal via `removeAttributeNS`).
- **IconifyCollectionLoader**: Catches HTTP failures, logs warnings, and returns an empty list instead of letting exceptions break the request.
- **IconSvgController**: Trims and filters empty string IDs from JSON POST body.

### Changed

- **`nowo_icon_selector_asset_path()`**: Returns a **relative filename** only (path traversal still rejected). Pair it with the named asset package (see UPGRADING).
- **Demo Symfony 8**: Entrypoint selects classic vs worker via `FRANKENPHP_MODE` (default `worker`).
- **CI / PHPUnit**: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0`.

### Updated

- **Dev dependencies**: `nowo-tech/phpstan-frankenphp` **1.0.1**; refreshed lock files (php-cs-fixer **3.95.17** among others).

### Documentation

- README FrankenPHP-friendly badge/image; INSTALLATION / USAGE / SECURITY / CONFIGURATION updated for assets package and `iconify_http_timeout`.
- TOC sections added to changelog, upgrading, and several docs.

## [1.0.13] - 2026-07-16

### Removed

- **Demo Symfony 7**: Dropped `demo/symfony7`. The FrankenPHP demo now lives only under `demo/symfony8` (host port **8011**). Runtime support for Symfony 7 applications is unchanged (`composer.json` still allows `^7.0`).

### Added

- **REQ-GIT-001**: Scripts and CI job to reject Cursor `Co-authored-by` trailers (`.scripts/check-no-cursor-coauthor.sh`, `.githooks/commit-msg`, CI `git-hygiene` job, [`docs/GITHUB_CI.md`](docs/GITHUB_CI.md)).
- **Code of Conduct**: [`CODE_OF_CONDUCT.md`](../CODE_OF_CONDUCT.md) (Contributor Covenant) linked from README and CONTRIBUTING.

### Changed

- **Demo Makefile / docs**: Aggregator and FrankenPHP docs target Symfony 8 only (`make -C demo/symfony8 up`).
- **release-check**: Runs `check-no-cursor-coauthor` before the rest of the QA pipeline.

### Tests

- Expanded unit coverage for Tom Select preloaded options (`IconSelectorType`), `SvgSanitizer` regex fallback, Twig paths pass, and bundle extension wiring.

### Updated

- **Dev dependencies**: Refreshed root and demo lock files (php-cs-fixer **3.95.15**, rector **2.5.7**).

### Documentation

- **README**, **DEMO-FRANKENPHP**, **CONTRIBUTING**, **RELEASE**: Aligned with single-demo layout and REQ-GIT-001 (`make setup-hooks`, re-check before push).

## [1.0.12] - 2026-07-09

### Added

- **Translations**: Bundled locale files for **German** (`de`), **French** (`fr`), **Italian** (`it`), **Dutch** (`nl`), and **Portuguese** (`pt`) in addition to existing English and Spanish.
- **GitHub Spec Kit**: [`docs/SPEC-KIT.md`](docs/SPEC-KIT.md), baseline spec [`specs/001-baseline/`](specs/001-baseline/), `.specify/` scaffolding, and Cursor Agent skills (`.cursor/skills/speckit-*`) for spec-driven feature work.

### Fixed

- **SvgSanitizer**: Replaced regex-only stripping with **DOM allowlist** sanitization (permitted SVG elements/attributes, strips `foreignObject`, unsafe `href` values, and event handlers). Regex fallback remains when XML parsing fails.

### Changed

- **Spec-driven development**: [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](docs/SPEC-DRIVEN-DEVELOPMENT.md) documents three layers (Spec Kit baseline, product behavior, `REQ-*` traceability) and product-focused user stories.
- **Demo Dockerfiles**: Install PHP **`intl`** extension alongside `zip` (Symfony translation/locale support in demo containers).

### Updated

- **Dev dependencies**: Refreshed root and demo `composer.lock` files (Twig **3.28.0**, php-cs-fixer **3.95.12**, and related patch releases).

### Documentation

- **README**: Lists new translation locales and links to [`SPEC-KIT.md`](docs/SPEC-KIT.md).
- **SECURITY.md**: Updated SvgSanitizer description to match DOM allowlist behaviour.

## [1.0.11] - 2026-07-03

### Added

- **CodeRabbit**: [`.coderabbit.yaml`](.coderabbit.yaml) and [`.github/workflows/coderabbit.yml`](.github/workflows/coderabbit.yml) for automated PR reviews (optional `CODERABBIT_API_KEY` repository secret for CLI reviews; GitHub App also supported).

### Fixed

- **Demo Makefiles**: `make update-deps` in Symfony 7/8 demos now defines `COMPOSE` and `SERVICE_PHP` before including the shared update-deps fragment (fixes `/bin/sh: run: not found` when running `make update-deps` or `make -C demo update-deps-all`).

### Changed

- **Package metadata**: `composer.json` homepage and support URLs now point to [`nowo-tech/IconSelectorBundle`](https://github.com/nowo-tech/IconSelectorBundle) (correct GitHub repository name).

### Updated

- **CI**: Bumped `actions/github-script` to **v9**, `codecov/codecov-action` to **v6**, and `softprops/action-gh-release` to **v3**.
- **Dev dependencies**: Refreshed root `composer.lock` and demo lock files (Symfony **7.4.14**, php-cs-fixer **3.95.11**, rector **2.5.2**, PHPStan patch releases, and related Symfony contracts).

### Documentation

- **CONFIGURATION.md**: Fixed link to [SelectAllChoiceBundle](https://github.com/nowo-tech/SelectAllChoiceBundle) repository.

## [1.0.10] - 2026-06-13

### Added

- **Documentation**: [`docs/SPEC-DRIVEN-DEVELOPMENT.md`](docs/SPEC-DRIVEN-DEVELOPMENT.md) — spec-driven development overview, user stories, and `REQ-*` traceability for maintainers.

### Fixed

- **release-check (demos)**: Demo `release-check` no longer invokes undefined `composer test-coverage` (demos have no PHPUnit suite); it runs **`release-verify`** HTTP smoke only.
- **Demo healthcheck**: `release-verify` and `verify-*` accept HTTP **2xx/3xx** (not only 200), matching `make up` behaviour when the homepage redirects (e.g. 302). Healthchecks retry curl for up to ~30s after each demo starts.

### Changed

- **Demo smoke tests**: `make test` / `make test-coverage` in Symfony 7/8 demos run `lint:yaml` + `about` instead of Composer test scripts.
- **Docker dev**: Bundle `docker-compose.yml` sets `GIT_CONFIG` `safe.directory=/app` so Composer in the container avoids dubious-ownership warnings and detects the package version from git.
- **Makefile**: `release-check-demos` now fails on demo errors (removed silent `|| true`); added shared `update-deps` include (`REQ-MAKE-008`).
- **CI**: Matrix expanded to Symfony **7.4** and **8.1** (with PHP exclusions for unsupported pairs).
- **Demos**: Refreshed demo lock files, docker-compose env, Symfony config (`csrf`, `property_info` on Symfony 7), and generated `reference.php` files.

### Updated

- **Dev dependencies**: Refreshed root `composer.lock`.

## [1.0.9] - 2026-04-14

### Updated

- **Demos**: Refreshed `demo/symfony7/composer.lock` and `demo/symfony8/composer.lock` (Symfony 8 lock also updated for the bundled `nowo-tech/icon-selector-bundle` path/dev reference).
- **Frontend dev tooling**: Bumped `@types/node` to **20.19.39**; refreshed `pnpm-lock.yaml`.
- **Published script**: Regenerated `src/Resources/public/icon-selector.js` from the current build pipeline.

### Changed

- **Demo Symfony 8**: `config/reference.php` aligned with PHP-CS-Fixer expectations (`declare(strict_types=1);` where applicable for generated config reference).

## [1.0.8] - 2026-04-14

### Changed

- **Dependencies**: `symfony/ux-icons` is now allowed at **^3.0** in addition to ^1.0 and ^2.0, so Composer can resolve stacks that pin UX Icons 3 (for example with Symfony 8) together with other bundles that already require `^2.0 || ^3.0`.

## [1.0.7] - 2026-04-01

### Added

- **Contributor tooling (repository only)**: `.cursorignore` and `.cursor/rules/*.mdc` with guidelines for PHP, Twig, frontend assets, tests, and documentation. These paths are excluded from the Composer package archive and do not affect runtime apps.

### Changed

- **PHPDoc**: Expanded class and method documentation on `NowoIconSelectorBundle` and `TwigPathsPass`.

### Fixed

- **TypeScript**: `IconSelectorWidget` now types `triggerEl` as `HTMLButtonElement` so `triggerEl.type = 'button'` type-checks (fixes TS2339 with strict DOM typings). Rebuilt `src/Resources/public/icon-selector.js`.

### Updated

- **Dev dependencies**: Refreshed `composer.lock` during release QA (Symfony 7.4.x and PHPStan patch bumps in require-dev).

## [1.0.6] - 2026-03-31

### Added

- **Scrutinizer**: Added `.scrutinizer.yml` with PHP/coverage checks and Node test execution.
- **Coverage summaries in Makefile**: `make test-coverage` now prints the global PHP lines coverage via `.scripts/php-coverage-percent.sh`, and `make test-ts` prints the global TS conservative coverage via `.scripts/ts-coverage-percent.sh`.

### Changed

- **Compatibility ranges**: Expanded support to **PHP `>=8.1 <8.6`** and Symfony components **`^6.0 || ^7.0 || ^8.0`** (runtime and dev requirements).
- **Demo UX (make up)**: Symfony 7/8 demo Makefiles now print `Demo started at: http://localhost:<PORT>` once HTTP is ready.

### Documentation

- **README** — FrankenPHP demos: default **`APP_ENV=dev`** uses **Caddyfile.dev** (no worker); worker mode documented as production-style. **Host ports** 8010 (symfony7) / 8011 (symfony8) clarified. **`icons_api_path`** and **`debug`** summarized in the configuration section.
- **CONFIGURATION.md** — **`icons_api_path`**: documents fixed routes (`/icons`, `/icons/svg`, `/config`), client derivation of the config URL, and that the value must match the served routes.
- **DEMO-FRANKENPHP.md** — Example `bundles.php` aligned with **demo/symfony8** (formatting).

## [1.0.5] - 2026-03-23

### Changed

- **Twig template overrides**: The bundle now registers its Twig views path via a compiler pass (`TwigPathsPass`) so that application overrides in `templates/bundles/NowoIconSelectorBundle/...` are consulted first (matching the documented behaviour).
- **Stimulus controller debug log**: In debug mode, the controller logs `"input initialized"` (English) instead of `"input inicializado"` (Spanish).

### Updated

- **Frontend tooling**: Bumped `tom-select` to `2.5.2` and updated related `pnpm` dependencies/tooling.
- **Demos/dev tooling**: Demo containers now install `nodejs`, `npm` and `pnpm`; demo `twig-inspector` dev dependency is loosened to `*`.

## [1.0.4] - 2026-03-12

### Added

- **Stimulus controller (UX component)**: Optional Stimulus controller initializes the icon selector when the element connects (e.g. Turbo frames, HTML injected via API). Register `application.register('icon-selector', IconSelectorController)`. The controller imports the lib directly, so you do not need to load `icon-selector.js` if your app bundle includes the controller. Tom Select CSS still required for `tom_select` mode. See [Usage](docs/USAGE.md#ux-component-stimulus-controller).
- **MutationObserver**: When using the script entry point, `runInitAndObserve()` starts a MutationObserver so that containers with `data-controller*="icon-selector"` added dynamically (e.g. from an API response) are initialized automatically.
- **Demo "Load as UX component"**: Demo pages for the controller pattern and "load in background" (HTML fragment via fetch); routes `demo/background` and `demo/background-fragment` in Symfony 7 and 8 demos.
- **Debug log in controller**: When debug is on (`data-icon-selector-debug-value="1"`), the Stimulus controller logs "input inicializado" after initializing the container.

### Changed

- **Stimulus controller**: No longer depends on `window.NowoIconSelector`; imports `initIconSelectorContainer` directly from the lib. Apps that bundle the controller get the full logic without loading `icon-selector.js` separately.
- **TypeScript tests**: Vitest with happy-dom; coverage limited to `logger.ts` with 100% threshold; `make assets-test` runs `pnpm run test:coverage`.

### Fixed

- **Icon selector test (SVG wrap)**: Fetch mocks in Vitest now include `ok: true` so the SVG batch response is accepted and icon buttons render with `.icon-selector-svg-wrap`.

## [1.0.3] - 2026-03-12

### Added

- **Debug mode**: New config option `debug` (default `false`). When `true`, the frontend logs all debug/info/warn/error messages to the console; when `false`, only the initial "script loaded" message (with build time) is shown. Exposed via `data-icon-selector-debug-value` on the widget and in the API response (`GET /api/icon-selector/config`).
- **Bundle logger**: Reusable logger (`logger.ts`) with levels (debug, info, warn, error), styles and emoji; `setDebug(enabled)` to toggle verbose logging; used across Tom Select and grid widgets.
- **Debug logs for initial value**: When the form loads with a value set, debug logs (when `debug: true`) show how the value is resolved in Tom Select (on-demand and full-list) and in both grid widgets (Iconify and legacy), to troubleshoot "value not found" issues.

### Fixed

- **Tom Select initial value**: When the form loads with a value already set (e.g. after submit or edit), the Tom Select trigger now shows the correct icon. The option is added or updated with SVG via `addOption`/`updateOption`, then `setValue` is called so the item re-renders with the icon. Exceptions during this flow are caught and logged.
- **Tom Select dropdown_open error**: Removed the manual `load('')` call inside `dropdown_open`, which was invoked without Tom Select's context and caused `TypeError: Cannot read properties of undefined (reading 'can.load')`. Tom Select now calls `load` on its own when the dropdown opens (`shouldLoad: true`).
- **Tom Select scroll position**: When loading more icons on scroll (infinite scroll), the dropdown scroll position is now restored after appending options so the list does not jump.

### Changed

- **Tom Select on-demand**: Infinite scroll implemented via polling (scroll events were unreliable in Tom Select's DOM). First batch loads when the dropdown opens; further batches load when the user scrolls near the bottom. Scroll position is preserved after each "load more".
- **Grid widgets**: All console output in IconSelectorIconifyWidget and IconSelectorWidget now goes through the bundle logger and is hidden when `debug: false`.
- **IconSelectorConfigProvider**: `getConfig()` now includes a `debug` key (boolean). **IconSelectorType** injects `debug` from config and sets `data-icon-selector-debug-value` on the form view for the frontend.

## [1.0.2] - 2026-03-12

### Fixed

- **IconConfigController**: Dependency injection for `$configProvider` — now injected via constructor and explicit service binding, fixing the "requires that you provide a value for the \$configProvider argument" error when the controller is resolved as a service (e.g. in Symfony 7 demo).

### Changed

- **Demo Symfony 7**: Added `symfony/translation` and `symfony/http-client` to `composer.json` (required for framework translator and Iconify collection). Fixed routing paths (controllers `../src/Controller/`, Framework/WebProfiler use `routing/*.xml`). Profiler config under `when@dev` corrected. `make up` now runs `composer install` and `cache:clear` in one-off containers before starting the server and waits for HTTP response; FrankenPHP dev mode uses classic (non-worker) so the app responds reliably.
- **Demo Symfony 8**: Same `make up` flow and FrankenPHP classic mode in dev for consistency; `Caddyfile.dev` mounted via docker-compose so changes apply without rebuild.

## [1.0.1] - 2026-03-12

### Fixed

- **Choice validation**: Icons with the same short name in different sets (e.g. `heroicons-outline:archive` and `heroicons-solid:archive`) no longer overwrite each other; choices use icon ID as key (`id => label`).
- **"The selected choice is invalid"**: Submitting an icon ID not in the server-side list (e.g. from Iconify API) now succeeds when the value has valid format `prefix:name`; when `IconRendererInterface` is available, the bundle validates existence via backend render.
- **Form options**: Resolved cyclic dependency in options resolver when resolving `choices` (introduced `resolveChoicesFromIconsAndSets` for the default value).
- **buildView**: Explicit `options['choices']` is now respected for the view (e.g. when the controller passes a custom choices array).

### Changed

- **Demo**: Selected icon is passed via redirect query param (`?icon=...`) instead of session (PRG pattern); success flash message on submit.
- **Demo**: Controllers use `id => label` for `iconsToChoices` to match bundle format.

### Added

- **IconChoiceLoader**: Custom choice loader that accepts submitted values with format `prefix:name` and optionally validates via UX Icons renderer.
- **IconListProvider**: `heroicons-outline:archive` added to default icon list.

## [1.0.0] - 2026-03-11

### Added

- **IconSelectorType** form type with three modes: `direct` (icon grid), `search` (filtered list), and `tom_select` (dropdown with search).
- Configurable **icon sets** (`icon_sets`: e.g. `heroicons`, `bootstrap-icons`); optional **use_iconify_collection** to load full icon lists from [api.iconify.design](https://iconify.design/docs/api/collection.html) (requires `symfony/http-client`).
- **API endpoints**: GET `/api/icon-selector/icons` (icon list), GET `/api/icon-selector/config` (widget config: iconify_base + sets for frontend), GET/POST `/api/icon-selector/icons/svg` (batch SVG markup via Symfony UX Icons).
- **Form theme** alignment with Symfony layouts: `form_theme` option (form_div, Bootstrap 3/4/5, Foundation, Tailwind 2); bundle prepends its theme to `twig.form_themes`.
- **Frontend**: TypeScript + Vite; single built script `icon-selector.js` (Tom Select CSS inlined); when config endpoint returns sets, **Iconify-based widget** (grid, search, library tabs, optional category filter, lazy-loaded SVGs from Iconify); otherwise legacy grid/search or Tom Select with options from API.
- **Twig**: `nowo_icon_selector_asset_path(filename)` for correct asset URL after `assets:install` (folder `nowoiconselector`).
- **Internationalization**: translation domain `NowoIconSelectorBundle`; placeholders and search placeholder; optional `translation_domain` and `search_placeholder` per field.
- **Demos**: Symfony 7 and 8 with FrankenPHP (Caddy, runtime worker), forms with direct/search (and tom_select) selectors, session persistence.
- **Development**: PHPUnit, PHP-CS-Fixer, Rector, PHPStan; `make release-check`; high test coverage.

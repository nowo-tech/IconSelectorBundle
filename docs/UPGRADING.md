# Upgrading

## Table of contents

- [To 1.9.2](#to-192)
- [To 1.9.1](#to-191)
- [To 1.9.0](#to-190)
- [To 1.8.0](#to-180)
- [To 1.7.0](#to-170)
- [To 1.6.0](#to-160)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.4](#to-144)
- [To 1.4.3](#to-143)
- [To 1.4.2](#to-142)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.0](#to-130)
- [To 1.2.0](#to-120)
- [To 1.1.9](#to-119)
- [To 1.1.8](#to-118)
- [To 1.1.7](#to-117)
- [From 1.1.5 to 1.1.6](#from-115-to-116)
- [From 1.1.4 to 1.1.5](#from-114-to-115)
- [From 1.1.4 to 1.1.5](#from-114-to-115-1)
- [To 1.1.4](#to-114)
- [To 1.1.3](#to-113)
- [To 1.1.2](#to-112)
- [To 1.1.1](#to-111)
- [To 1.1.0](#to-110)
- [Composer and symfony/ux-icons 3.x](#composer-and-symfonyux-icons-3x)
- [1.0.15 (2026-07-29)](#1015-2026-07-29)
- [1.0.14 (2026-07-29)](#1014-2026-07-29)
- [1.0.13 (2026-07-16)](#1013-2026-07-16)
- [1.0.12 (2026-07-09)](#1012-2026-07-09)
- [1.0.11 (2026-07-03)](#1011-2026-07-03)
- [1.0.10 (2026-06-13)](#1010-2026-06-13)
- [1.0.9 (2026-04-14)](#109-2026-04-14)
- [1.0.8 (2026-04-14)](#108-2026-04-14)
- [1.0.7 (2026-04-01)](#107-2026-04-01)
- [1.0.6 (2026-03-31)](#106-2026-03-31)
- [1.0.5 (2026-03-23)](#105-2026-03-23)
- [1.0.4 (2026-03-12)](#104-2026-03-12)
- [1.0.3 (2026-03-12)](#103-2026-03-12)
- [1.0.2 (2026-03-12)](#102-2026-03-12)
- [1.0.1 (2026-03-12)](#101-2026-03-12)
- [1.0.0 (2026-03-11)](#100-2026-03-11)
- [Unreleased / 1.x](#unreleased--1x)
- [To 1.9.3](#to-193)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)

## To 1.9.2

From **1.9.1**:

```bash
composer update nowo-tech/icon-selector-bundle
```

No configuration change. Run `assets:install` (or your asset pipeline) to get the rebuilt `icon-selector.js` and
`icon-selector.css` (both are needed: the emoji panel is now laid out by the stylesheet).

- **Emoji tab**: it now shows a trigger button (`.icon-selector-emoji-trigger`: the selected emoji and its name, or
  "No emoji selected") and opens its search, filters and grid in a floating panel (`.icon-selector-emoji-panel`) like
  the Icons tab, instead of drawing them in the page flow. Browser tests that clicked the Emoji tab and then an emoji
  must click the trigger in between. The "Selected: …" text is now the trigger's accessible name (`aria-label`); the
  visible `.icon-selector-emoji-current` text is the emoji's name. Host CSS for `.icon-selector-trigger` and
  `.icon-selector-panel` keeps matching the icon part only.
- **Open panels live in the top layer** (Popover API: `popover="manual"`, `data-icon-selector-layer="top"`), so a
  container with `overflow: hidden` (for example a UiKit card) no longer clips them, for icons and emoji alike. While
  open, the panel carries `top` / `left` / `width` set through the CSSOM (allowed by a strict CSP); they are removed on
  close. Host CSS that positioned `.icon-selector-panel` relative to the picker (for example `top` / `left` overrides)
  applies only in browsers without the Popover API. Panels open upwards near the bottom of the viewport
  (`data-icon-selector-placement="above"`) and are capped by the new `--icon-selector-panel-max-height` token (default
  `min(32rem, 85vh)`); override it on `.icon-selector-widget` if needed.
- **Turbo Drive**: widgets are disposed on `turbo:before-cache` and set up again on `turbo:load` / `turbo:frame-load`,
  with both the script and the Stimulus controller; a Turbo preview is not initialised. Pages restored from Turbo's
  cache and pages that stay on screen after a frame navigation promoted to a visit keep working widgets.

## To 1.9.1

From **1.9.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

No configuration change. Run `assets:install` (or your asset pipeline) to get the rebuilt `icon-selector.js`. A page
that loads the script more than once now initialises once: if you relied on a second copy re-running the discovery,
call `window.NowoIconSelector.runInit()` (or `initIconSelectorContainer(element)`) instead.

## To 1.9.0

From **1.8.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.8.0

From **1.7.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

Target: 1.8.0. No breaking change; check these if you styled or scripted the picker.

- **Theme**: with `NowoUiKitBundle` registered the picker now uses the `uikit` theme (no Bootstrap classes, UiKit
  tokens, dark mode). To keep the 1.7 Bootstrap markup set `theme: bootstrap` (bundle configuration) or the field option
  `theme: bootstrap`. Hosts without UiKit keep `bootstrap`.
- **Inline styles removed**: the panel is shown and hidden with the `hidden` attribute (not `style.display`), and the
  sizes / colours that were set through `element.style` moved to `icon-selector.css`. Load `icon-selector.css`
  (`include_stylesheet: true`, the default, or your own pipeline); without it the panel is not positioned. Host CSS or
  scripts that read `panel.style.display` must use `panel.hidden`.
- **Class names**: target `.icon-selector-picker-widget` (any source); `.icon-selector-iconify-widget` and
  `.icon-selector-widget-dropdown` stay as aliases. The Iconify widget now keeps the template's `icon-selector-picker`
  class.
- **Texts**: the picker's own texts always use the `NowoIconSelectorBundle` domain. To change them, override that
  domain (`translations/NowoIconSelectorBundle.<locale>.yaml`) or pass your own key in `placeholder` /
  `search_placeholder` (translated in the field's `translation_domain`). New keys: `filter.all`, `filter.category`,
  `filter.sets`, `filter.categories`. The empty-selection trigger shows `placeholder` ("Choose icon...").
- **Form guard**: submit buttons outside the form (`form="…"`) are disabled while the widget loads, like the inner
  ones; a submit made meanwhile is sent once the widget is ready (at the latest after 10 s).

## To 1.7.0

From **1.6.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

Target **1.7.0**. Run `php bin/console assets:install` (new `icon-selector.css`, rebuilt `icon-selector.js`).

1. **Browser Iconify is now opt-in (private by default).** With the default `use_iconify_collection: false`, the
   widget no longer calls `api.iconify.design` from the browser: the list is the bundle's static list and the SVGs
   come from `/api/icon-selector/icons/svg` (rendered by UX Icons on the server).

   **Only four sets ship a static list:** `heroicons`, `bootstrap-icons`, `lucide` and `tabler` (about 20 icons
   each). **Any other set in `icon_sets` now gets an empty picker** unless you set `source: iconify` or
   `use_iconify_collection: true`, or commit its icons and use `source: ux_icons_local`. The bundle logs a warning in the
   container compiler log (at build time, once) for every configured set without a static list while the source is
   `bundle`.

   **Recommended:** `source: ux_icons_local` when your icons are committed under `assets/icons/` or when
   `ux_icons.iconify.on_demand` is `false` (with `bundle`, icons of the static list that are not on disk then render
   empty previews).

   To keep the 1.6 behaviour (full collections, Iconify search in the browser) add:

   ```yaml
   nowo_icon_selector:
       source: iconify
   ```

   Hosts with `use_iconify_collection: true` keep the browser Iconify flow by default (`source` resolves to
   `iconify`); set `source: bundle` to keep the full server-side lists without browser requests.
2. **Committed icons only** (strict CSP / privacy): `source: ux_icons_local` offers just the SVG files under the UX
   Icons directory whose prefix belongs to `icon_sets`. Stored values that are not committed are refused on submit.
3. **Stylesheet.** The styles moved from injected `<style>` elements to `icon-selector.css`, linked by the form themes
   by default. If your layout or asset pipeline loads it (`asset('icon-selector.css', 'nowo_icon_selector')`, or an
   AssetMapper/Vite import of `Resources/public/icon-selector.css`), set `include_stylesheet: false`. Stimulus users
   who bundle the lib must now load `icon-selector.css` (it contains the Tom Select styles the script used to inject).
   If you override the form theme templates, add the `<link>` (see `icon_selector_theme.html.twig`) and drop your copy
   of the old `<style>` block.
4. **Custom config provider.** If you aliased `IconSelectorConfigProviderInterface`, return `source` too: without
   `source: 'iconify'` the browser ignores `iconify_base` and stays on the bundle endpoints.

## To 1.6.0

From **1.5.1**:

```bash
composer update nowo-tech/icon-selector-bundle
```

No breaking change. Emoji mode is opt-in per field:

```php
$builder->add('icon', IconSelectorType::class, ['mode' => 'search', 'emoji' => true]);
```

- Run `php bin/console assets:install` so `public/bundles/nowoiconselector/emoji-data.json` exists (or point
  `nowo_icon_selector.emoji_data_url` to where you serve it).
- Code that prints stored icon values with `ux_icon()` must handle `emoji:` values: switch to
  `nowo_icon_selector_render(value)` (renders both icons and emoji), or branch on `nowo_icon_selector_is_emoji(value)`.
- With `emoji: true` and the default form theme, the value field is a text input until the script runs (no-JS
  fallback); with JavaScript it becomes hidden as before.
- `IconSelectorType` and `IconChoiceLoader` gained optional trailing constructor arguments; positional calls keep working.

## To 1.5.1

From **1.5.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

From **1.5.0**: no action; update and run `assets:install` (the shipped `icon-selector.js` changed). Sanitized SVG may lose comments, processing instructions, CDATA and doctypes, and `<title>`/`<desc>` keep their text only; rendered icons are unchanged. If you aliased `SvgSanitizerInterface` to your own sanitizer, make sure it also removes those node types: its output is inserted with `innerHTML`.

## To 1.5.0

From **1.4.4**: no action. The new ports (`IconCatalogInterface`, `IconSelectorConfigProviderInterface`, `SvgSanitizerInterface`) are additive and the class service ids still work. If you decorate or mock `IconListProvider` and pass it where the form type or an endpoint is built by hand, it still satisfies the new type hints. To serve a custom catalogue, alias `IconCatalogInterface` to your service; see [ARCHITECTURE](ARCHITECTURE.md).

## To 1.4.4

From **1.4.3**:

```bash
composer update nowo-tech/icon-selector-bundle
```

From **1.4.3**: no action needed if you import `@NowoIconSelectorBundle/Resources/config/routes.yaml` (see [INSTALLATION](INSTALLATION.md)). If the icon API worked in your app only through the default `routing.controllers` import (Symfony >= 7.3) without that import, add it explicitly.

## To 1.4.3

From **1.4.2**:

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.4.2

From **1.4.1**:

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.4.1

From **1.4.0**:

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.4.0

From **1.3.0** — unique widget ids, accessible picker, Iconify fallback

```bash
composer update nowo-tech/icon-selector-bundle
```

- **Markup of the icon selector widget:** the wrapper `<div>` now has `id="<field id>_icon_selector"` (it used to repeat the field id), and the form `attr` option (custom `data-*`, `class`, …) is rendered on the wrapper only, no longer on the inner hidden input / `<select>`. If your CSS or JavaScript selected the wrapper by the field id (e.g. `#form_icon`), use `#form_icon_icon_selector` or `[data-controller~="icon-selector"]`; the field id still identifies the input / select.
- The picker is no longer `aria-hidden`; if a custom theme relied on that attribute for styling, use `[data-icon-selector-enhanced="0"]` instead.
- New translation key `no_icons` (empty state). Override it in your `NowoIconSelectorBundle` translations if needed.

## To 1.3.0

From **1.2.0** — security - Iconify SVG bodies sanitized client-side; twig lint clean; vitest 4.

```bash
composer update nowo-tech/icon-selector-bundle
php bin/console assets:install
```

- Iconify mode: icons returned by `api.iconify.design` are now sanitized client-side; an icon whose markup is not well-formed SVG or only uses non-allowlisted elements is no longer rendered (empty preview). No configuration change. Run `php bin/console assets:install` to publish the rebuilt `icon-selector.js`.

## To 1.2.0

From **1.1.9** — security - fail-closed SVG sanitizer, only offered choices rendered, correct Symfony/ux-icons constraints.

```bash
composer update nowo-tech/icon-selector-bundle
```

- Malformed or non-SVG markup now renders as empty (the regex fallback was removed).
- Symfony 6.4 is the minimum; `symfony/ux-icons` is `^2.17 || ^3.0`.

## To 1.1.9

From **1.1.8** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/icon-selector-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.1.8

From **1.1.7** — dependency refresh only. No breaking changes. No application upgrade steps.

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.1.7

From **1.1.6** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/icon-selector-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This document describes how to upgrade between versions of Icon Selector Bundle.

## From 1.1.5 to 1.1.6

No configuration changes. Behaviour notes for FrankenPHP worker mode with **no kernel reset**:

- The `choice_loader` / `choice_value` defaults of `IconSelectorType` are now `ChoiceList::loader()` / `ChoiceList::value()` wrappers. If you override `choice_loader` yourself, prefer wrapping your loader with `ChoiceList::loader($formType, $loader, $vary)` so it stays cacheable in long-running workers.
- With `use_iconify_collection: true`, Iconify collections previously cached without expiry are refreshed after 24 h; failed or empty fetches are retried after 5 minutes and meanwhile the static icon list is shown. Clear `cache.app` once after upgrading if an empty list was cached.
- Full audit: [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md).

## From 1.1.4 to 1.1.5

Review the [CHANGELOG](CHANGELOG.md) entry. PHP **8.2+** may now be required.

```bash
composer update nowo-tech/icon-selector-bundle
```

## From 1.1.4 to 1.1.5

Review the [CHANGELOG](CHANGELOG.md) entry. PHP **8.2+** may now be required.

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.1.4

Review Flex recipe `security_nowo_icon_selector.yaml` after update.

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.1.3

Review Flex recipe `security_nowo_icon_selector.yaml` access rules after install/update.

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.1.2

No application upgrade steps.

```bash
composer update nowo-tech/icon-selector-bundle
```

## To 1.1.1

No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

```bash
composer update nowo-tech/icon-selector-bundle
php bin/console cache:clear
```

## To 1.1.0

From **1.0.15** — Adds required Twig Extra (REQ-TWIG-004) and Twig-CS-Fixer. Register `TwigExtraBundle` if Flex did not.

```bash
composer update nowo-tech/icon-selector-bundle
php bin/console cache:clear
```

## Composer and symfony/ux-icons 3.x

If your root `composer.json` requires **symfony/ux-icons** 3.x (for example `3.0.0` exactly) and Composer reports a conflict with **nowo-tech/icon-selector-bundle**, upgrade the bundle to **1.0.8 or newer** (the constraint includes `^3.0`). Then run:

```bash
composer update nowo-tech/icon-selector-bundle symfony/ux-icons --with-all-dependencies
```

That aligns this bundle with packages such as **nowo-tech/performance-bundle** that already allow `^2.0 || ^3.0`.

## 1.0.15 (2026-07-29)

No breaking changes for application installs.

- **Application installs**: No action required. Continue requiring `nowo-tech/icon-selector-bundle: ^1.0`.
- **Contributors**: PHPStan now loads FrankenPHP classic + worker rulesets from `phpstan.neon.dist` (`make phpstan` / `make release-check`). Ensure `composer install` so `vendor/nowo-tech/phpstan-frankenphp` is present.

## 1.0.14 (2026-07-29)

Notable change for Twig asset loading (update templates if you use the helper).

- **Twig assets**: `nowo_icon_selector_asset_path()` now returns only a relative filename (e.g. `icon-selector.js`), not `bundles/nowoiconselector/...`. Use the named package:

```twig
{# preferred #}
{{ asset('icon-selector.js', 'nowo_icon_selector') }}

{# or with the helper #}
{{ asset(nowo_icon_selector_asset_path('icon-selector.js'), 'nowo_icon_selector') }}
```

  Clear Symfony cache after upgrading so the Framework asset package prepend is applied.

- **Optional config**: `nowo_icon_selector.iconify_http_timeout` (default `15.0`) when `use_iconify_collection: true`.
- **Frontend**: Rebuild or reinstall assets if you ship the published `icon-selector.js` / Stimulus controller from this package — dispose/cleanup fixes matter under Turbo and FrankenPHP worker mode.
- **Contributors**: `make release-check` now includes `check-open-prs` and `coverage-check` (≥99% PHP lines).

## 1.0.13 (2026-07-16)

No breaking changes for application installs.

- **Application installs**: No action required. Symfony **7** and **8** remain supported in `composer.json`. Only the in-repo FrankenPHP demo for Symfony 7 was removed.
- **Contributors / demos**: Use `demo/symfony8` only (`make -C demo/symfony8 up`, port **8011**). Remove any local workflow that assumed `demo/symfony7` or port **8010**.
- **Contributors (git)**: Run `make setup-hooks` once per clone. Do not add Cursor `Co-authored-by` trailers; CI enforces this (see [`GITHUB_CI.md`](GITHUB_CI.md)). After the release commit, run `make check-no-cursor-coauthor` before push.

## 1.0.12 (2026-07-09)

No breaking changes.

- **Application installs**: No action required. New translation files are picked up automatically when Symfony is configured for `de`, `fr`, `it`, `nl`, or `pt`. SvgSanitizer is stricter server-side; valid UX Icons SVG output is unchanged.
- **Contributors**: Spec Kit artifacts live under `specs/`, `.specify/`, and `.cursor/skills/`; see [`docs/SPEC-KIT.md`](docs/SPEC-KIT.md). Demo Docker images now include the `intl` extension.

## 1.0.11 (2026-07-03)

No breaking changes.

- **Application installs**: No action required. Changes affect repository metadata, CI, demos, and contributor tooling only.
- **Contributors**: Demo `make update-deps` works again after defining `COMPOSE := docker-compose` and `SERVICE_PHP := php` in demo Makefiles. Run `make -C demo update-deps-all` to refresh demo lock files. Optional CodeRabbit workflow requires the GitHub App and/or `CODERABBIT_API_KEY` secret.

## 1.0.10 (2026-06-13)

No breaking changes.

- **Application installs**: No action required. Changes affect repository tooling (CI matrix, `make release-check`, demos, dev Docker).
- **Contributors**: Run `make release-check` before tagging; demo verification now uses HTTP smoke (`make -C demo release-verify`) and accepts 2xx/3xx responses.

## 1.0.9 (2026-04-14)

No breaking changes.

- **Application installs**: No action required unless you track this repository’s demos; only demo `composer.lock` files and frontend dev lockfiles (`pnpm-lock.yaml`) changed.
- **Contributors**: `@types/node` was bumped for asset development; run `pnpm install` after pulling.

## 1.0.8 (2026-04-14)

No breaking changes.

- **symfony/ux-icons**: Supported range is now `^1.0 || ^2.0 || ^3.0`. See [Composer and symfony/ux-icons 3.x](#composer-and-symfonyux-icons-3x) if you previously hit a resolution conflict.

## 1.0.7 (2026-04-01)

No breaking changes.

- **Asset consumers**: No action required; the published `icon-selector.js` is rebuilt. If you compile TypeScript from this package’s sources, the legacy grid widget trigger typing fix removes a TS2339 error only.
- **Repository contributors**: Optional Cursor rules and `.cursorignore` were added for local AI/editor workflows; they are not shipped in the Composer dist archive.
- **Dev lock file**: `composer.lock` was refreshed for bundle development/CI (patch-level dev dependency updates). End applications pin their own dependencies independently.

## 1.0.6 (2026-03-31)

No breaking changes.

- **Compatibility expanded**: PHP is now `>=8.1 <8.6` and Symfony components are now `^6.0 || ^7.0 || ^8.0`.
- **Coverage output in Makefile**: `make test-coverage` and `make test-ts` now print a global coverage summary at the end (PHP and TS respectively).
- **Scrutinizer support**: `.scrutinizer.yml` was added for code rating/duplication and coverage-aware test execution.

## 1.0.5 (2026-03-23)

No breaking changes.

- **Twig template overrides**: The bundle registers its Twig views path via a compiler pass so that application overrides in `templates/bundles/NowoIconSelectorBundle/...` are consulted first. If you override templates, ensure the directory name is `NowoIconSelectorBundle` (no `NowoIconSelector`).
- **Debug logs**: In debug mode the Stimulus controller logs `"input initialized"` (English) instead of `"input inicializado"` (Spanish). Only affects console output.
- **Demos/dev tooling**: Demo containers install `nodejs`, `npm` and `pnpm`, and demo dev dependencies are updated.

## 1.0.4 (2026-03-12)

No breaking changes.

- **Stimulus controller**: The controller now imports `initIconSelectorContainer` from the lib directly. You no longer need to load `icon-selector.js` before the controller when your app bundle includes the controller (the bundler will include the lib). The script `icon-selector.js` is still used when you do not use the Stimulus controller (e.g. classic script tag). If you relied on `window.NowoIconSelector`, it is still set by the script for backward compatibility.
- **Debug**: With debug enabled, the controller logs "input inicializado" after initializing a container.
- **Demos**: New demo routes for "Load as UX component" and load-in-background fragment; translations for `search_placeholder` in `messages` domain when the form uses `translation_domain => 'messages'`.

## 1.0.3 (2026-03-12)

No breaking changes.

- New optional config **`debug`** (default `false`). When `true`, the frontend shows all logger messages in the browser console; when `false`, only the "script loaded" message is shown. Set `nowo_icon_selector.debug: true` in your config to enable.
- **GET /api/icon-selector/config** response now includes a `debug` key. Frontend reads debug from the first widget container's `data-icon-selector-debug-value` attribute (set by the form from bundle config).
- Tom Select on-demand: fixed dropdown open error and scroll position when loading more icons. No API or config changes required.
- **Tom Select initial value**: Form fields with a pre-set value (e.g. after save or edit) now display the selected icon correctly in the Tom Select trigger; option is added/updated with SVG and the value is refreshed so the item re-renders.

## 1.0.2 (2026-03-12)

No breaking changes. Internal fix and demo improvements only.

- **IconConfigController** now receives `IconSelectorConfigProvider` via constructor (service definition unchanged from a consumer perspective). If you extended or replaced this controller, ensure your implementation accepts the provider in the constructor.

## 1.0.1 (2026-03-12)

No breaking changes. Improvements and fixes only.

- Choice list format is now **icon ID => label** (previously label could be used as key, causing duplicates when the same name existed in multiple sets). If you passed custom `choices` to `IconSelectorType`, ensure the array is `[iconId => label]` (e.g. `['heroicons-outline:home' => 'home']`). The view still accepts the legacy `[label => iconId]` format for backward compatibility.
- Submitted icon values not in the predefined list are accepted when they match `prefix:name` and (if UX Icons is available) the icon exists in the renderer.

## 1.0.0 (2026-03-11)

First stable release. No upgrade steps required when installing for the first time.

- **PHP**: 8.2 or higher (below 8.6).
- **Symfony**: 7.0 or 8.0.
- **symfony/ux-icons**: ^1.0 || ^2.0 || ^3.0 (required).
- Optional **symfony/http-client** when `use_iconify_collection: true`.

## Unreleased / 1.x

## To 1.9.3

From **1.9.2**:

```bash
composer update nowo-tech/icon-selector-bundle
```

When breaking changes are introduced in future 1.x releases, they will be listed here.

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).


# Hermes Browser Brand Notes

## Source of truth

- Public Hermes Agent site: https://hermes-agent.nousresearch.com/
- User-provided screenshots of the Hermes homepage, feature grid, and Nous Portal section.

## Extracted tokens

```css
--hermes-blue: #0000f2;
--hermes-fg: #f5f5f5;
--hermes-paper: #ffffff;
--hermes-accent: #edff45;
```

Official site font stack discovered in-browser:

- Display: `displayFont`, loaded from `Sigurd_Variable`.
- Mono: `monoFont`, loaded from `CourierPrime_Regular`.

The extension now vendors those public webfont files locally under:

```txt
extension/assets/fonts/
```

## Motifs replicated

- Full electric blue shell.
- White paper cards framed by blue lines.
- Large high-contrast serif display type.
- Small uppercase monospaced labels with wide tracking.
- Rectangular buttons, no rounded SaaS pill language.
- Halftone/ray-field imagery.
- Official Hermes badge and browse imagery from the public site.

## Local asset kit

```txt
extension/assets/fonts/Sigurd-Variable.woff2
extension/assets/fonts/CourierPrime-Regular.woff2
extension/assets/img/hermes-badge.webp
extension/assets/img/hermes-browse.webp
extension/assets/img/ray-field.svg
extension/assets/img/hermes-browser-mark.svg
extension/assets/icons/icon-16.png
extension/assets/icons/icon-32.png
extension/assets/icons/icon-48.png
extension/assets/icons/icon-128.png
```

Generated-by-code assets:

- `ray-field.svg`
- `hermes-browser-mark.svg`
- scaled PNG extension icons from the public Hermes icon source

Generation script:

```txt
scripts/generate-brand-assets.py
```

## Visual QA artifact

```txt
artifacts/hermes-browser-sidepanel-preview.png
```

This screenshot was captured at 360px wide, matching a narrow Chrome side-panel condition.

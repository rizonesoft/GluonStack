---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `docs/design/SPEC.md` and `docs/design/direction.md`, with reference boards in `docs/design/reference/control-panel.dc.html`.

## Tokens and icons
- Token source: `docs/design/tokens.json`, generated into `iso-control/Themes/Tokens.xaml` and `default/assets/tokens.css` via `scripts/generate-ui-tokens.py`.
- Brand and tray icons live in `assets/brand/svg/gluonstack-mark.svg` and `assets/brand/gluonstack.ico`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a token in `docs/design/tokens.json` exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.
- Never edit generated `iso-control/Themes/Tokens.xaml` or `default/assets/tokens.css` by hand.

## Static lint
- Run `python scripts/design-lint.py` (`strict` mode, `.conclave/design-lint.json`, enforced by `scripts/hooks/pre-commit`).

## Rendered check
- No built-app render command exists today; each surface section must build or name its own rendered check.
- Planned built-app render command: `D02 T01 §5` in `todo/02-design/TODO-01-design-contract.md`.

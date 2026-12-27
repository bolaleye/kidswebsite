# Design tokens

Tokens are named values shared by every page, so the design stays consistent and a change is
made once. Keep the names; replace the values with the project's brand.

The values below are neutral starters, not a brand recommendation.

## Colour

| Token | Light | Dark | Use |
|---|---|---|---|
| `surface` | `#FFFFFF` | `#16191D` | Page background |
| `surface-alt` | `#F6F8FA` | `#22272E` | Cards, sections |
| `text` | `#1F2328` | `#E6EDF3` | Main text |
| `text-muted` | `#57606A` | `#A3ADB8` | Secondary text |
| `border-control` | `#7D8590` | `#7D8590` | Borders of fields and controls |
| `primary` | `#1D4ED8` | `#8AB4F8` | Main action, links, focus ring |
| `danger` | `#B91C1C` | `#FF9A94` | Errors, destructive actions |
| `success` | `#166534` | `#7EE2A0` | Success messages |
| `warning` | `#92400E` | `#F2C063` | Warnings |
| `on-colour` | `#FFFFFF` | `#16191D` | Text on top of a solid colour above |

### Measured contrast

Text needs 4.5:1. Control borders need 3:1.

| Token | Light: on `surface` / `surface-alt` | Dark: on `surface` / `surface-alt` |
|---|---|---|
| `text` | 15.80 / 14.84 | 14.92 / 12.72 |
| `text-muted` | 6.39 / 6.00 | 7.75 / 6.60 |
| `border-control` | 3.73 / 3.50 | 4.73 / 4.03 |
| `primary` | 6.70 / 6.30 | 8.37 / 7.13 |
| `danger` | 6.47 / 6.08 | 8.65 / 7.37 |
| `success` | 7.13 / 6.70 | 11.15 / 9.50 |
| `warning` | 7.09 / 6.66 | 10.49 / 8.94 |

`on-colour` text on a solid `primary`, `danger`, `success` or `warning` has the same contrast as
that colour on `surface`, so all of them pass. **Recalculate this table whenever a colour changes.**

## Typography

Font: system font stack until the brand font is chosen.

| Token | Size | Line height | Weight | Use |
|---|---|---|---|---|
| `text-sm` | 0.875rem (14px) | 1.5 | 400 | Captions, metadata |
| `text-base` | 1rem (16px) | 1.5 | 400 | Body, form fields |
| `text-lg` | 1.25rem (20px) | 1.5 | 400 | Introductions |
| `heading-sm` | 1.25rem (20px) | 1.3 | 600 | Card titles |
| `heading-md` | 1.5rem (24px) | 1.3 | 600 | Subsections |
| `heading-lg` | 2rem (32px) | 1.2 | 700 | Sections |
| `display` | 2.5rem mobile, 3.5rem desktop | 1.1 | 700 | Main headline |

## Spacing

| Token | Value | Typical use |
|---|---|---|
| `space-1` | 4px | Icon to text |
| `space-2` | 8px | Label to field, between small controls |
| `space-3` | 12px | Inside buttons |
| `space-4` | 16px | Card padding, mobile page margin |
| `space-6` | 24px | Between form fields, larger card padding |
| `space-8` | 32px | Between groups |
| `space-12` | 48px | Between sections on mobile |
| `space-16` | 64px | Between sections on tablet |
| `space-24` | 96px | Between sections on desktop |

## Shape and depth

| Token | Value | Use |
|---|---|---|
| `radius-sm` | 8px | Fields, small elements |
| `radius-lg` | 16px | Cards, modals |
| `radius-full` | 9999px | Buttons, badges |
| `shadow-low` | `0 1px 3px rgb(31 35 40 / 0.12)` | Cards |
| `shadow-medium` | `0 4px 12px rgb(31 35 40 / 0.15)` | Menus |
| `shadow-high` | `0 12px 32px rgb(31 35 40 / 0.2)` | Modals, toasts |

Shadows barely show in dark mode, so use a lighter surface or a border there as well.

## Sizes

| Token | Value | Use |
|---|---|---|
| `control-height` | 48px | Buttons and fields |
| `control-height-lg` | 60px | Fields with the label inside |
| `content-width` | 1200px | Maximum page content |
| `reading-width` | 65ch | Long text |
| `focus-ring` | 3px solid `primary`, 2px gap | Keyboard focus |

## Motion

| Token | Value | Use |
|---|---|---|
| `motion-fast` | 150ms ease-out | Hover, press |
| `motion-base` | 250ms ease-out | Menus, modals |

Remove non-essential movement when the user has asked for reduced motion.

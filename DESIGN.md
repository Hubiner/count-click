# Design System

## Theme

Scene: A person on a commute, tapping a count on their phone, or at a desk tracking reps. Low-stakes, calm, repetitive. Both bright daylight and dim evening use. Dual theme (light + dark) with system preference detection and manual toggle.

## Color Strategy

Restrained. Tinted neutrals + one accent at ≤10%.

### Light Mode

- **Surface base**: `oklch(97% 0.005 200)` (barely-there sage tint)
- **Surface elevated**: `oklch(99% 0.003 200)`
- **Text primary**: `oklch(18% 0.008 200)`
- **Text secondary**: `oklch(45% 0.006 200)`
- **Accent**: `oklch(55% 0.15 175)` (muted teal, calm and grounding)
- **Accent hover**: `oklch(48% 0.15 175)`
- **Border**: `oklch(88% 0.005 200)`
- **Danger**: `oklch(55% 0.14 25)` (warm terracotta for reset)
- **Danger hover**: `oklch(48% 0.14 25)`

### Dark Mode

- **Surface base**: `oklch(15% 0.008 200)`
- **Surface elevated**: `oklch(20% 0.008 200)`
- **Text primary**: `oklch(90% 0.005 200)`
- **Text secondary**: `oklch(60% 0.005 200)`
- **Accent**: `oklch(70% 0.12 175)` (desaturated teal for dark)
- **Accent hover**: `oklch(75% 0.12 175)`
- **Border**: `oklch(25% 0.008 200)`
- **Danger**: `oklch(70% 0.11 25)`
- **Danger hover**: `oklch(75% 0.11 25)`

## Typography

- **Family**: Inter (single family, all weights)
- **Scale ratio**: 1.125 (minor second, tight for product)
- **Count display**: `clamp(4rem, 10vw, 8rem)`, weight 200 (ultralight for zen feel)
- **Body/labels**: 1rem / 400
- **Button labels**: 0.875rem / 500, uppercase, letter-spacing 0.08em

## Spacing

4pt base: 4, 8, 12, 16, 24, 32, 48, 64, 96px

## Motion

- Button press: 100ms, ease-out-quart
- Count change: 200ms, ease-out-expo
- Theme toggle: 300ms, ease-in-out
- Reduced motion: crossfade only, no spatial movement

## Layout

- Centered vertically and horizontally (flex column)
- Max-width: 320px on mobile, 400px on desktop
- Generous vertical spacing between count and controls
- Theme toggle: top-right corner, minimal

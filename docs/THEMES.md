# Keyboard appearance

Open **Settings → Appearance → Theme and colors**. Appearance is the first section; layout controls are grouped into Presets, Size, Spacing, and Controls, followed by optional letters and typing preferences. Theme changes update the keyboard immediately, preserve geometry, and save through the same local App Group settings as the rest of the keyboard. Dismiss and reopen the system keyboard to load changed settings.

Seven choices are included: Automatic (follows the device), Warm Light, Soft Dark, High Contrast, Tokyo Night, Catppuccin Mocha, and Nord. The accent can follow the theme or use teal, blue, purple, rose, or amber. Long-press hints can be turned off independently.

## Palette references

The named themes adapt these original palettes to keyboard surfaces. Hint colors are adjusted where needed to preserve contrast during presses.

- [Tokyo Night](https://github.com/folke/tokyonight.nvim): Night background with Storm surface, foreground, and blue accent colors.
- [Catppuccin](https://github.com/catppuccin/palette): Mocha base, mantle, surface, text, and mauve.
- [Nord](https://www.nordtheme.com/docs/colors-and-palettes/): Polar Night, Snow Storm, and Frost.

The core contrast checks cover letters and hints on normal and pressed keys for every theme/accent combination. High Contrast follows the device’s light/dark mode and uses stronger outlines; the system’s Increase Contrast setting also strengthens outlines and hint text in every theme. Reduce Motion keeps brief static feedback instead of a fade.

## Sage design tokens

Use these opaque sRGB values by role. The shared reference is the browser’s
[iOS palette](https://github.com/MuhammedKpln/Z-Browser/blob/bf0d651e0492e940b27993762549c7fed7bb1d08/ios/Shared/UI/ZenTheme.swift).
Ortholinear defines the roles locally in `SagePalette` and resolves the device
appearance separately for app chrome and the native keyboard.

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| Canvas | #FAF7F1 | #1F1F1F | Pages and sheets |
| Paper | #F3ECE6 | #1F1F1F | Workspace, keyboard bed |
| Card | #EBE8E3 | #2F2F2F | Grouped rows, editor |
| Key | #FAF7F1 | #383B39 | Letter surface |
| Control | #DFE4DF | #29302E | Modifier surface |
| Ink | #2E2E2E | #F3ECE6 | Primary text and icons |
| Muted | #48524E | #CCD4D0 | Detail text, hints |
| Divider | #CCCAC4 | #505552 | Decorative hairlines |
| Accent | #264540 | #A3CCC6 | Actions, links, selection |
| On accent | #F3ECE6 | #1F1F1F | Content on solid accent fills |

- Keep pages quiet. Group related rows on one card, use native grouped corners
  or a continuous 16 pt radius, and inset separators to the text edge. Use
  native hairlines or a 0.6 pt inner stroke. Preserve dense key radii and hit areas.
- Use system text styles, body for rows, semibold for actions, caption for
  details and simple system symbols with accessible labels. Support Dynamic
  Type in app content. Keep keyboard font and size preferences independent.
- Reserve a solid accent for a primary action or persistent state. Pair it
  with on-accent text and an icon or checkmark. Aim for 4.5:1 for text and
  3:1 for meaningful graphics across idle and pressed surfaces. With Increase
  Contrast, use ink for muted text and dividers and 1.5 pt key outlines.
- Automatic with Theme default fills Return and active Shift. Press feedback
  mixes in 16% accent on plain keys or 16% on-accent on Return (12% with
  Increase Contrast). Keep Shift and Caps Lock distinct by symbol. Respect
  Reduce Motion. Explicit accents keep their own feedback and neutral controls.
  Fixed themes, High Contrast and custom colorways retain their own palettes.

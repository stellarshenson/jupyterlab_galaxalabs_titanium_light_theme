# Changelog

<!-- <START NEW CHANGELOG ENTRY> -->

## [1.0.35] - 2026-12-23

### Changed

- Upgrade to extension template v4.7.0 and Makefile 1.50

### Fixed

- A terminal in JupyterLab 4.7 no longer shows a second scrollbar beside the browser's: the theme hides the one the terminal component xterm.js draws itself. The mouse wheel and Shift+PageUp scroll the terminal history; dragging a scrollbar does not

## [1.0.33] - 2026-12-03

### Fixed

- Menu group dividers draw the reference divider's colour, the 1px rgb(160, 160, 160) theme border rule, with normal blending, in place of the darker line that JupyterLab's core `mix-blend-mode: multiply` rule produced

## [1.0.32] - 2026-11-03

### Changed

- No source change: released with the GalaxaLabs theme set, as the theme tokens already draw one line between a panel title band and the first section band

## [1.0.31] - 2026-10-31

### Changed

- Require Python 3.12

## [1.0.30] - 2026-10-31

### Changed

- Apply the template files and packages the upgrade left out

### Fixed

- Keep package-lock.json out of prettier

## [1.0.28] - 2026-10-30

### Changed

- Upgrade to extension template v4.6.5 and Makefile 1.46

### Fixed

- Raise typescript to ^5.9.0 with no cap below the next major
- Take the scoped @stellarshenson/galaxalabs-jupyterlab-titanium-light-theme npm name

<!-- <END NEW CHANGELOG ENTRY> -->

## [1.0.24] - 2026-10-14

### Fixed

- The file browser row under a dragged file is readable: light text and icons on the darkest brand blue with a dashed outline (7.0:1)
- The drag image of a file uses the sidebar colour with the main text colour and an accent border, in place of a half-transparent fill under grey text

## [1.0.21] - 2026-10-07

### Changed

- Scrollbars are thin. Every scrolling area in JupyterLab now draws the narrow scrollbar that the MOTD tab of `jupyterlab_galaxahub_motd_extension` uses: 10px wide in Chrome, where it was 15px. The thumb and track colours are unchanged

## [1.0.19] - 2026-09-30

### Fixed

- Task-list checkboxes in rendered Markdown (`- [x]` and `- [ ]`) are now drawn by the theme. The browser drew these disabled boxes in light grey, at 1.3:1 checked and 1.1:1 unchecked against the page, so the two states were hard to tell apart. An unchecked box is now a grey outline (7.5:1), and a checked box is filled with the brand blue (3.5:1) and carries a white tick (5.6:1 on the blue). The boxes stay disabled, so the rendered view stays read-only

## [1.0.18] - 2026-09-07

### Changed

- Removed the theme's own `--jp-colourful-tab-*` override block. `jupyterlab_colourful_tab_extension` 1.1.21 ships one muted light palette that reads as soft tints on this theme's grey tab bar as well as on stock JupyterLab Light, so the theme no longer needs to repaint it. The override had also outranked the extension's `:root` block, which is where a user's own settings palette is written, so palette edits in the Settings Editor now apply on this theme

## [1.0.17] - 2026-09-07

### Changed

- Colourful-tab accents retuned from 70 to 85 percent of the tab extension's stock chroma. The previous cap sat too far below the palette that extension draws for a white canvas, and against this theme's tab bar at CIELAB L\* 72 - 22 points lower - the hue stopped reading and the tabs rendered as pale grey patches. Hue angle and lightness are unchanged; only chroma moves
- Alpha was evaluated as an alternative and rejected: the dock tab bar computes to `rgba(0, 0, 0, 0)`, so a translucent tab composites over whatever sits behind it rather than over a fixed surface

## [1.0.16] - 2026-09-06

### Changed

- Renamed from Concrete to Titanium throughout: the GitHub repository, the npm package, the PyPI distribution, the Python module and the theme menu entry, which is now `Galaxa Light Theme - Titanium`. The previous distribution `galaxalabs_jupyterlab_concrete_light_theme` is frozen at 1.0.14 and receives no further releases; installations of it must be replaced rather than upgraded
- Colourful-tab accents no longer inherit the tab extension's pastels, which were drawn for a white canvas. The six hues are kept and the chroma capped at CIELAB C\* 15, the ceiling this theme already uses for a large tinted surface, leaving the six separable at a minimum pairwise dE76 of 10.9 and every tab label above 6.9:1

## [1.0.14] - 2026-09-05

### Changed

- Theme menu entry renamed to `Galaxa Light Theme - Concrete`, which groups the four sibling themes into one contiguous block in the theme picker. Only the display name registered with `IThemeManager` changes - the repository, the npm package and the PyPI distribution keep their identifiers
- Package and plugin descriptions now name the dark sibling by its new menu entry, `Galaxa Dark Theme - Concrete`

## [1.0.13] - 2026-09-05

### Added

- First release to npm and PyPI. Light neutral-gray theme in the Win95 light-gray convention, the light counterpart of the Concrete dark theme, built to reduce eye strain
- Galata UI tests covering the launcher and a notebook rendering

### Changed

- Theme menu entry is `Concrete Light Theme`; the vendor prefix was dropped from the display name and the package description

### Fixed

- ANSI traceback output is legible on a light canvas. Class-based foregrounds are redrawn from the theme palette, and 256-colour and 24-bit spans, which core emits as inline styles reachable by no colour class, are repainted through an attribute selector scoped to stderr
- Alert panels are separable without colour discrimination. Panels and borders are spread by lightness rather than hue, verified against a deuteranopia simulation
- Markdown links inside alert panels reach at least 4.94:1; core does not repaint them, so the contrast is set at the token
- Destructive buttons draw from the muted error scale, and Settings, Restore to Defaults no longer renders at 1.37:1

# Changelog

All notable changes to **GridfinityGeneratorPlus** are documented in this file.

## [1.8.0.0] - 2026-11-08

### Added
- **Non-rectangular drawers:** in **Use this layout**, **Edit drawer shape** lets you click cells out of the drawer (L-shapes, notches, cut corners). The shape is saved with each set, and **Reset to rectangle** puts it back.
- **Independent baseplates and bins:** **Generate baseplates** and **Generate bins** checkboxes (top of the section) build either or both from the same shape.
- **Padding location:** choose where leftover space goes: centered, left or right, and centered, front or back.
- **Draw bins by hand, any shape:** click cells to build a bin of any connected shape (such as an L) that becomes one irregular bin, or click one corner and **Shift+click** the opposite corner to fill a rectangle.

### Changed
- **Fewer, bigger baseplates:** baseplates are tiled to your printer bed over the whole drawer first, and the cells that aren't part of the drawer are then cut out of those plates ("Removed cells" steps just before the Final baseplate cut).
- **A calmer drawer section:** Grid and printer bed, Drawer shape, Bins and Drawer details are now collapsible sub-sections, and **Update Preview / Generate drawer / Clear Preview** live in the pinned bar like the other tabs.
- **Smarter plate grouping** for shaped drawers: plates are regrouped and merged where that avoids tiny pieces.

### Fixed
- Fixed an error logged when changing the theme with the Themes tab active.

## [1.7.1.0] - 2026-11-08

### Changed
- **Pinned action bar:** Update Preview, Generate and Clear Preview now sit in a bar pinned to the bottom of the palette, always visible however far you've scrolled. They act on the active tab (Bin or Baseplate). The add-in title and version live in the same bar.
- **One toast, always visible:** consolidated duplicate notification bars into a single toast in the pinned bar.

### Fixed
- **A just-generated part was treated as a preview again:** after Preview → Generate, the next Update Preview deleted the generated component, and switching Bin/Baseplate showed a spurious "Replace preview?" prompt.
- **Zero-size bins and baseplates:** a width/length of 0 is accepted when a matching half-unit edge is checked (e.g. a half-size bin).
- **Too-small compartments are caught:** a compartment grid whose cells are too small to build is now flagged on the Grid width/length fields instead of failing during Generate.

## [1.7.0.0] - 2026-11-07

### Added
- **Whole-drawer layouts (Grid Optimizer tab):** after you Calculate, the new **Use this layout** section turns an opening into a full set of baseplates and bins (auto-tiled to your printer bed, auto-filled or drawn by hand on a drawer-wide grid, built as one nested component with progress dialog and one Undo step).
- **Generate promotes an unchanged preview:** if the live preview was built from exactly the current settings, Generate finalizes it with no rebuild.
- **Collapsed-section summaries** on Bin (Basic size, Dimensions, Body) and Baseplate (Main dimensions, Features).

### Fixed
- **Scoop fixes:** left/right scoops on narrow (1u or half-width) bins no longer fail, scoop radius is limited to what fits in the bin's width/length, and unavoidable skipped back-edge rounding no longer logs errors.

## [1.6.0.0] - 2026-11-07

### Added
- **Scoop on any side:** Front / Left / Back / Right checkboxes in the Scoop section (enabled when **Add scoop** is checked); any combination works, and selected sides blend at the corners.
- **Hybrid Design check:** Hybrid Design is required for Preview and Generate, with a clear dialog explaining how to convert the design.

### Fixed
- Better tooltips and small fixes for Scoop max radius and Tab position, plus a fix for an error logged when the Tab position field was cleared.

## [1.5.0.0] - 2026-11-06

### Changed
- **A calmer first launch:** most sections now start collapsed, remember their open/closed state between sessions, show a live one-line summary when collapsed, and offer **Expand all / Collapse all** links.
- **Explanatory tooltips:** new ⓘ tooltips on unit and dimension settings explain Gridfinity units vs. millimetres and quote the Gridfinity standards; labels now read "(units)" instead of "(u)".
- **Configurations moved to the top** of the Bin and Baseplate tabs, and a new Bin **Advanced** section holds lip notches and magnet cutout tabs.
- **Fields gray out when their checkbox is off**, and **checkboxes are now left-aligned** next to their text.
- **Consistent directions:** baseplate side padding is now Left/Back/Right/Front, matching Fusion's view cube and the half-unit edge checkboxes.

## [1.4.2.0] - 2026-09-07

### Fixed
- **Fixed the palette going invisible on multi-monitor setups:** the saved position is now checked against Fusion's actual display on open and remapped onto it when they don't match. Added a standalone `PaletteDisplayCheck` script (Scripts and Add-Ins → Scripts) for troubleshooting.

## [1.4.1.0] - 2026-08-08

### Fixed
- **Font Family / Base Font Size now reach every control:** buttons, dropdowns, and text fields in the palette now track the Themes tab's font settings.

## [1.4.0.0] - 2026-08-07

### Added
- **CSS-bundle theme import/export:** import/export a multi-theme `style.css` bundle alongside single-theme `.theme.json` files.
- **Factory Reset for Themes:** clears every imported theme and resets font settings back to default (with confirmation prompt).

### Changed
- **Fleet UI standardization:** renamed the "Theme" tab to **Themes** and made **Common Settings** a collapsible section.
- **Accessibility pass:** WCAG AA button text contrast (`--btn-primary-text`/`--btn-danger-text`), keyboard focus rings on all controls, and themed confirmation-modal backdrop.

## [1.3.0.0] - 2026-08-01

### Added
- **New palette header:** top header bar with the add-in title, version, and theme selector.

### Fixed
- **Tab bar visual fix:** corrected inconsistent CSS that gave tab buttons a boxed border instead of the intended flat underline style.

## [1.2.1.0] - 2026-07-21

### Fixed
- **Fixed a crash generating Shelled bins:** reverted a bin-foot/wall alignment change from v1.2.0 that caused `Shell1 / Compute Failed // ASM_REM_NO_SOLUTION`.
- **Fixed off-center baseplate cutout openings:** baseplate grid openings now center evenly on all four sides.

## [1.2.0.0] - 2026-07-21

### Added
- **Half-unit edge support for bins and baseplates:** Left/Right/Front/Back checkboxes add a half-unit-wide strip (with automatic quarter-size corner cells); core width/length can be 0 when half-edges supply that axis.
- **DXF-ready sketch for laser-cut baseplates:** new "Generate DXF-ready sketch" option on the Baseplate tab.

## [1.1.2.0] - 2026-07-20

### Fixed
- **Fixed tripled bodies in stacked baseplates:** generating a Stackable baseplate with Stack Count > 1 no longer creates 3x coincident bodies.

## [1.1.1] - 2026-07-18

### Fixed
- **Fixed a notch in the bin base's bottom edge:** multi-cell bins now build their base at its final clearance-adjusted size from the first sketch.
- **Dependent checkbox fixes:** unchecking **With lip** or **Add magnet cutouts** now also unchecks and disables their dependent sub-options.

## [1.0.0.0] - 2026-07-15

### Added
- Initial release of **GridfinityGeneratorPlus** with a unified persistent palette, per-component attribute persistence (**Edit Active Component**), Grid Optimizer, Stackable baseplates, and Themes tab.

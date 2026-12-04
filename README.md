# GridfinityGeneratorPlus
**Version:** 1.8.0.0

**Author:** Ed Johnson (Making With An EdJ)

November, 2026

**A Fusion add-in designed to make generating, previewing, and revisiting Gridfinity parts fast, intuitive, and future-proof with creation settings that aren't lost to time.**

<img src="GFPlusAppIcon.png" alt="App Icon" width="300">

## Introduction: The "Why" and "What"

The original GridfinityGenerator add-in is a great parametric bin/baseplate generator, but it works through two separate command dialogs that don't share settings, offer no preview before committing, and forget everything about how a part was built the moment you click OK — so revisiting a design months later, or handing the file to someone else, means starting from scratch. GridfinityGeneratorPlus keeps the original's proven geometry engine and rebuilds the interface and workflow around it.

**GridfinityGeneratorPlus** is a Fusion add-in designed to make generating, previewing, and revisiting Gridfinity parts fast and durable.

* **Feature 1: One persistent palette, not two dialogs.** Bin, Baseplate, Grid Optimizer, and Theme all live in a single dockable palette with shared "Common settings," live Update Preview / Generate / Clear Preview, and named saved configurations per tab.
* **Feature 2: Settings travel with the file.** Every generated part remembers the exact parameters that built it, stored directly on the component itself. Reopen a design months later, or share the `.f3d` with someone else running this add-in, and click **Edit Active Component** to pick up right where you left off.
* **Feature 3: Grid Optimizer.** Building a custom (non-42mm) grid to fit a specific drawer or cabinet? Enter your real measurements and let the optimizer recommend a pitch that minimizes wasted space, instead of guessing.
* **Feature 4: Stackable baseplates.** A fourth baseplate type, made symmetric top-to-bottom so it can be printed and physically stacked with no overhang, with configurable interface layers between plates.
* **Feature 5: Themes tab.** Customize the palette's appearance — built-in themes, automatic OS dark-mode following, and import/export of your own custom themes as either a single `.theme.json` file or a multi-theme `style.css` bundle.
* **Feature 6: Half-unit grid support & DXF export for laser cutting.** Add a half-unit-wide strip to any edge (Left/Right/Front/Back) of a bin or baseplate — where two checked edges meet at a corner, that cell automatically becomes quarter-size, no extra configuration needed. Baseplates can also generate a DXF-ready sketch for laser-cut fabrication.

* **Feature 7: Whole-drawer layouts.** From a Grid Optimizer result, lay out and build a complete drawer in one step: baseplates auto-tiled to your printer bed, plus bins auto-filled or drawn by hand, all as one nested component. Drawers can be non-rectangular (L-shapes, notches), with baseplates cut to fit and bins of any connected shape.

---
## ✨ What's New in v1.8

* **Non-rectangular drawers.** In **Use this layout**, **Edit drawer shape** lets you click cells out of the drawer (L-shapes, notches, cut corners). The shape is saved with each set, and **Reset to rectangle** puts it back.
* **Fewer, bigger baseplates.** Baseplates are tiled to your printer bed over the whole drawer first, and the cells that aren't part of the drawer are then cut out of those plates ("Removed cells" steps just before the Final baseplate cut). The new cut edges sit on the cell seams with rounded inside and outside corners. A tile whose cells end up in separate pieces falls back to plain rectangles, and an option turns cut-outs off.
* **Independent baseplates and bins.** **Generate baseplates** and **Generate bins** checkboxes (top of the section) build either or both, from the same shape.
* **Padding location.** Choose where leftover space goes: centered, left or right, and centered, front or back.
* **Draw bins by hand, any shape.** Click cells to build a bin of any connected shape (such as an L) that becomes one irregular bin, or click one corner and **Shift+click** the opposite corner to fill a rectangle. Irregular bins are a base-and-walls outline with one open cavity (no lip, scoop, label tab or compartments yet; Shelled is built Hollow), and they can't be re-opened with Edit Active Component.
* **A calmer drawer section.** Grid and printer bed, Drawer shape, Bins and Drawer details are now collapsible sub-sections that open when you need them, and **Update Preview / Generate drawer / Clear Preview** live in the pinned bar like the other tabs.
* **Smarter plate grouping** for shaped drawers: plates are regrouped and merged where that avoids tiny pieces.
* **Fixed:** an error logged when changing the theme with the Themes tab active.

*For older release notes, please see the **[CHANGELOG](CHANGELOG.md)**.*

## Installation

### Manual Installation Options

This add-in requires a quick manual installation. You can choose to install it in Fusion's default directory or a custom folder of your choice.

#### Option 1: Install in the Default Fusion Directory
1. **Download:** Download the latest release ZIP (`GridfinityGeneratorPlus-vX.Y.Z.zip`) from the [Latest Release](https://github.com/edjohnson100/GridfinityGeneratorPlus/releases/latest) and extract the `GridfinityGeneratorPlus` folder (it is already named correctly for Fusion).
   *(Alternatively, download the [GridfinityGeneratorPlus Main Branch](https://github.com/edjohnson100/GridfinityGeneratorPlus/archive/refs/heads/main.zip) or use the green `Code` button → **Download ZIP**, then extract and rename `GridfinityGeneratorPlus-main` to `GridfinityGeneratorPlus` — Fusion requires the folder name to match the add-in name exactly.)*
2. **Move the Folder:** Move the entire `GridfinityGeneratorPlus` folder into your native Fusion Add-Ins directory:
   * **Windows:** `%appdata%\Autodesk\Autodesk Fusion 360\API\AddIns`
     * *Note: This path is hidden by default in Windows. Copy and paste the entire path above into the File Explorer address bar to navigate there directly, bypassing the need to toggle hidden files/folders on.*
   * **Mac:** `~/Library/Application Support/Autodesk/Autodesk Fusion 360/API/AddIns`
     * *Note: `~/Library` is hidden by default on macOS as well. In Finder, press `Cmd+Shift+G` (Go to Folder), paste the path above, and press Enter to navigate there directly.*
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Run the Add-in:** Make sure the **Add-Ins** filter checkbox is checked. You should see **GridfinityGeneratorPlus** in the list of add-ins. You may want to check the **Run on startup** option so it automatically runs when Fusion starts. Click the **Run** icon to execute the add-in.

#### Option 2: Install in a Custom Directory
1. **Download:** Download the latest release ZIP (`GridfinityGeneratorPlus-vX.Y.Z.zip`) from the [Latest Release](https://github.com/edjohnson100/GridfinityGeneratorPlus/releases/latest) and extract the `GridfinityGeneratorPlus` folder (it is already named correctly for Fusion).
   *(Alternatively, download the [GridfinityGeneratorPlus Main Branch](https://github.com/edjohnson100/GridfinityGeneratorPlus/archive/refs/heads/main.zip) or use the green `Code` button → **Download ZIP**, then extract and rename `GridfinityGeneratorPlus-main` to `GridfinityGeneratorPlus` — Fusion requires the folder name to match the add-in name exactly.)*
2. **Organize:** Create a dedicated folder on your computer for your Fusion tools (e.g., `Documents\Fusion_Tools`) and move the `GridfinityGeneratorPlus` folder inside it.
3. **Open Fusion:** Press `Shift + S` to open the **Scripts and Add-Ins** dialog.
4. **Add the Add-in:** Click the grey **"+"** icon next to the search box at the top of the dialog and select **Script or add-in from device**.
5. **Locate:** Navigate to your custom folder, select the `GridfinityGeneratorPlus` folder, and click **Select Folder**.
6. **Run the Add-in:** Make sure the **Add-Ins** filter checkbox is checked. You should see **GridfinityGeneratorPlus** in the list of add-ins. You may want to check the **Run on startup** option so it automatically runs when Fusion starts. Click the **Run** icon to execute the add-in.

## Using GridfinityGeneratorPlus

### The Gridfinity Generator Palette
In the **DESIGN** workspace, find the **SOLID** toolbar panel's **CREATE** dropdown and select **"GridfinityGeneratorPlus"** to open the palette. It stays docked and open across your session — set your Common settings once, then switch between tabs as needed.

* **Common settings panel:** base grid unit, XY clearance, and magnet cutout size, shared by both Bin and Baseplate so they always stay compatible with each other.
* **Update Preview / Generate / Clear Preview:** preview a part in the viewport before committing to it, make it permanent when you're happy, or discard the preview entirely.
* **Configurations:** save, load, and delete named presets per tab (Bin, Baseplate, Grid Optimizer), so a frequently-used setup is always one click away.
* **Collapsible sections & tooltips:** most sections start collapsed so a new user sees a short list of options; hover the ⓘ icons for plain-language explanations of units vs. millimetres. Your open/closed choices are remembered.

### Edit Active Component
Activate a previously generated Gridfinity part in the Fusion browser by hovering over the component name and clicking the radio button that appears to the righ of the name, then click **Edit Active Component** at the top of the palette — it reloads the exact settings used to build that part.

* **Tip:** this requires the design to be in **Hybrid** design mode (Document Settings → Design → Hybrid). If you click **Update Preview** or **Generate** in a Part or Assembly design, a dialog explains how to convert the design — your entered values aren't lost, so just convert and try again.

For the complete usage guide, including every tab, field, and workflow in detail, see [GGPlus_Help.md](docs/GGPlus_Help.md).

## Tech Stack

For the fellow coders and makers out there, here is how GridfinityGeneratorPlus was built:

* **Language:** Python (Fusion API)
* **Interface:** HTML/CSS/JavaScript (Palette)
* **Data Storage:** Each generated part's settings are stored as a Fusion component attribute directly tied to the component, so they travel with the `.f3d` file itself. Add-in preferences (window geometry, active theme), saved configurations, and imported themes are stored locally as JSON alongside the add-in.

## Acknowledgements & Credits

* **[Gridfinity by Zack Freedman](https://www.youtube.com/c/ZackFreedman/about)** 

* **Original Work:** GridfinityGeneratorPlus is a fork of **[GridfinityGenerator](https://github.com/Le0Michine/FusionGridfinityGenerator) by Lev Mishin**. The core parametric geometry — the base/foot profile, bin body construction, and baseplate generation — originates from his original work, without which this fork wouldn't exist.
* **Developer:** Ed Johnson ([Making With An EdJ](https://www.youtube.com/@makingwithanedj))
* **AI Assistance:** Developed with coding assistance from Claude (Anthropic).
* **Lucy (The Cavachon Puppy):**
***Chief Wellness Officer & Director of Mandatory Breaks***
    * Thank you for ensuring I maintained healthy circulation by interrupting my deep coding sessions with urgent requests for play.
* **License:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

---

## ❤️ Support the Maker (and Lucy!)

I develop these tools to improve my own workflows and love sharing them with the community. If you find GridfinityGeneratorPlus useful and want to say thanks, feel free to **[buy Lucy a dog treat on Ko-fi](https://ko-fi.com/makingwithanedj)**!

***

*Happy Making!*
*— EdJ*

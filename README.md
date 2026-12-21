# DexExplorer

A modified version of Dex Explorer 5.0.2 with a reliable Insert Object menu and an undo/redo history for object editing. The original interface and theme are preserved.

## Update — Undo / Redo

- Added Undo and Redo arrows next to the Explorer search bar.
- Added Undo and Redo entries to the right-click menu.
- Added keyboard shortcuts: `Ctrl + Z` to undo, `Ctrl + Y` or `Ctrl + Shift + Z` to redo.
- Stores the last 50 editing actions in memory.
- Supports object creation, deletion, duplication, cut and paste, renaming, reparenting, grouping, ungrouping, and changes to properties and attributes.
- Groups edits to multiple selected objects into a single history entry.
- Keeps removed objects temporarily so they can be restored with their children and properties.
- Disables the arrows when there is nothing to undo or redo.

## Bug fixes

- Fixed an issue where **Insert Object** could open without displaying its class list.
- Menu dimensions are calculated from the actual entries rather than waiting for the UI layout to update.
- Context menus are kept within the screen bounds, including on smaller screens.
- Improved menu close handling to prevent outdated input events from hiding a newly opened menu.

## Usage

For authorized development and testing only. Review the source and verify the revision before testing in an isolated Roblox environment that you own. This project is not a standard Roblox Studio plugin.

Keep test changes separate from production data.

## Notes

The history is session-only and tracks edits made through DexExplorer. It cannot undo changes made by the server or other scripts, and some locked or externally destroyed instances may not be restorable.

Use this tool only in Roblox experiences you own or have permission to test.

## Credits and license

Based on [BOXLEGENDARY/Dex](https://github.com/BOXLEGENDARY/Dex), with credit to ZxL, chillz (DexPlusPlus), and Moon (original Dex Explorer).

Distributed under the [MIT License](LICENSE).

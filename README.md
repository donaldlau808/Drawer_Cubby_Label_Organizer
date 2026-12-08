# CubbyMap — Steel Scoop-Bin Drawer & Cubby Label Organizer

**CubbyMap** (`drawer_cubby_label_organizer.html`) is a single-file, browser-based organizer for mapping and printing insert sheets for compartmentalized workshop drawers and parts cabinets (such as 32-bin steel scoop-bin drawers).

No installation, backend server, or build step is required—just open the HTML file in any modern web browser.

---

## Quick Start

1. **Open the App:** Double-click `drawer_cubby_label_organizer.html` to open it in Chrome, Edge, Firefox, or Safari.
2. **Name Your Drawer:** Click the drawer title (`Drawer 1`) and subtitle (`Cabinet A • ...`) at the top of the workspace to label its physical location.
3. **Fill Out Cubbies:** Click any compartment (`A1`, `B1`, etc.) to enter the **item name** and bottom **Part # / Qty** line.
4. **Print or Export:** Click **Print...** to print directly from your browser, or click **Export Printable (.html)** to save a self-contained printable sheet that can also be reloaded back into the editor later.

---

## Features & How to Use

### 1. Managing Multiple Drawers (Left Sidebar)
* **Add Drawer:** Click **+ Add Drawer** to create a new drawer in your set.
* **Reorder, Duplicate, or Delete:** Hover over any drawer in the sidebar to move it up/down, duplicate its layout and labels, or delete it.
* **Auto-Save:** All changes save automatically to your browser's `localStorage` as you type.

### 2. Editing & Color-Coding Cubbies
* **Two-Line Labels:** Each cubby has a top multi-line field for the **item description** and a bottom monospace field for **part numbers, sizes, or quantities**.
* **Color Tags:** Click the circular dot in the top-right corner of any cubby to assign a color category (`None`, `Red`, `Amber`, `Emerald`, `Blue`, or `Violet`).
* **Sample & Clear Tools:** Use **Sample Labels** in the top toolbar to populate an example hardware layout, or **Clear Drawer** to wipe the active drawer.

### 3. Physical Orientation, View Modes & Grid Sizing
* **Drawer View vs. Print Sheet Preview:** Switch between the realistic brushed-steel scoop-bin view and a high-contrast white paper preview while editing.
* **Physical 90° Rotation:** Click the orientation button (e.g., **`4×8 • Latch Left`**) to rotate the drawer 90°. Cubby contents rotate with the tray so every item stays in its true physical position relative to the **Latch** and **Piano Hinge**.
* **Custom Grid Size:** Click **Grid Size** to set custom dimensions from `1×1` up to `16×16` (`A–P` columns, `1–16` rows) or choose presets (`4×8 Std`, `8×4 Wide`, `6×4`, `4×4`).

### 4. Global Search Across All Drawers
* Press **`/`** or **`Ctrl + K`** (or click the top search bar) to search across every drawer simultaneously by **item name**, **part number/quantity**, **coordinate** (e.g., `B4`), or **color name** (e.g., `Blue`).
* Click any search result to jump straight to that drawer and highlight the matching cubby.

### 5. Printing & Round-Trip File Workflow
* **Direct In-App Print:** Click **Print...** in the top-right bar to print either the **Current Drawer** or **All Drawers** (formatted to fit one drawer insert per page).
* **Export Printable (`.html`):** Downloads `drawer-labels.html`, a standalone file with built-in font scaling (`Small`, `Medium`, `Large`, `XL`) and checkboxes to choose which drawers to print.
* **Reload Anytime (Round-Trip Editing):** Exported `drawer-labels.html` files embed your complete multi-drawer data inside themselves. Drag and drop `drawer-labels.html` (or a `drawer-labels-backup.json` file) anywhere onto the CubbyMap window—or click **Load File**—to restore and edit your drawers on any computer.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| **`Tab` / `Shift + Tab`** | Jump directly to the next or previous cubby (when **Fast Tab** is enabled) |
| **`Alt + Arrow Keys`** | Move 2D between adjacent cubbies (Up, Down, Left, Right) |
| **`/`** or **`Ctrl + K`** | Focus the global search bar |
| **`Esc`** | Close open dropdowns, color palettes, or confirmation dialogs |
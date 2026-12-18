# Interface and viewport

[Artist guide](README.md)

## Enter numbers while Shift is already held

If Shift is held before you activate a numeric field, the top-row number keys enter
digits instead of shifted punctuation. This works throughout numeric property fields,
including sliders, popups and the Smooth brush settings. Minus and decimal punctuation
also work, and Ctrl+A and clipboard shortcuts remain available while you keep Shift held.

The numeric keypad also accepts digits and its decimal point with Shift held,
including on Windows when those keys produce no text character. For the keypad,
Shift can be pressed before or after activating the numeric field.

To enter a formula using shifted symbols such as `*`, `(` or `)`, release Shift once
inside the field, then press it again when needed. Shift pressed after editing starts
keeps its normal symbol behavior. Shift-arrow selection and ordinary text fields retain
their existing behavior; this change does not alter modal transform numeric input.

## Organize Quick Favorites

Open **Preferences > Interface > Quick Favorites**, or choose **Manage Quick Favorites…** at the bottom of the **Q** menu.

Choose the editor and context, then use **Up/Down** to reorder commands and **−** to remove them. Different modes have their own lists. Top Bar and Properties entries appear as separate groups.

Add commands through their usual right-click menu. Save preferences, or use Auto-Save Preferences, to keep your changes.

<img src="../media/quick_favorites_menu.png" alt="Q menu with Manage Quick Favorites" width="285">

<img src="../media/quick_favorites_preferences.png" alt="Quick Favorites preferences with editor and context selectors and separate 3D Viewport and Properties lists" width="642">

## Continue your view across workspaces

Switching workspaces carries your last-used 3D view into the destination workspace: position, orbit, zoom and visibility follow you.

Shading and overlays stay specific to each workspace, so Layout can remain Solid while Shading stays in Material Preview. Other viewports and locked Quad View panels keep their own views. Workspaces pinned to different scenes are kept separate.

Local View and Local Collections follow the view too. Leaving Local View returns to the view you had before isolation.

## Keep useful references in Local View

Scene lights can continue lighting isolated objects in Material Preview and Rendered views without cluttering the view with their light widgets. Existing lighting and visibility settings still apply.

To keep camera references while isolating, enable **Camera Data Properties > Background Images > Keep in Local View** for the camera you use.

<img src="../media/keep_in_local_view.png" alt="Camera Data Properties showing Background Images with Keep in Local View enabled" width="452">

## Edit the selection together

Compatible edits to modifiers, materials and Mesh Data Geometry Data apply to the selected objects by default. This includes many modifier commands, material choices and slots, and adding or clearing supported geometry data.

Dragging a value keeps the existing differences where the control supports it; typing assigns the entered value. Alt does not restrict these edits to the active object.

When you want to affect one object, select only that object. Material node editing and face material assignment keep their usual workflows.

## Read selections more easily

Coincident objects and bones keep the selected element's highlight visible, with the selected active element taking priority.

In the Outliner, collections containing selected objects stay highlighted even when collapsed. A selected object inside a collection has a fill 45% brighter than its containing collections, within the theme's color range. The active selected object's row has an outline.

Enabled restriction icons on a collection dim to 30% opacity when the corresponding restriction applies inside it:

| Icon | What the dimmed state indicates |
| --- | --- |
| Eye | A contained object is temporarily hidden in the current View Layer. |
| Monitor or camera | A contained object is disabled in viewports or renders, respectively. |
| Disable Selection | A contained object or nested collection has selection disabled. |
| Exclude from View Layer | A nested collection is excluded from the current View Layer. |

The indicators work with closed collections and linked data. Clicking a control changes the collection's own setting.

**Shift-click** selects a range and makes the clicked endpoint active. **Ctrl+Shift-click** adds a range.

<img src="../media/outliner_collection_highlight.png" alt="Default Blender and Bmax comparison showing selected objects and their ancestor collections highlighted in the Outliner" width="720">

<img src="../media/selection_outliner.gif" alt="Shift-clicking an Outliner range makes the last clicked object active while keeping the range selected" width="302">

<img src="../media/highlightSelection.webp" alt="Comparing selection visibility on coincident empty objects in official Blender and Bmax" width="720">

## Customize guide visibility

Open **Preferences > Themes > 3D Viewport > Hair Curves** for guide Width, Selected and Unselected colors. These affect editable guides, not strand thickness or generated hairs.

**Occluded Selection Outline** in the 3D Viewport theme controls the color and opacity of object outlines behind geometry.

<img src="../media/occluded_selection.gif" alt="Changing the color and transparency of occluded object selection outlines in the 3D Viewport theme" width="720">

## Color instances consistently

In **Viewport Shading > Random** color settings, enable **Instances** to group random colors by geometry source. The **Object Info** shader node has a separate Instances option for its Random output.

This helps related instances share a color. Realized instances behave as ordinary geometry. Colors may differ when opening the project in official Blender.

<img src="../media/instance_overlays.gif" alt="Toggling shared random colors for instances in viewport Object and Wireframe shading" width="640">

<img src="../media/random_instance_material_editor.gif" alt="Toggling the Object Info Instances option to share material random values between linked objects" width="524">

## Choose your language

Bmax-specific controls are translated into Japanese, French, Spanish, Simplified Chinese, German, Russian, Portuguese, Brazilian Portuguese and Italian.

Choose a language in **Preferences > Interface** and enable translation for Interface, Tooltips and Reports as desired.

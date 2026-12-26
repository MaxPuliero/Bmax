# What's new in Bmax

[Artist guide](README.md) · [Download](https://maxpuliero.gumroad.com/l/bmax)

These are the latest improvements in Bmax development. They are planned for the next public Windows package; check the download's release notes before expecting them in your installed version.

## December 26, 2026 — UV zoom and layout export

Ctrl + middle mouse drag now zooms out more gently in the UV and Image Editors. You can also [export a UV layout](uv.md#export-a-uv-layout) from the Image menu when the UV menu is hidden, including while painting textures.

### Grease Pencil in Draw Mode

Choose the Lasso and draw around a stroke. The selected stroke shows its highlight again while the others keep their original appearance.

## December 17, 2026 — Outliner, Sculpt masks and vertex groups

- The Outliner distinguishes selected objects from their collections and dims collection restriction icons when a restriction applies inside. [Outliner indicators](interface.md#read-selections-more-easily)
- Mask Extract and Mask Slice to New Object carry over material assignments, face shading and object scale. [Sculpt mask tools](sculpt.md#extract-or-slice-a-mask)
- Vertex Groups supports range selection, weight inversion, deform-first grouping and icons for deform bones and zero-weight groups. [Vertex group controls](rigging.md#work-with-vertex-groups)

## December 9, 2026 — Blender 5.3.1

Bmax 5.3 now includes Blender 5.3.1 bug fixes. The local Windows build passed
compatibility checks with Bmax 5.3.0 files.

## November 13, 2026 — Editable Smooth and Shift-friendly numeric fields

Available in the verified local Bmax 5.2.3 and 5.3 builds; the public Windows package
has not been replaced with this update.

- Hold **Shift** over a brush viewport to select Smooth before drawing and edit its actual settings.
- Keep the smoothing brush active between strokes; release Shift to restore the preceding brush. Color painting uses Blur.
- Type numeric values in property fields while Shift is held, including keypad digits and decimal input on Windows.
- Use Ctrl+A and clipboard shortcuts without releasing an initial Shift hold. For top-row expression symbols, release Shift once inside the field, then press it as needed.

[Sculpting and painting](sculpt.md#edit-smooth-while-holding-shift) · [Numeric entry](interface.md#enter-numbers-while-shift-is-already-held)

## November 11, 2026 — Choose which textures to save

Available in the verified local Bmax 5.2.3 and 5.3 builds; the public Windows package
has not been replaced with this update.

- Expand **Modified Images** in the project-save confirmation to inspect names and destinations.
- Select individual images or use the global checkbox to select or deselect all saveable images.
- Scroll through a compact list while Save and Cancel remain visible.
- Treat each UDIM set as one image with a single checkbox.
- Save only selected images; unselected external files stay unchanged and their images stay modified in memory.

The list appears with **Save Modified Images: Ask**. The separate close-file prompt
and **Image > Save All Modified** retain their existing behavior.

[Saving and compatibility](compatibility.md#choose-which-modified-images-to-save)

## November 9, 2026 — Clearer UV editing

- Shell outlines stay beneath UV edges, selected and unselected vertices, and pin markers.
- Pins stay visible in Edge and Face modes.
- Pin, Unpin and Invert Pins work directly with selected edges and faces.

[UV editing guide](uv.md)

## November 7, 2026 — More control over sculpting and color

- Repeat Last Stroke builds up the last geometry stroke with the **1** shortcut.
- Symmetrize Blend averages matching sides, respects masks and can blend painted color.
- Multires Color Filter supports all ten color filter modes.
- Color sampling reads the painted Multires color correctly after subdivision and level changes.

[Sculpting and painting guide](sculpt.md)

## November 5, 2026 — Brush depth limits

- Capture a Persistent Base and control outward/inward brush movement separately.
- Keep the reference through brush Undo and changes between Object and Sculpt Mode.
- Clear the reference with Flush Persistent.

[Sculpting and painting guide](sculpt.md)

## November 4, 2026 — Smoother everyday work

- Organize Quick Favorites from Preferences or the Q menu.
- Carry your 3D view between workspaces while retaining each workspace's shading.
- Create a compatible project copy with Save as Official.
- Apply supported property edits to the selection without an Alt exception.

[Interface guide](interface.md) · [Saving and compatibility](compatibility.md)

## More Bmax tools

Explore the guides for Sculpt Layers, Multires painting, bone display controls, UV diagnostics, scan cleanup and viewport improvements.

# Rigging

[Artist guide](README.md)

## Make bones readable at any length

Select bones in **Edit or Pose Mode**, then open **N sidebar > Item**.

- **Octahedral Radius** changes the width of the bone display and the size of its head/tail spheres independently of bone length.
- **Axis Size** changes the length of the displayed local axes independently of the bone's width and length.

Use a smaller radius for dense finger rigs and a larger one for controls you need to spot quickly. These are display controls; they do not change your rig's deformation or constraints.

Octahedral bodies meet their endpoint spheres cleanly, including connected joints. Segmented Bendy Bones appear connected in Octahedral display; the box-shaped B-Bone display remains available separately.

![Octahedral Radius demonstration](../media/bmax_radius.webp)

![Axis Size demonstration](../media/bmax_axis.webp)

## Less clutter while posing

Enable **Names** or **Axes** in the armature's display settings. Bmax shows them for selected bones in Edit/Pose Mode. Enabled axes remain visible in front of geometry, helping you read bone orientation inside a character.

Names and axes are hidden in Object Mode and return when you enter Edit/Pose Mode. Hiding bones carries between Edit and Pose Mode.

![Selected bone names demonstration](../media/bmax_name.webp)

## Align bones to a master

In armature Edit Mode, select the bones to align and make the reference bone active. Run **Align Master** from **F3**.

The selected bones align to the active bone. Open **Adjust Last Operation** or press **F9** to choose which X/Y/Z orientation components to match. Bone lengths are preserved; connected chains adjust to stay joined.

## Work with vertex groups

Open **Properties > Object Data > Vertex Groups** on a mesh. Deform groups
appear first, followed by regular groups. Filtering and sorting preserve the
two blocks and the stored vertex group order.

A bone icon identifies a weighted group bound to a bone with **Deform** enabled.
The vertex group icon identifies a weighted regular group. A warning replaces
either icon when a group is empty or all its weights are zero.

<img src="../media/vertex_group_status.png" alt="Vertex Groups list with separate selection icons and a compact group icon indicating deform, regular, or empty and zero-weight groups" width="214">

Click the group name to activate it while keeping the current viewport
selection. Double-click its name to rename it. This lets you select vertices
in the viewport, activate the destination group and click **Assign** or
**Remove**.

Click the selection icon at the left of each row to select its members.
In **Weight Paint**, the icon selects the matching deform bones. A group
without a selectable matching deform bone can still be made active for editing
its weights. In **Edit Mode**, list selection selects the groups' visible
vertices. When you remove a group from the selection, vertices shared with a
group that remains selected stay selected.

| Click on the selection icon | Selection |
| --- | --- |
| Click | Replace the selection. |
| Shift-click | Select a range in the displayed order. |
| Ctrl-click | Add or activate a group. Ctrl-click the active selected group to remove it. |
| Ctrl+Shift-click | Add a range. |
| Alt-click | Remove a group. |
| Alt+Shift-click | Remove a range. |

The active row has an outline and selected groups have a filled highlight. **Invert**
inverts the weights of the selected unlocked groups and follows the usual
vertex selection and paint-mask rules.

## More convenient starting defaults

New armatures and Add Bone start at **20 cm**, with scene units taken into account. New armatures use Octahedral display with **In Front** and **Wire** enabled. Add Bone also enables In Front/Wire on an existing armature.

New pose bones use **XYZ Euler** rotation. Existing bones retain their settings; duplication and extrusion preserve the source bone's display choices.

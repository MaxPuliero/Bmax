# Bmax feature inventory

Implementation [035f614a9c4f](https://github.com/MaxPuliero/Bmax/commit/035f614a9c4f6efb9f7ccb75b94203bb4b1c5f04). The executable reports the pre-commit base `dfb49be7d2b3` with local changes.

## UV zoom and layout export

Ctrl + middle mouse drag keeps the existing zoom-in speed. Zooming out uses the reciprocal factor for the same drag distance, including each time step in Continuous mode. Mouse wheel and trackpad gestures are unchanged.

With a mesh and an active UV map, choose **Image > Export UV Layout** when the UV menu is hidden. Outside Edit Mode, **All UVs** starts enabled so a previous face selection does not limit the export. In UV Edit Mode, **UV > Export UV Layout** keeps its existing behavior. Verified in the local 5.3.1 Release build. The Desktop and public packages are unchanged.

## Grease Pencil selection

In Draw Mode, selection tools highlight only the selected strokes. Switching to Edit Mode restores the usual visibility of unselected lines. Grease Pencil uses Blender’s stroke shader again, while Hair Curves keeps its own width and color controls. Verified in the local 5.3.1 Release build on OpenGL and Vulkan.

## Vertex group categories and weight warnings

Object Data Properties displays deform groups first, followed by regular groups
in a separate block. Filtering, sorting, and reverse sort preserve the two blocks
without changing the mesh's stored group order. Groups bound to a deforming bone
use the bone icon, and regular groups use the vertex group icon. A warning
replaces either icon if the group is empty or has no positive weights. The status follows
live mesh edits and stays available when armature deformation is temporarily
disabled in Weight Paint. Local OpenGL and Vulkan checks covered empty groups,
explicit zero weights, live Edit Mode changes, name filtering, and range
selection after reversing the sort order.

## Vertex group selection and weight inversion

In mesh Weight Paint or Edit Mode, click a vertex group name in Properties >
Object Data to activate it while preserving the viewport selection. Use Assign
or Remove with the current vertex selection. Double-click the name to rename
the group. Click the selection icon at the left of a row to replace the
selection. On this icon, Shift selects a range in the displayed list, Ctrl
adds or activates a group and toggles an already-active selected group,
Ctrl+Shift adds a range, and Alt removes a group or Alt+Shift removes a range.
The active group has an outline and selected groups have a filled highlight.
Native Edit Mode UI checks on both current builds verified activation, adding
a selected vertex with Assign, range and modifier clicks, and renaming without
changing the mesh selection. The compact icons were checked visually on weighted
deform and regular groups, an empty deform group, and a regular group with zero
weight.

In Weight Paint the selection icon selects the corresponding deform bones. Groups
without a selectable, same-name deform bone can still be made active for
weight editing. In Edit Mode it selects the visible vertices in the groups.
Vertices shared with another selected group remain selected when a group is
removed from the selection.

Invert in the panel uses the existing weight inversion operator on the
selected unlocked groups. It respects the normal vertex selection and paint
mask rules. Native list tests passed on OpenGL and Vulkan for replacement,
modifier clicks, overlapping vertex memberships, deform bones, and inverted
weights in both modes.

## Outliner selection and visibility, and Sculpt mask extraction

The Outliner uses a selection fill with RGB values 45% brighter than its
containing collections, within the theme color range. The active selected object
draws an outline around its highlight. The eye, monitor, render, and selection
icons on a collection draw at 30% opacity when a contained object has the
matching restriction. A nested collection with selection disabled also dims
the selection icon on its parents. The exclusion checkbox dims when a nested
collection is excluded from the current view layer. These indicators work with
collapsed rows and linked data. The controls still toggle their own collection.

Mask Extract and Mask Slice to New Object carry over material slots, including
object-level overrides, and preserve the smooth or flat shading of original
faces. Boundary and fill faces take their material and shading from an adjacent
retained face. The new object keeps the source scale, rotation mode, delta
transforms and parent, so vertices can stay in local space.

The local Bmax 5.3.1 Release INSTALL passed. OpenGL and Vulkan screenshots
confirmed the selection color, the outline on the active object, and per-column
opacity on nested collections, including collapsed rows and linked objects.
Selection and exclusion checks also switched between view layers to confirm
that exclusion indicators follow the active view layer. Sculpt checks covered
non-uniform and negative scale, a scaled parent, shrinkwrap, generated
boundary and fill faces, mixed smooth and flat shading, and material overrides.

## Blender 5.3.1 update (2026-12-09)

Bmax 5.3 now includes the fixes from Blender 5.3.1. Compatibility checks
passed on Bmax 5.3.0 files, armatures and painted Multires data. See the
[Windows build checks](BUILD_WINDOWS.md#blender-531-update-2026-12-09).

**Source publication, November 14:** verified 5.2.4 integration: `07ba31a998015f79cb13eff22bd4d56bc57d1fae` on `codex/bmax-5.2.4`. GPU requirements and local runtime hashes are documented below. Desktop/public binary packages remain unchanged. Earlier uncommitted-status statements describe the pre-publication audit.

## Local GPU runtimes, November 14

November 14 local runtime: **Bmax 5.3.0**, `D:\blender_build\Bmax5.3\bin\blender.exe`.
CUDA and OptiX detect the RTX 4070 Ti SUPER and pass real GPU-only renders;
OptiX denoising also passes. Precompiled HIP kernels are included for
19 AMD architectures. AMD hardware rendering remains untested.
The published 5.3 feature implementation is unchanged; the GPU build configuration is updated.
See [current build configuration and executable audit](BUILD_WINDOWS.md#cuda-optix-and-hip-rebuild-524-upgrade-2026-11-14).
Desktop/public packages are unchanged. Source and documentation updates are local;
no new commit or push was requested. Earlier build/version records below are historical.

**Local rebuild paths, November 13:** the current installed runtime for this checkout
is `D:\blender_build\Bmax5.3\bin\blender.exe`, rebuilt cleanly from `b70c7ea0` with the same
published feature implementation. Separate background and OpenGL/Vulkan smoke checks
passed. See [current build paths and executable audit](BUILD_WINDOWS.md#named-local-build-directories-2026-11-13).
Earlier build paths and hashes in the historical entries remain unchanged.

**November 13 source revision:** [1439605c](https://github.com/MaxPuliero/Bmax/commit/1439605c1ad6215d2c57c35691cb95f067ca24d1) on `codex/bmax-5.3` implements
Shift-held Smooth/Blur and global numeric editing, including the Windows numpad
case. Both version branches have separate implementation and documentation commits.
The installed binaries were built and verified from the same implementation before
committing; source publication does not replace Desktop copies or public downloads.

## Shift+numpad in numeric fields (2026-11-13 follow-up)

The numeric UI editor now derives keypad digits and the keypad decimal point from
the physical event code when Shift is held, including events with empty Unicode.
This works whether Shift is pressed before or after opening the field. It is limited
to Num/NumSlider fields without Ctrl/Alt/OS-Key/Hyper; ordinary text fields and
unshifted NumLock-off behavior retain their native handling. No DNA/shared layout changed.

The previous fix handled top-row digits but missed the reported Windows numpad path:
its tests supplied Unicode to the keypad event, while Shift+numpad can arrive with
none. This follow-up explicitly tests that missing-payload path instead of assuming
that the earlier keypad-with-Unicode case covered it.

13 native-event assertions per version/backend passed on OpenGL and Vulkan: every
keypad digit without Unicode, decimal point, Shift before/after field entry, negative
numbers, comma normalization, unchanged ordinary keypad input and modifier exclusions,
text-field isolation, top-row/expression regression checks, exact Smooth Strength and
brush restoration. A separate Windows input-injection UI check on the corrected 5.3
entered `1.5` through Shift+KP1, Shift+KP_Decimal, Shift+KP5 in a numeric field. The
edit was cancelled afterward. This is not a claim of testing every physical keyboard.

Both standard local runtimes are updated. The user confirmed the corrected numpad
behavior; the source revision is recorded above.
A complete auxiliary 5.3 runtime was also installed at
`D:\blender_build\bmax_5.3_numpad\bin\blender.exe` while the standard runtime was
occupied. It is byte-identical to the final standard 5.3 runtime. Existing user sessions
and Desktop copies were preserved; public packages were not replaced.

## Numeric fields with Shift already held (2026-11-13)

Implemented on both version branches in the source revision above, with separate
verified local runtimes. Desktop copies and the public package are unchanged.

The common UI numeric text editor now remembers whether Shift was held when entering
a Num/NumSlider field. While that initial hold continues, top-row number keys enter
digits, Minus enters a minus sign and Period/Comma enter a decimal point. Ctrl+A and
clipboard shortcuts are also available without releasing the initial Shift hold.
Releasing Shift restores normal symbol entry for the rest of that edit. Shift first
pressed after entering the field keeps the native Unicode symbols for expressions.

This applies to numeric property fields throughout the UI, including header/sidebar
controls, popups, ordinary object transforms, render properties and Smooth Strength.
Ordinary text fields, Shift-arrow selection, native text Undo/Redo modifiers and modal
transform numeric input retain their behavior. Ctrl/Alt/OS-Key/Hyper combinations do
not undergo digit remapping. Existing numpad decimal-comma handling is retained;
the follow-up above adds the missing-Unicode Shift+numpad path.
Only private TextEdit state in interface_handlers.cc changed; there is no DNA or
existing shared C++ layout change and no new preference or saved data.

The preceding binary reproduced the reported problem: Shift+123 inserted !@# and
failed evaluation, leaving the value unchanged. The corrected builds passed 22
native UI event checks each on OpenGL and Vulkan: all ten digits, signed decimals,
comma/numpad input with supplied Unicode, a top-row missing-Unicode case, sliders,
normal arithmetic and shifted operators, release/repress semantics, Ctrl+A, paste,
text selection, Esc, unchanged
ordinary text input, Object Location/Render resolution fields, and exact Smooth
Strength typing with restoration and retention. Clipboard content was restored.
Keyboard events were simulated; physical IME/layout combinations were not tested.

See [artist instructions](manual/interface.md#enter-numbers-while-shift-is-already-held)
and the [build audit](BUILD_WINDOWS.md#numeric-fields-with-shift-already-held-2026-11-13).

## Shift-held smoothing brush (2026-11-13)

Implemented on the separate `codex/bmax-5.2.3` and `codex/bmax-5.3` branches in the
source revision above. Both local Release runtimes are installed. Desktop copies
and the public download have not been replaced.

Pressing either Shift key over a brush viewport activates the essentials Smooth brush
before a stroke, exposing its actual header/Tool properties. Color paint modes use
Blur. Repeated strokes leave it active until Shift is released; edits to the smoothing
brush are retained. No temporary radius copy overwrites edits when starting a stroke
with Smooth/Blur already active. Native unified settings retain their sharing semantics.
Releasing Shift during a stroke restores the preceding brush after stroke completion.

Supported contexts: mesh Sculpt (geometry and color), Vertex Paint, Weight Paint,
Texture Paint, Image Editor Paint and Curves Sculpt. Native Mask/Slide Relax/Face Set
Shift behavior and Curves selection painting are preserved; non-brush tools and
Grease Pencil keymaps are unchanged. An explicit brush selection takes precedence
on release. Mode exit and window deactivation also end the hold outside a running stroke.

A pass-through modal operator owns the runtime timer and resolves Scene/Brush session
IDs against the current Main instead of retaining datablock pointers across undo.
No DNA or existing shared C++ structure layout changed. Default keymaps add Shift
press bindings; the native Shift stroke bindings are retained.

Validation: 72 native-event checks per version/backend for early activation, editable
header Strength, unchanged original settings, real repeated brush strokes, left/right
Shift, release during a stroke, modifier combinations, mode exit, non-brush tools and
Mask behavior. OpenGL and Vulkan passed. An additional 17 checks per version/backend
cover actual Smooth deformation, native geometry Undo/Redo, Sculpt color Blur without
geometry changes, Curves property retention and Image Editor painting. Combined-Shift
modifier states were simulated; physical simultaneous Shift keys, custom keymaps,
Grease Pencil and production files were not tested. Test fixtures seed a native undo
baseline before Undo/Redo; an earlier unseeded scripted fixture was discarded.

See [artist instructions](manual/sculpt.md#edit-smooth-while-holding-shift) and the
[build audit](BUILD_WINDOWS.md#shift-held-smoothing-brush-2026-11-13).

## Selective modified-image saving (2026-11-11)

Implementation: source commit [ae98b7b4](https://github.com/MaxPuliero/Bmax/commit/ae98b7b445fdb2776371c7227dce3c1989c7ac31)
on `codex/bmax-5.3`. The local runtime is installed and verified;
this source is included in the version-branch publication with the November 13 update.

Implemented on the separate Bmax 5.2.3 and 5.3 branches. The project-save popup
has a collapsible list with image names/destinations, individual selections,
a select-all checkbox with partial-selection state and a selected/saveable counter.
A native scrolling list initially shows at most six rows, with Save/Cancel outside
the scroll area; selections survive scrolling and collapsing. Each UDIM image is one
entry (with a tile count), never one checkbox per tile. Images that cannot be saved
directly are disabled and native warnings remain visible. Generated/packed images retain native packing behavior.

Selection is owned by each popup, not serialized or stored in preferences. Saving
resolves image session IDs against the current Main, saves only selected eligible
images through the native image-saving implementation, then continues the original
project-save callback. Cancel/Esc frees popup data without saving. Existing shared
structure layouts and DNA are unchanged. Image > Save All Modified and the separate
close-file prompt retain their all-images semantics.

Release INSTALL and isolated OpenGL UI/file checks passed on both versions, including
scrolling, retained selections, single-entry UDIM saving, generated packing, Save/Cancel
and unchanged hashes/dirty buffers for unselected external images. See the detailed
validation/build audit in [BUILD_WINDOWS.md](BUILD_WINDOWS.md).
Desktop copies and the Gumroad download have not been replaced for this feature.


**5.3 migration, 2026-11-11:** This branch contains the compiled and locally verified 5.3 source port. Release INSTALL, 66 background checks, OpenGL/Vulkan checks and official 5.3 export reading passed. The preserved 5.2.3 source and build remain separate. See [version separation and current status](blender_5_3_sync.md). Historical validation entries below describe their original 5.2 builds and are not 5.3 validation claims.

## Blender 5.3 version separation (2026-11-11)

Implementation: [`998896d1`](https://github.com/MaxPuliero/Bmax/commit/998896d1d5682a005eef199bc7510dce0304f264), published on `codex/bmax-5.3`. The verified local executable is `D:\blender_build\bmax_5.3\bin\blender.exe`; 5.2.3 remains on `codex/bmax-5.2.3` in its existing source/build directories. Both source branches are published to Bmax only; `main`, Desktop copies and the Gumroad package are unchanged. See the [complete version, validation and executable audit](blender_5_3_sync.md).


> Contributor reference: this inventory includes technical history and superseded records. For current usage, see the [artist guide](manual/README.md).

**November 7 source update:** Repeat Last Stroke, Blend Symmetry, Multires Color Filter and the Multires color-picker correction are included in source commit [631dd2d0](https://github.com/MaxPuliero/Bmax/commit/631dd2d0bc6f08fe52de072cce3c5bf462ab8aa4). Both local runtimes are installed and verified. Desktop copies and the Gumroad download package have not been replaced. Earlier build records retain their historical metadata and publication status.

**November 4 source update:** Quick Favorites management, Save as Official, workspace viewport continuity and removal of the Alt active-only exception are included in source commit [e2e19fc44af6](https://github.com/MaxPuliero/Bmax/commit/e2e19fc44af680341e6008954ea096dd863b9680) on `main`. Both local runtimes are rebuilt; Desktop copies and the Gumroad binary package were not replaced. Build records below retain their build-time metadata.

This is the current implemented feature list for `main`, checked against the Bmax commits and source code on **2026-10-08**, including the complete history on `main`, the changed source files relative to the imported snapshot, and the per-feature implementation notes. Dates below are the dates the changes were committed to the published Bmax source, in Japan time. They are not separate binary release dates.

For demonstrations and usage details, see the [main README](../../README.md). For compilation, see [Building Bmax on Windows](BUILD_WINDOWS.md). Contributor and AI-agent rules are in [AGENTS.md](../../AGENTS.md).

## Multires Color Filter (2026-11-07)

The subsequent color-picker correction reads current Multires grid colors for non-merged
sampling (Shift+X). Grid sample indices are no longer used to index base-mesh colors;
ordinary mesh sampling also validates its vertex index. Sample Merged and the generic
screen eyedropper retain display-color sampling, including shading.

Implemented in source commit `631dd2d0`. Sculpt Color Filter now handles
Multires grids for Fill, Hue, Saturation, Value, Brightness, Contrast, Red, Green, Blue and
Smooth. Mesh and grid backends share pointwise filter math; Smooth reads grid neighbors
across boundaries from a stable snapshot, including the negative/unsharp path.

- Uses the visible Sculpt level, masks, hidden samples and native automasking. Fully locked
  samples remain unchanged; the shared Hue path also retains zero-factor mesh vertices.
- Undo captures affected nodes plus seam neighbors, including runtime colors and persistent
  maximum-resolution arrays. The grid-neighbor helper also works without a brush stroke cache.
  Redo recreates missing color storage for the first color operation after a memfile snapshot.
  Initial filter undo also retains exact coarse Float/Byte values and removes newly created
  empty grid storage when restoring an unpainted mesh. The extra coarse backup is restricted
  to global filters; localized brush strokes retain their sparse capture path.
- Per-operator buffers are reused during the gesture; only Smooth snapshots reached grids.
  Persistent grids are stored once at gesture completion, propagating lower-level deltas to
  existing higher detail with the native painting path. Only changed grids/nodes are updated.
- Float/Byte Point/Corner attributes are supported. Colors are float RGBA in Multires;
  alpha follows the corresponding native filter. Geometry and other color attributes remain
  unchanged. No shared C++ structure layout, DNA or file-format changes were introduced.
- Mask by Color remains mesh-only, and Dyntopo color painting remains unsupported.

OpenGL/Vulkan checks each passed 110 cases covering all filter modes and all four storage/
domain combinations, masks, zero/negative Strength, comparison to the applied-mesh backend
and Undo/Redo. Real painted detail survived a lower-level filter, switching levels, native
color brush regression checks, native file serialization/read and applying Multires. Smooth
and negative Smooth changed nonuniform painted grids without non-finite colors. Full masks
and hidden surfaces were no-ops. Maximum checked lower-level delta error was below 1e-7.

Native mouse-event simulation verified modal dragging, Esc cancellation, commit and Undo/Redo.
First-use checks also covered automatic attribute creation, a preceding Sculpt mask undo step,
nonuniform Byte attributes and zero-strength filters, with exact coarse-color restoration.
An isolated 24,576-quad HUE comparison, one warm-up and three measurements per backend,
measured median synchronous operator times of 2.70 ms for Multires and 0.38 ms for the same
applied mesh. It does not measure viewport frame rate or establish production performance.

## Symmetrize Blend (2026-11-07)

Implemented in source commit `631dd2d0`. The standard runtime
`D:\blender_build\octahedral_radius\bin\blender.exe` and the separate runtime
`D:\blender_build\symmetrize_blend\bin\blender.exe` include ordinary mesh and color support.
OpenGL/Vulkan validation passed.

- **Sculpt > Symmetrize Blend** / F3, with object-space X/Y/Z, Strength and Match Tolerance.
- **N > Tool > Blend Symmetry** is a dedicated Sculpt panel with Axis, Strength, Match
  Tolerance, Vertex Paint and a direct execution button. It reuses the native operator's
  last properties, without new saved scene settings or a second parameter store.
- **Vertex Paint**, enabled by default, blends the active color attribute in scene-linear RGBA
  with the geometry's mask weighting, hidden-point protection and Strength. Disable it to
  retain colors. No attribute is created when none is active; other color attributes remain
  unchanged. Float/Byte and Point/Face Corner storage are retained. On ordinary meshes, native
  position and color undo are grouped into one user-visible Undo step, including color-only
  changes on already symmetric geometry. Independent Face Corner colors remain independent.
- Ordinary mesh geometry works without a Multires modifier, with Multires disabled, or with
  Sculpt Base Mesh enabled. Point-domain masks and hidden vertices are respected. Native
  Sculpt position deformation/undo supports editable shape keys and deforming modifiers.
  Disabled Multires displacement arrays and level settings are retained. Dyntopo is an
  informational no-op. Multiple Sculpt Layers still require the active Multires path.
- Unmasked pairs average their object-space positions after reflection. Fully masked points
  stay fixed and anchor the opposite side; two locked points do not move. Soft masks use
  mobility `1 - mask`, both for the target's weighting and for the final movement amount.
  Center-plane samples follow the same rule, with no forced snapping of locked points.
- Uses the maximum Multires level for geometry and bilinear sampling of the **active Sculpt
  level's mask**, so finer masks retained in storage do not override the mask currently shown.
  Masks are preserved; hidden highest-level samples are also treated as locked. Color symmetry
  samples and commits the maximum-level persistent color grids, then synchronizes the active
  coarse attribute. Only changed grids are stored; unmatched grids and coarse colors are retained.
  The high-resolution samples remain float RGBA even for a Byte base attribute. Color symmetry
  is stored independently of geometry Sculpt Layers, following the existing Multires paint path.
- Base vertices are paired spatially with the matching tolerance. Coincident candidates are
  distinguished by connectivity and mapped neighbors, including Suzanne's eyelid/head contacts.
  Native Topology Mirror fills unresolved pairs when possible; unique reversed faces anchored
  by known mirrored edges propagate matches through sculpted geometry, including regular
  meshes whose vertices cannot be distinguished by topology hashing alone. Each accepted face has
  a unique reversed counterpart and reciprocal corner mapping.
- Matching is **partial**: missing or ambiguous faces are skipped, and the rest are processed.
  If nothing matches, the command finishes unchanged with an informational message. There is
  no global correspondence error, nearest-surface projection, welding or topology repair.
  Shared border samples adjacent to skipped grids, or mesh vertices shared with skipped faces,
  are held fixed to preserve the unmatched region.
- Reflection pairs base corner grids and swaps grid x/y coordinates. The complete calculation
  and native reshape happen on temporary geometry; only validated displacement arrays are
  committed. Untouched/unmatched displacement arrays are not swapped or rewritten. Base vertices,
  connectivity and Multires level settings do not change.
- Native geometry Undo/Redo captures the complete operation, including persistent Multires
  displacement. Multiple Sculpt Layers record the correction in the current editable layer;
  other layers are retained. Zero-influence active layers retain native editing restrictions.
- The high-resolution Multires path requires a single-user, editable, packed mesh without
  shape keys or other enabled viewport modifiers. These cases report an
  error instead of silently changing shared data, external displacement or the evaluation order.
- Multires uses a whole-surface operation at the highest level with global geometry undo; memory and
  processing scale with that surface and any authoring buffers. It is not a per-brush-step path.
  No DNA or file-format changes were introduced. Repeat Last Stroke is invalidated on commit.

Validation used a three-level cube (386 evaluated vertices), a UV sphere with triangular
caps (2,818 evaluated vertices), and a cylinder with n-gon caps (770 evaluated vertices).
Checks cover X/Y/Z averages, current-level masks, one masked side, both masked sides,
soft masks, Strength, lower display levels, Undo/Redo, base RGBA preservation, and retaining
other Sculpt Layers by switching off the active correction layer. Regression checks also cover
Suzanne, a connected mesh with a missing counterpart face, a detached unmatched component
(962 evaluated vertices unchanged exactly), and an entirely unmatched no-op without an error.
Errors were within normal float evaluation noise
(maximum observed about 3.88e-7 Blender units). These are correctness checks, not a benchmark.

The ordinary mesh extension passed OpenGL/Vulkan checks on a deformed cube, Suzanne and
UV sphere: X/Y/Z, full/soft masks, hidden points, Strength, active shape keys, disabled
Multires and native Undo/Redo. Matching pairs agreed with an independent reference exactly
in these fixtures. The matcher can leave a completely deformed regular component unmatched
when it has neither reliable spatial seeds nor distinguishable topology.

Color validation passed on OpenGL/Vulkan for all four Float/Byte and Point/Corner combinations,
full/soft masks, Strength, geometry-plus-color and color-only changes, option off, other
attributes and one-step Undo/Redo. Multires checks cover lower Sculpt levels, retained maximum
detail, full masks, actual Paint Hard strokes and level switching. Unmatched component colors
remained exact; serialized meshes reloaded from a temporary copy retained coarse colors and
applied Multires produced standard Float Corner colors. Float residuals were below
1.2e-7; ordinary Byte results have the expected quantization (below 0.0038 in the checked
scene-linear components). No performance benchmark was run.

See the [Windows build record](BUILD_WINDOWS.md#symmetrize-blend-2026-11-07).

## Repeat Last Stroke (2026-11-07)

In Sculpt Mode, press **1** or choose **Sculpt > Repeat Last Stroke** (also in F3)
to add the last geometry stroke's original displacement again: successive presses
produce **2x, 3x, 4x** the original displacement, rather than doubling exponentially.
The command adds the final deformation; it does not reevaluate the brush, pressure,
spacing, masks, symmetry or brush limits. Rotating the view or changing brushes is allowed.
Each amplification uses its own native Sculpt undo step.

Only changed points from reached undo nodes are retained, with no full-surface snapshot.
Mesh and Multires geometry are supported. In Dyntopo, repetition keeps the current
vertices/faces unchanged; vertices created during the source stroke use their birth
positions as their displacement reference. Dyntopo Undo clears the cached displacement
because topology restoration can replace vertex identities.

The data is runtime-only, per Sculpt session. Leaving Sculpt Mode clears it. Changes
to topology or Multires level invalidate it; draw a new stroke to recapture.
PBVH rebuilds remap the sparse point selection when point identity is preserved.
Same-count in-place connectivity edits require a new stroke to recapture the reference.
Color Paint/Blur/Smear, mask and other attribute-only strokes are not amplified and clear
the previous geometry displacement. Smooth/Flatten/Cloth amplify their resulting
vertex offsets rather than solving the brush again. No `.blend` format changes are needed.
The standard local runtime at `D:\blender_build\octahedral_radius\bin\blender.exe` is
rebuilt and installed. Source changes are local and not yet committed/published.
Draw-brush geometry, linear amplification and Undo/Redo passed on mesh, Multires and
Dyntopo with actual OpenGL/Vulkan backends. Native mouse input and the **1** shortcut
also passed with Undo/Redo on OpenGL. Desktop copies and the public package are unchanged.
See the [build record](BUILD_WINDOWS.md#repeat-last-stroke-2026-11-07).

## Persistent-base brush limits (2026-11-05)

Implementation: [`a70d32267f1b`](https://github.com/MaxPuliero/Bmax/commit/a70d32267f1b433062447253efae9dd05171d605) on `main`. Source publication does not update binary packages.

### Retain the base between Sculpt sessions and Flush Persistent (2026-11-05)

Leaving Sculpt now parks the native Multires reference on the object's runtime and restores
it on reentry. Buffer ownership is moved, without copying all points or retaining a second
base. The collision BVH is released with the session and rebuilt lazily. Ordinary-mesh bases
continue using native mesh attributes. Multires retention is memory-only, not file persistence.
One captured grid level is retained: another level suspends it, and returning restores it;
Update replaces the reference. Mesh identity/count changes invalidate parked Multires data.
Same-count connectivity changes still require manual recapture. Object copies do not alias
the runtime reference; deleting an object releases its parked buffers.

**Flush Persistent** appears below Set/Update and is enabled while reference/cache data exists,
including an incompatible subdivision reference. It frees active/parked buffers, the collision
cache, native base attributes and owned count metadata, and disables Persistent on the active
brush. Geometry, limit switches and numerical distances are preserved. It can also run from
F3 in Object Mode. Capture, Flush and limit toggles remain working settings without Undo steps.

The standard runtime is now rebuilt/installed with this follow-up and the earlier Undo fix.
The separate persistent_undo_fix runtime remains the prior correction. Desktop/public copies
and the user's open Desktop process are unchanged; the implementation is committed on `main`.
181 targeted assertions passed: 119 OpenGL data/operator checks, 7 native UI checks, 52 on
actual Vulkan, and 3 Manifold Boolean/Sculpt Trim smoke checks. Coverage includes repeated
mode round trips with Draw/Layer/Cloth, original-base caps, Flush in both modes, recapture,
level restoration, data replacement/topology invalidation, independent copies, deletion and
stroke Undo/Redo after mode changes. Panel states and the recapture prompt were inspected.
No new stroke-performance benchmark was run; the collision solver is unchanged.

### Retain the base across brush Undo (2026-11-05)

Set/Update Persistent Base and limit toggles no longer push generic memfile Undo entries.
The snapshot boundary previously caused undoing the following Multires stroke to reconstruct
Sculpt-session runtime and discard its persistent base. Reference capture and brush switches
are now working settings, consistent with ordinary Sculpt brush property edits. Capturing
still marks the project modified and brush changes retain their normal unsaved-asset tag.

No extra base copies per stroke, native Undo rewrite or DNA/runtime layout changes were added.
Undo/Redo continues to restore brush geometry while leaving a compatible base, Persistent and
limit selection active. Incompatible topology or Sculpt-session destruction retains the
existing invalidation rules; this does not serialize Multires persistent data.

The complete corrected runtime is `D:\blender_build\persistent_undo_fix\bin\blender.exe`.
At this earlier stage the standard runtime was left untouched while open. The mode-retention
follow-up above has since updated the standard installation; this separate runtime is retained.
Desktop/public packages were not replaced.

105 targeted assertions passed: 89 across ten OpenGL scenarios and 16 across two Vulkan
Multires scenarios (actual Vulkan backend confirmed). Tests use Set -> stroke -> Undo/Redo
without inserting a synthetic Undo checkpoint between capture and stroke. Coverage includes
mesh, Layer, Cloth, Multires Draw/Layer/Cloth, creation from the missing-base toggle, toggling
a limit after Set, and Update between two strokes. A separate undo-only Multires case checks
that the evaluated surface returns to zero after leaving Sculpt; redo cases check the 0.02
result, and Update undo retains the earlier sculpt result. Earlier checkpoint-based tests
did not exercise the failing memfile boundary; these regressions reproduce it directly.


### Persistent controls refinement (2026-11-05)

All brushes now use the native Layer/Cloth separator before one shared Persistent checkbox
and the Set/Update button. Capturing or updating a base enables the active brush's native
BRUSH_PERSISTENT flag; enabling a limit also enables that flag. Persistent is the master
switch for the limits, and still controls native Layer/Cloth persistent behavior. Switching
it off retains the stored reference and disables distance editing.

Limit Up/Down default to 0.02 Blender distance units (2 cm at standard scene unit scale).
Stock/older assets missing these fields receive both defaults through DNA-presence versioning;
already saved fields, including explicit zero/custom values, are preserved. No DNA size,
member offset or shared runtime layout changed in this refinement.

The updated local runtime passed 27 data/brush checks and 9 native-popup/UI checks on OpenGL.
Draw, Inflate Cloth and Layer all auto-enable Persistent on Set/Update and respect the 0.02
default cap. New brushes, RNA defaults, stock asset migration, saved zero/custom values,
master-off behavior and retained base were checked. Draw/Cloth panel captures show a single
checkbox and consistent spacing. A separate 2 -> 1 -> 2 Multires probe confirms that the
stored base becomes inactive at level 1 and valid again upon returning to captured level 2,
while the same Sculpt session/reference survives. Updating at another level replaces it.

The following 87-check record and performance figures describe the initial implementation.
The refinement was not separately benchmarked; native Cloth/Layer Persistent is now enabled
automatically. Standard runtime updated, Desktop/public
packages unchanged.


Per-brush Limit Up / Limit Down use nonnegative scene-distance sliders. A shared native
Set Persistent Base captures the current surface and becomes Update Persistent Base
while valid. Missing-base toggles invoke confirmation; cancellation leaves the brush
unchanged. Ctrl swaps enable flags and distances without rewriting saved brush settings.

The common geometric brush path applies limits to changed points in affected PBVH nodes,
including post-brush smoothing and gravity. Cloth also constrains active simulated points
between length-constraint iterations and after integration. Mask/color-only strokes do
not acquire geometric deformation from this feature. Native axis locks and mirror clips
remain higher-priority constraints.

Nearest sampled tangent planes approximate the frozen surface, with at most one million
samples in the acceleration structure. The full native persistent base remains unchanged
by this sampling. Distances are evaluated in world space, including unapplied object scale.
Pre-existing violations are not snapped into the band; motion cannot worsen the violation
relative to the same local reference plane.

Dyntopo is unsupported. Topology-count and Multires grid-layout mismatches suspend the
limits until the reference is captured again. A topology edit that preserves all counts
is not detected by this lightweight check. Ordinary mesh references are native attributes
and saved with the mesh; Multires references survive mode changes in object runtime but
must be recaptured after the file is reopened. Linked mesh
data shares its reference, as with native Persistent Base. Self-collision and continuous
collision detection are not provided.

The initial local runtime was rebuilt and installed. Initial validation passed 34 checks on
OpenGL and the same 34 on actual Vulkan, plus 10 mask/reference/shape-key/Manifold checks,
5 undo/redo/free-sliding checks and 4 native popup checks (87 total). Panel and confirmation
captures were visually inspected. Cloth reached +0.03 / -0.025 scene units at the respective
limits; free tangential drag stayed above a zero-depth base. Multires reached the 0.02 limit.
Topology-preserving edits with changed connectivity, general modifier stacks, sharp/nearby
surfaces and multi-layer Sculpt stacks were not exhaustively verified.

Matched OpenGL synthetic-stroke medians (10 samples, two additional warm-up strokes after
a separately timed cold stroke, seven measured strokes) were Draw 4.58 ms off / 6.92 ms on
on 263,169 vertices, and Cloth 39.69 ms off / 72.87 ms on on 66,049 vertices. Disabled results
were comparable to the prior runtime (4.67 / 39.87 ms). These are operator times, not
interactive FPS or universal slowdowns. See [benchmark details](sculpt_thick.md).

The source implementation is committed on `main`. Only the standard local runtime was
updated; Desktop copies, official_save_preview and public packages were preserved. See the
[build record](BUILD_WINDOWS.md#persistent-base-brush-limits-2026-11-05).

## Selected-item editing without the Alt exception (2026-11-04 local follow-up)

Alt no longer restricts compatible UI property edits or multi-edit command
invocations to the active item. Numeric fields, toggles, color-popups, modifier
commands, material/slot commands, Geometry Data and material selectors use the
same selection behavior with or without Alt. The material selector's independent
Alt guard was removed as well as the shared UI/operator guards.

Explicit use_selected_objects arguments and direct Python execution retain their
existing semantics; this removes a UI modifier-key exception rather than changing
operator APIs. Shared-data rules, eligibility checks, cancellation and the separate
whole-array clipboard paste path remain. Other Blender Alt shortcuts are unchanged.
The helper tooltip now reads Affect selected editable objects, with updated
translations verified in all nine installed Bmax catalogs. The October 28 test
record below describes the original active-only exception before this follow-up.

The implementation is included in the November 4 source update and rebuilt. Six focused OpenGL UI/data
cases cover numeric stepping, a modifier toggle, material unlinking, modifier Add,
Geometry Data Add, explicit active-only arguments and direct Python defaults, with
an unselected object retained as a control. Native simulated events use separate
hover/activation steps; early fixture attempts did not enter numeric text editing
reliably. Full typed-entry/color-popup and Vulkan regressions were not repeated;
the shared selection guards were removed without changing GPU code or value math.
See the [build record](BUILD_WINDOWS.md#remove-the-alt-active-only-exception-2026-11-04).

## Continuous workspace viewport (2026-11-04 local implementation)

Native workspace switching transfers navigation and visibility from the source
screen's last focused 3D window region to the equivalent last-used viewport in
the destination screen. Without recorded focus, the largest active 3D area is the
fallback. Moving the pointer to the workspace tabs or another editor does not
replace the remembered viewport. Focus records use screen session IDs, validate
area/region membership before use and prune stale screens; nothing is added to
DNA or saved preference data.

Position, quaternion, distance, projection, lens, near/far clipping, camera,
camera-frame pan/zoom, orbit-center references and return-from-camera navigation
are transferred explicitly. Drawing resources and timers are never shallow-copied.
Pending smooth views are completed without moving or keying a locked camera.
Shading (including X-Ray/material lighting), overlays and viewport layout remain
independent. Secondary viewport navigation is retained and transform-locked Quad
View regions are respected.

Local View uses independent native bit slots and owned navigation backups in
each destination; leaving isolation restores the carried pre-isolation view.
Local Collections use their own slots and synchronize visibility, while object-type
visibility/selectability filters follow the source. Hide remains view-layer state;
collection exclusions and scene organization are not rewritten. Native limits of
16 isolation slots remain, with a warning when a transfer cannot allocate a slot.
The change is restricted to a shared scene; scene pinning to another scene and
layouts without 3D viewports retain their existing behavior.

Validation: 115 checks on each actual OpenGL/Vulkan backend cover two-way
workspace navigation, pre-isolation restore, Hide, local collection/type filters,
independent shading/overlays, local camera view/offset/zoom, different pinned
scenes and the last smaller viewport in a split layout. Thirteen further checks
per backend verify locked Quad View axes and Local View entry/exit. Ten checks
after file reload confirm saved isolation membership and independence: exiting
one viewport does not clear the other. Captures were visually inspected. Camera
expectations were sampled after Blender's normal redraw update, and fixture
operators use their native object namespace.

The standard runtime and the separate official_save_preview runtime are updated.
Source is included in the November 4 source update on main. See the [build record](BUILD_WINDOWS.md#continuous-workspace-viewport-2026-11-04)
for runtime identity and validation limits.

## Save as Official (2026-11-04 local implementation)

File > Save as Official writes a separate compatible project through an isolated
background Bmax process. Its options convert Bmax base-mesh normal weighting into
standard custom normals, flatten the visible Sculpt Layers into native Multires
displacement without applying subdivision levels, and save evaluated Multires
color meshes in a separate folder. Existing custom normals are retained. Shared
meshes remain shared in the main copy. Linked data is localized on the disposable
copy; the source libraries are not modified.

The optional color file opens with its own active scene and contains static
meshes evaluated at the current frame, with Highest/Render/Viewport Multires level,
ordinary color attributes and materials. Hidden objects and objects present only
in instanced collections are included. It is a geometry/color preservation copy,
not an editable replacement for Bmax Multires color grids or sculpt layers.
Existing color backups are never overwritten; names receive numeric suffixes.

Instances Random in shader nodes or viewport shading produces a conspicuous
warning because official Blender uses different random values. No automatic
material conversion is attempted. Turning off conversions or color preservation
shows relevant warnings. Pack External Resources uses native supported resource
packing, not a guarantee of portability for external simulation caches or add-ons.

The live project is snapshotted through a hidden copy-only native save option:
no normal save callbacks, modified-image autosave, history changes or source
resource packing. Dirty single-file/generated image pixels travel separately and
are packed in the worker. Modified tiled, animated or multiview images are refused
with an explanatory message. The open filename, dirty state and editing mode are
preserved. Cancellation and failed staging leave existing destinations intact;
a successful main copy is committed only after conversion and optional color-file
creation. Overwriting the current source path is refused.

Validation in official Blender 5.2.3 confirmed exact evaluated sculpt coordinates,
retained Multires levels, both painted Float/Corner and Byte/Point attributes
materialized as Float/Corner with exact RGBA, materials and shared mesh identity.
Baked custom normals differed by at most 0.000053 from their source vectors due
to native normal encoding. Dirty PNG and float RGBA EXR pixels survived exactly.
Source file hashes, images, source packing state, unsaved state and save callbacks
were checked. Edge cases cover hidden/collection-instanced objects, render level,
existing custom normals, Unicode/relative folders, packing, existing output on
IO failure, cancellation, and invalid sculpt topology rejection. A linked collection
localized without unwanted object links, while normal Save As kept its handlers.
File-browser saves passed on OpenGL and Vulkan and returned to the intact source
in Sculpt Mode; the warning panel was visually inspected.

Implementation is included in the November 4 source update on main. No DNA layout changes were needed.
The initial runtime was installed side by side because the standard executable
was open. Both `D:\blender_build\octahedral_radius\bin\blender.exe` and
`D:\blender_build\official_save_preview\bin\blender.exe` now include this feature;
see the newer workspace-continuity build record. Desktop and public packages are unchanged. See the
[build record](BUILD_WINDOWS.md#save-as-official-2026-11-04).

## Native Quick Favorites manager (2026-11-04 local implementation)

Preferences > Interface > Quick Favorites provides editor/context selectors, native
source lists, Up/Down and Remove controls. Q > Manage Quick Favorites opens that
panel with the originating editor and native context selected, including node tree
contexts. Viewport favorites inherited from Top Bar and Properties are separate
source groups; moves are confined to one native list. Node editors select the
shared favorites' mode independently of their tree type. Only existing saved
contexts and the selected/default context are offered; viewing an empty context
creates no preference list. Additions still use native right-click Add to Quick
Favorites.

Management never executes a favorite and does not depend on its operator poll.
Unavailable operator/menu entries can be reordered or removed. Operators, menus,
properties, custom labels and separators retain native storage. Moving preserves
operator IDProperties, invocation context, enum property and property path/index;
removing uses Blender's existing ownership/free functions. Updates mark preferences
dirty and notify windows. Editor/context and list selections are transient
WindowManager state, not a second favorites store. Native CTX_data_mode_string keys
(such as objectmode, mesh_edit and armature_edit) are retained rather than replaced
with Python's differently named modes. No DNA fields, layouts, or preference-file
format changes were introduced.

Validation: 77 native/background assertions cover all four item types, valid and
invalid moves/removals, foreign-list protection, empty lists, multiple editors,
shared groups, missing entries, dirty state and save/reload. A semantic comparison
of serialized lists confirms exactly the expected edits and preserves all command
settings. Official Blender 5.2.3 read and re-saved the isolated edited preferences
with identical native list data, including order and entry metadata. This validates
that version, not arbitrary preference migrations; unavailable Bmax/add-on commands
still cannot execute in official Blender.

Five GUI checks on each actual OpenGL/Vulkan backend verified Q-to-preferences
routing, selected mode, source groups and panel rendering. Seven additional OpenGL
checks cover actual Shader/Geometry Q routing and Japanese/Italian panel displays.
Captures were visually inspected. Eleven control/tooltip messages have installed
translations across the nine Bmax locales (99 lookups). The first removal harness
incorrectly read a separate, already-deleted RNA wrapper; the corrected harness
follows Blender's native collection-removal lifetime rules. Add-ons were cleared
only in the temporary fixture to isolate validation from user extensions.

Release INSTALL completed and the runtime is updated. Source is included in the November 4 source update,
based on ceae7c71f6c4. Original preferences retained their prior modification time;
the existing Desktop session and public binary package were preserved. All test
scripts, fixtures, logs, captures and incidental source-reader bytecode were
external or removed afterward. Build caches and runtime dependencies remain.
See the [build record](BUILD_WINDOWS.md#quick-favorites-manager-2026-11-04).

## Bone axes follow name visibility by mode (2026-11-04)

Selected bone axes are now hidden in Object Mode, matching bone names. Switching
back to Edit or Pose Mode restores their display according to the unchanged Axes
setting. The selected-bones filter, independent Names setting, axis dimensions and
always-in-front pass in Edit/Pose are preserved. The associated pose-armature path
in Weight Paint remains unchanged.

Release INSTALL completed. Thirteen viewport states per backend on OpenGL and
Vulkan verified enabled/disabled Axes, selected/unselected bones, unchanged settings
on mode switches and exact return-state image equality. The previous executable
showed 160 changed Object Mode pixels when toggling Axes; the corrected runtime
shows zero. Selected Edit/Pose labels/axes add 158 pixels on each backend, while
unselected bones show no difference. Names remained disabled throughout the axes
fixture. Pose and Object screenshots were visually inspected. No occluder-specific
or full rig regression was repeated for this mode-only draw condition.

Implementation: [`304254a5c167`](https://github.com/MaxPuliero/Bmax/commit/304254a5c167240276db466546cf39f3bf072273) on `main`. The user accepted the update and requested
source publication. The installed runtime is updated; Desktop copies and the public download were not replaced.
Temporary verification files were external and removed. See the [build record](BUILD_WINDOWS.md#hide-bone-axes-in-object-mode-2026-11-04).

## Portable taskbar icon and bone names by mode (2026-11-04)

Implementation: [`c6b2d4b917ab`](https://github.com/MaxPuliero/Bmax/commit/c6b2d4b917ab8884ba72c332a55ee28755bfc474) on `main`. Built and installed at `D:\blender_build\octahedral_radius\bin\blender.exe`:

- Windows portable copies use a stable per-executable-path taskbar identity, shared by process, windows and recent-document entries, and explicitly provide `AppUserModel.RelaunchIconResource` as the numeric embedded Bmax icon resource. File association remains a separate explicit action; startup writes no association or shortcut registrations. The initial shared-identity attempt was reported insufficient by the user. Executable/launcher paths use Unicode, and a missing launcher falls back to the executable. Temporary property variants are released and the icon property is cleared when the window closes.
- Selected bone names are hidden in Object Mode. The saved armature Names flag and bone selection remain unchanged; Edit/Pose Mode continue to honor Names and the existing selected-bones filter. A subsequent follow-up also hides axes in Object Mode while preserving Axes; see the follow-up below. Weight Paint's associated pose-armature display is preserved.

The preceding portable reproduced 2,246 changed viewport pixels when toggling Names in Object Mode. The corrected runtime has zero changed pixels there on both OpenGL and Vulkan; Names still adds 2,247 label pixels in each of Edit and Pose Mode. Nine states per backend verify enabled/disabled settings, selected bones and Object/Edit/Pose return transitions with identical viewport images. Mode switches preserve the Names preference. The live native window property was checked for both the installed path and a temporary portable alias containing Japanese characters and a space. These checks do not cover every armature configuration or pinned-shortcut cache state.

Follow-up after the user's failed visual check: Release INSTALL now contains per-path identities and the documented negative icon resource ID. Two independent GUI processes (installed path and Japanese/space-containing portable alias) verified distinct, unregistered identities consistent between process and window, valid 32/16-pixel Shell icon extraction by resource ID, and unchanged file-association registry snapshots. No Register action was used. The user accepted the follow-up and requested source publication on November 4. No direct taskbar screenshot was captured by the automated checks; the first metadata-only attempt was insufficient. See the [follow-up build record](BUILD_WINDOWS.md#portable-taskbar-identity-independent-of-registration-2026-11-04-follow-up).

The implementation is in source commit [`c6b2d4b917ab`](https://github.com/MaxPuliero/Bmax/commit/c6b2d4b917ab8884ba72c332a55ee28755bfc474). The installed runtime is updated; the existing Desktop portable and public download are separate and were not replaced. All verification artifacts are external and removed after checking.

## Multires sculpt layers with static Layer 1 (2026-11-01)

Implementation: [`af594efca925`](https://github.com/MaxPuliero/Bmax/commit/af594efca9257511279692edd73f24b2f9084832), included in `main`; developed on `codex/sculpt-layers-prototype` from `15f7bbc89857`. The user confirmed the feature. This revision supersedes the earlier reversible Layer 1. Mesh Data Properties has a Sculpt Layers panel below Shape Keys for Multires objects. Layer 1 is fixed at full intensity, has no slider and cannot be removed. Its Influence RNA property is read-only. Layer 2 and subsequent rows have individual 0–1 sliders. The active row receives strokes; no reorder control or collection move API is exposed.

Adding a supported Multires modifier creates Layer 1 as metadata only. With this single layer, stroke start/end bypass full topology checks, base snapshots, layer delta capture, extra Multires flush/composition and layer-specific undo storage. Strokes use the native position undo path. The native Mesh/MDisps remain authoritative. There is a small constant metadata/branch cost; no second copy of the sculpt surface is stored for Layer 1.

Adding Layer 2 captures the current geometry as a static base and starts independent authoring. Zeroing additional layers restores the latest static base, including later strokes made on Layer 1. Editing Layer 1 with other layers present updates the base rather than a weighted first-layer delta; the other layer contributions remain independent. Removing the final additional layer evaluates the remaining base, releases its authoring snapshot and resumes the native single-layer path.

Bake All Layers keeps the currently visible weighted geometry as static Layer 1, removes all additional layers and releases the authoring snapshot. It also resumes the native path. There is no longer a global Layer 1 slider restoring the original unsculpted mesh. Bake remains undoable; Undo restores additional layers and their weights. Add after Bake starts at Layer 2. Prior prototype files fold the old first layer at its saved influence into the static base, preserving visible geometry; singleton files release redundant authoring buffers.

Recording supports every Multires Sculpt level, including cage level 0. Multiple-layer strokes use native reshape/detail propagation and retain exact changed grid/cage data for authoring undo. Layer 1 base edits and secondary layer edits both support Undo/Redo, independent of the currently displayed level. Catmull-Clark, Simple and Linear subdivision transform populated authoring fields when multiple layers exist; the singleton runs native subdivision once. Delete Higher downsamples authoring fields only when needed. Names, active selection, additional-layer weights and payloads persist through save/reload and mesh copying.

Ordinary mesh sculpting, Remesh and Dyntopo record no layers. Applying/removing Multires discards authoring data. Additional-layer recording still requires fixed base topology, single-user editable data, no shape keys, packed displacement, Sculpt Base Mesh disabled and no other enabled modifiers. Geometry layers and Multires color remain separate. Arbitrary geometry tools/modifier configurations are outside validated authoring scope.

Validation and the measured synchronous-brush comparison are in the [build guide](BUILD_WINDOWS.md#static-layer-1-and-native-single-layer-path-2026-11-01). In a 98,304-quad fixture, measured medians were 0.630 ms for the internal native reference and 0.634 ms for Layer 1 alone, with genuine deformation checked for every sample. The reference is the native path in this Bmax executable, not a separate official Blender binary. These small timings are not an FPS measurement or a universal equality guarantee. Multiple-layer authoring retains full-surface base/reshape costs.

See [technical storage and migration notes](sculpt_layers_design.md). The local runtime is rebuilt and installed, with 137 OpenGL and 84 Vulkan checks passed. It was compiled before the implementation commit; its metadata identifies the base revision and modified feature branch. Publishing these source commits does not update Desktop packages or the public Windows download.

## Interactive Scale zero clamp (2026-10-30)

Implementation: [`1dcd95fe7eb0`](https://github.com/MaxPuliero/Bmax/commit/1dcd95fe7eb06988cb127f1de2d49f198f5c9fcb), included in `main`; developed on `codex/clamp-viewport-scaling` from `c3815376a5cf`. The user confirmed the feature. Interactive standard Scale in the 3D Viewport clamps its scale factors to zero before applying constraints and proportional falloff. Press N to toggle Allow Negative Scaling for the current operation; the header displays the shortcut and On/Off state. The option defaults off and does not carry into new operations. Explicit numeric input, Python execution, redo values and Mirror retain signed values. An object that already has a negative scale retains that sign when multiplied by a positive factor; this feature prevents accidental interactive inversion rather than rewriting existing transforms. Other editors and specialized radius/shrink/fatten operations retain their existing behavior.

The shared path covers Object Mode and supported geometry Edit Modes: mesh, legacy Curve/Surface, Hair Curves, lattice, armature, metaball, point cloud and Grease Pencil. Font, empty, camera, light and speaker objects are also covered in Object Mode; text editing itself has no geometry Scale operation. Both Default and Industry Compatible modal keymaps bind N. No DNA or shared C++ structure layout changed. The label, tooltip and formatted header are translated in the nine existing Bmax locales.

On the installed runtime, native simulated events passed 195 OpenGL assertions across 14 object types and nine geometry Edit Modes: crossing zero, toggling N both ways, recovering positive factors, cancelling, typed negative values, fresh-operation defaults, X constraints, confirmation, undo/redo, pre-existing negative scales, Python and Mirror. Another 21 OpenGL assertions covered local X, XY planes, the directional ratio input used by gizmos, incremental snapping, proportional falloff and multi-object mesh editing, including repeated baseline checks. This exercises the native modal operator; direct mouse dragging of the gizmo widget and production scenes were not separately checked. Early harness runs were corrected for an incomplete installation and Point Cloud fixture API usage; those failed attempts are not counted as successful checks. The final installed runtime also passed all 195 baseline assertions on Vulkan, for 411 successful interactive assertions overall. The N shortcut and Off state were visually inspected in the real viewport. All 27 added translations passed installed-MO and placeholder checks; the installed executable is byte-identical to its Release build output. Factory-startup background smoke checks passed.

Release INSTALL succeeded using parallelism 2 and CL_MPCount=2. The installed executable is `D:\blender_build\octahedral_radius\bin\blender.exe`, timestamp 2026-10-30 15:32:28 JST, reporting base hash `c3815376a5cf` and modified branch `codex/clamp-viewport-scaling`. Compilation preceded implementation commit [`1dcd95fe7eb0`](https://github.com/MaxPuliero/Bmax/commit/1dcd95fe7eb06988cb127f1de2d49f198f5c9fcb); the executable metadata identifies its base revision and build-time branch. Desktop copies and public downloads are unchanged. Temporary scripts, results, logs, cache and recovery files were external and removed after verification; build caches and runtime dependencies were retained.

## Default multi-selection property editing (2026-10-28)

Compatible UI fields edit selected items by default; Alt no longer restricts these edits to the active item (local follow-up, November 4). Typed numbers assign the entered value; numeric dragging retains Blender's existing per-item delta algorithm. Matching and editability checks remain the existing Copy to Selected rules, including modifier names/types and compatible property paths. Numeric clipboard paste assigns the same value, while Ctrl+Alt+V retains its separate whole-array handling. Whole float color/vector buttons now propagate all components, with per-target originals captured before opening a color popup so Esc restores distinct target colors.

Modifier Add (including Geometry Nodes assets), Remove, Apply, Duplicate and supported stack movement invocations use the selection by default, including when Alt is held. Existing explicit `use_selected_objects` arguments are respected; direct Python execution retains the previous active-only default. Operators without that existing option are not globally changed.

Material New creates/copies one material and assigns that same ID to the corresponding source slot on selected editable local objects. Choosing an existing material or unlinking through an ID selector also propagates. Assignment creates missing slots as required and activates the destination slot; unlinking skips absent slots. Other slots remain. Slot Add/Remove process shared object data once. Material property fields resolve to the active material of each selected object, with unique editable material IDs, covering direct and nested Viewport Display, Line Art and Settings properties. A pinned unrelated material is not propagated. Shared mesh/material IDs remain shared. Linked/non-editable or incompatible data is skipped. Node-tree editing, slot face assignment and arbitrary ID selectors are outside this extension.

Geometry Data has Add/Clear pairs for Sculpt Mask (`.sculpt_mask`, zero initialized), Sculpt Face Sets (`.sculpt_face_set`, initialized to 1), Skin Data and Custom Normals. Existing values are preserved on Add; missing layers are skipped on Clear. Selected local editable meshes are deduplicated by data ID. Object and mesh Edit Mode are supported. Sculpt Mask retains its existing Sculpt Mode restriction; the pre-existing Sculpt Mode availability of Face Sets, Skin and Custom Normals is preserved. Mask clearing retains the existing grid-mask removal. There is no Multires color storage, brush, geometry evaluation or shared DNA layout change.

Implementation: [`d46c5d5ecdbe`](https://github.com/MaxPuliero/Bmax/commit/d46c5d5ecdbeb3984b5f811c486c3318c8ea100e), included in `main`; developed on `codex/default-multi-object-edit` from `b0f127ecee25`. The user confirmed the feature. Native checks passed 81 operator/data/mode assertions (selected versus active-only, unselected controls, mixed presence, shared meshes, BMesh mask/face-set/skin, preserved values, save/reload and the preserved Sculpt Mode availability/restrictions), 25 distinct UI checks (numeric entry, Alt, modifier Add/Remove and toggles, material roughness/settings/Line Art, shared New, New from empty slots, choosing/unlinking existing IDs, and material undo/redo), six color/slot follow-up checks (whole-color propagation, cancellation restoring distinct targets, commit/undo/redo and different initial active slots), and four material-protection/clipboard checks (unlinking absent destination slots, linked mesh data skipped, numeric paste assigning the same value and Alt active-only). A final shared-material-selector smoke check passed on the installed runtime. Early UI-harness attempts needed explicit modifier-key events and keyboard search selection; these were corrected. UI checks used factory-default OpenGL. Live numeric dragging and Vulkan were not validated; the numeric delta algorithm and GPU code are unchanged. Background verification printed a small BMesh memory-pool shutdown report after Edit Mode inspection; no leak-free claim is made.

Release INSTALL completed with parallelism 2 and CL_MPCount=2. The installed executable is `D:\blender_build\octahedral_radius\bin\blender.exe`, timestamp 2026-10-28 12:06:15 JST, reporting base hash `b0f127ecee25`. Compilation preceded the implementation commit, so executable metadata identifies the base revision. Desktop copies and public downloads are unchanged. Temporary scripts, fixtures, captures, preferences/recovery and logs were external to the repository and removed after final verification; build caches and runtime dependencies are retained.

## Align Master (2026-10-26)

Native `armature.align_master` is available in Edit Mode under Armature > Transform and F3 search. It uses the active bone as the master and copies independently chosen X/Y/Z Euler components in armature space to selected editable bones of the active armature. Each invocation immediately applies all three axes and finishes normally to register Blender's standard bottom-left Adjust Last Operation panel, identifying the master and coordinate convention. The panel remains usable through viewport navigation, and F9 reopens the controls. Invocation resets all axes to enabled regardless of previous choices. Redo edits recalculate from the original undo state; disabling all axes is a successful no-op that restores the original bones and keeps the controls usable. Unchecked components retain the target's initial XYZ decomposition; the master is decomposed to the equivalent Euler solution nearest that target. Enabling all axes copies the master orientation directly. At Euler singularities, components follow Blender's XYZ decomposition convention rather than defining independent geometric bone-axis constraints.

Bone lengths are preserved. Connected chains are repaired after rotations, including chains rooted at an unconnected child, independently of creation order. Descendants translate without inheriting an extra rotation. A master connected below a changed target can translate to remain connected; its orientation is frozen before alignment. Only explicit selected editable targets in the active armature are rotated; hidden, locked, unselectable and zero-length targets are skipped. Other armatures and unselected mirrored counterparts are not automatically aligned. Missing/hidden/zero-length masters and no eligible targets cancel; empty axis choices make no changes. No Pose Mode, animation, DNA or shared structure layout changes are involved. Align Bones and its shortcut remain unchanged.

Release INSTALL completed. The installed `D:\blender_build\octahedral_radius\bin\blender.exe` is timestamped 2026-10-26 12:19:13 JST and reports base hash `30cb581ed3ac`. Implementation: [`1a7224cacda9`](https://github.com/MaxPuliero/Bmax/commit/1a7224cacda95638640cd83d729ae69d84420a63), included in `main`. Compilation preceded this source commit, so the executable metadata identifies its base revision. The user confirmed the final behavior. Desktop copies and public downloads are unchanged.

The initial implementation passed 626 guarded-memory background assertions: all seven nonempty axis masks across 14 orientation pairs, including wraparound and exact/near Euler singularities; unchanged master/unselected bones; target heads and lengths; connected chains in both creation orders; invalid inputs; RNA defaults; object rotation/nonuniform scale; active-armature scope in multi-object Edit Mode; rest conversion and save/reload. Three GUI assertions per backend passed on OpenGL and Vulkan (Undo, Redo, dialog invoke). The final X/Y/Z dialog was captured and visually inspected. Automatic mirror propagation, Pose Mode and production rigs were not tested or added. Verification scripts, images, scenes, recovery files and logs were external and removed afterward; build caches and runtime dependencies were retained.

The immediate-execution follow-up was checked with real OpenGL popup clicks and matrix sampling: full alignment at invocation even when invoked with an explicit empty mask, partial updates, all axes off restoring the initial matrix, re-enabling an axis, closing the popup, Undo/Redo and normal exit. Five distinct states passed in the final run. An earlier scripted cleanup tried Undo while the live redo popup was still open and crashed on exit; the final test closed that popup first and exited normally. The new live interaction was not repeated on Vulkan; the initial orientation and dialog tests above cover both backends. Follow-up scripts, sampled matrices, logs, recovery and crash files were temporary and removed after checking.

The persistent-panel follow-up replaces the transient popup invoke with a normal finished operator. Real OpenGL F3 invocation verified immediate XYZ alignment, the collapsed and expanded bottom-left panel, persistence after wheel zoom and numpad viewport orbit, F9 reopening, synchronized axis buttons in F9 and the bottom-left panel, original-matrix restoration with all axes disabled, and re-enabling X from the persistent panel. Five additional background assertions passed for the empty-mask no-op, full orientation and preserved length. The final interaction was not repeated on Vulkan. Test-harness attempts to change HUD visibility outside an area context and to sample edit-bone data after leaving Edit Mode were corrected or excluded; they did not require production-source changes. Verification artifacts were external and removed.

## Connected Octahedral joints and extrusion sizes (2026-10-26)

Implementation: [`f90af1103223`](https://github.com/MaxPuliero/Bmax/commit/f90af110322384598de0ff545780af5be75ac4d6), included in `main`. Connected joints use the parent's tip-sphere radius and evaluated pose basis when trimming an Octahedral child's root. The child retains its own body width and tail radius, while the shared sphere keeps the parent's size and picking. Unconnected roots use their own sphere. Bendy segment trimming uses the same endpoint spaces, and singular sphere transforms omit the body safely. Bone evaluation and endpoint geometry are unchanged.

Standard extrusion (including root extrusion, mirrored and forked creation) and click-extrude copy Octahedral Radius and Axis Size from the source bone. Click-extrude also retains the source display type, matching standard extrusion. B-Bone width inheritance and gesture-defined length retain their existing behavior. No DNA or shared C++ layout changes are involved.

Release INSTALL succeeded. The installed runtime is `D:\blender_build\octahedral_radius\bin\blender.exe`, timestamp 2026-10-26 11:06:58 JST, reporting base hash `b98cf52093d0`. The installed runtime includes this correction; its metadata predates the implementation commit. Desktop packages and public downloads are unchanged.

Validation passed 85 guarded-memory background assertions covering tip/root, mirrored and forked extrusion, source-specific dimensions, mode conversion, and save/reload. Both OpenGL and Vulkan passed eight click-extrude assertions and ten offscreen viewport cases: smaller/larger/equal parent radius, disconnected roots, segmented/curved Bendy Bones, angled joints, Pose Mode, nonuniform scale and shear. The reproduced 24-pixel centerline gap became zero on both backends. Equal-radius and disconnected Edit Mode captures are byte-identical to the previous runtime. Nine fixtures match exactly between backends; the curved Bendy fixture has 48 differing pixels in a small overlapping-facet region. Representative corrected captures were visually inspected. GPU picking, interactive undo/redo and production rigs were not revalidated in this focused check. All verification files and the temporary comparison executable were removed afterward; build caches and runtime dependencies were retained.

## Blender 5.2.3 LTS synchronization (2026-10-23)

Implementation: [`776763085e8a`](https://github.com/MaxPuliero/Bmax/commit/776763085e8a3cdc2b17eae2680d6f22841847ac), included in `main`. The upstream base is now `v5.2.3` at `e13b728c6880d3084d9d57c30031ed5df8b39dee`. The release-to-release delta covers 124 upstream commits; 155 production-source/script files were imported. All 143 uncustomized imported files match the official tag, and the exact Bmax added/removed lines are preserved in all 12 shared files. New upstream test fixtures were not imported into this repository, following its test-file policy.

The update imports native fixes for Multires masks after Object Mode subdivision, bone picking, UV ring selection, texture painting/image lifetime, Cycles, and invalid-file validation. Bmax remesh, Fix Poles, By Loose Parts, Decimate caching, Face Set cuts/Split, Multires color, custom theme/UI and branding remain present. No manual Bmax source adaptation was needed; the obsolete installed `_animsys_refactor.py` module was removed after verifying it matched the official old copy.

A forced complete Release rebuild with project references followed by INSTALL succeeded because `SpaceType`, global state and Cycles session layouts changed. The installed `D:\blender_build\octahedral_radius\bin\blender.exe` is the 2026-10-23 17:46:30 JST build, reporting Bmax 5.2.3 LTS and base hash `08c66f5c43a6` (built before the implementation commit).

Validation passed 65 guarded-memory background assertions and 41 GUI assertions on each active backend, OpenGL and Vulkan. Compared remesh outputs, all six Split modes, all three Decimate modes and Manifold Boolean match the 5.2.2 references. Legacy remesh/cache/camera flags survive reading and new save/reload; genuinely painted Multires grids retain exact evaluated RGBA samples and modifier-application output. Object Mode Multires subdivision retains a full sculpt mask. GUI tests cover remesh with cleanup on/off, Face Set cutting, native Manifold Trim, bone picking, redraw and exact single-step Undo/Redo in Sculpt Mode. Fresh Multires Paint strokes on both backends produce exactly the reference evaluated colors, and a Cycles CPU color-attribute render passes. No new timing benchmark was run, and no additional speedup is claimed.

See [the integration audit and coverage limits](blender_5_2_3_sync.md). Official corrupt-file LFS fixtures required authentication and were not downloaded; local checks do not claim that coverage. The user's Desktop instance and distributed packages are unchanged. All follow-up verification files were external and removed after checking; build caches and runtime dependencies were retained.

## Voxel Remesh performance and optional Fix Poles (2026-10-23)

Implementation commit: [`83c95f81fd69`](https://github.com/MaxPuliero/Bmax/commit/83c95f81fd6990e1aebd003e7db2347742b91252), included in `main`; developed on `codex/voxel-remesh-performance` from `23181336769d`. Release INSTALL and validation are complete; Desktop packages and the public Windows download are unchanged.

The operator uses a native boundary-edge check before hole filling. Closed meshes skip the full BMesh hole search and source-copy preparation; open meshes keep the existing automatic fill and patch Face Sets. OpenVDB reads triangle topology through an adapter with the same float index-space rounding as the previous wrapper, and transfers extracted polygon pools directly into the final arrays while preserving vertex/face order and winding. Intermediate input/output buffers are reduced. Fix Poles is again editable in the Sculpt Remesh popover and Mesh Data panel, enabled by default and saved per mesh. A negative flag in a previously cleared bit keeps existing files enabled without changing DNA layouts; explicit disabling survives remesh and save/reload. When enabled, its complete topology cleanup, four smoothing sweeps and normals work remain unchanged apart from opt-in stage timers. Adaptivity does not disable the control. Voxel Size, Adaptivity, Preserve Volume/Attributes, Fair Position and per-part processing retain their settings and successful output behavior.

A pre-existing By Loose Parts crash was reproduced when Fix Poles removed the last faces of a tiny component and corner-attribute projection ran before the empty-result check. That check now runs immediately after Fix Poles: the operation cancels with the existing error message and leaves source geometry intact.

With profiling disabled, one warm-up and five fresh-input Sculpt runs on the same i7-14700KF/64 GiB setup measured 967.91 → 216.82 ms on a 1,310,720-triangle closed input (about 4.46×), and 697.60 → 557.82 ms on a 327,680-triangle closed input with preserved attributes (about 1.25×). A 256,649-face output stayed effectively unchanged at 996.35 → 992.42 ms because Fix Poles dominated. These synchronous timings include the operator's geometry Undo and spatial organization but exclude setup, interactive evaluation/redraw and later strokes. The first dense fixture's process peak working set was approximately 1,661 → 1,224 MiB, including setup, Undo and allocator retention. No universal speedup or viewport FPS improvement is claimed. See [full measurements, stage boundaries and limits](voxel_remesh_performance.md#verified-local-optimization-after-authorization-2026-10-23).

Validation passed 512 guarded-allocation comparison assertions across 22 operator cases, 70 additional assertions covering four Remesh modifier cases and source-preserving failed-part cancellation, and byte-for-byte comparisons on all six measured large fixtures. Both OpenGL and Vulkan passed 222 GUI assertions each for coarse remeshing, hole fill/fairing and loose parts, redraw, exact one-step Undo/Redo, staying in Sculpt Mode, and exact geometry/attribute save/reload. Six viewport captures were visually inspected. C++ formatting, source diff and default-quiet diagnostic checks passed. Optional `BMAX_REMESH_PROFILE=1` at process startup prints CPU stage timings; parent and child records overlap and must not be summed together.

The restored toggle additionally passed 48 guarded-memory background checks: editable/default-true RNA, enabled behavior in pre-control files, exact enabled-output comparison with the prior build on four closed/open/adaptive/per-part fixtures, bypass equivalence to raw voxel output, saved choices, and both panel draw paths. Each active GPU backend (OpenGL and Vulkan) passed 52 additional Sculpt checks for both states, adaptive/separate parts, redraw and exact single-step Undo/Redo. The script explicitly pushes before/after states to model interactive undo; an initial missing after-state push was a harness correction, with no product Undo code change.

The installed executable is `D:\blender_build\octahedral_radius\bin\blender.exe`, timestamp 2026-10-23 15:16:18 JST, reporting base hash `23181336769d`. No DNA or existing shared C++ structure layout changed. The user's Desktop session was preserved. Temporary verification scripts, fixtures, golden arrays, logs, captures, preferences, recovery files, crash diagnostics and comparison binary were external and removed; compilation caches and installed runtime dependencies were retained.

## Local View lighting and camera references (2026-10-23)

Implementation commit: [`cdbaf6fefc0c`](https://github.com/MaxPuliero/Bmax/commit/cdbaf6fefc0c749cc268662e3d9d5ebbb36b3d95), included in `main`. Release INSTALL and runtime validation are complete, and the user confirmed that the lighting and camera-reference behavior works. Publishing the source does not update the separately distributed binary.

Lights outside Local View remain available to Material Preview/Rendered shading, respecting Scene Lights and the existing hidden/type/collection filters. Their overlays, origins, names, light gizmos and picking shapes are excluded. Lights included in the isolation keep their ordinary widgets and selection behavior. Solid/Wireframe isolation retains the existing filtering.

**Camera Data Properties > Background Images > Keep in Local View** is saved per camera and defaults off, including older files. It retains only the active viewport camera, including reference images, while Local View is active. The exception is evaluated dynamically so toggling the setting or changing the viewport camera takes effect without re-entering isolation. Standard visibility restrictions still apply. Entering isolation with Frame Selected enabled preserves an already active camera view when the option is on. Local-view membership bits are unchanged, so retained objects do not affect the framing bounds or keep an otherwise empty isolation alive.

Validation passed 33 background assertions with guarded allocation, covering defaults, dynamic enable/disable and camera switching, hidden/type restrictions, membership, default framing, Edit Mode, explicitly isolated lights, exit and save/reload. Nine OpenGL and eleven Vulkan viewport captures confirmed actual scene-light contribution in Material Preview and EEVEE Rendered, retained references, hidden light widgets and normal explicit-light display. Vulkan additionally checked Cycles Rendered with CPU rendering. Image comparisons found the same light/reference/widget pixel counts across backends for the shared fixtures. Turning Extras off changed only the selected cube's 14 origin pixels in the excluded-light scene; explicitly including the light added 738 widget pixels. This does not claim coverage of every light/engine combination, GPU picking, camera stereo or linked-library cases. Source formatting and Python UI syntax checks also passed. The installed executable is `D:\blender_build\octahedral_radius\bin\blender.exe`, timestamp 2026-10-23 11:14:24 JST, reporting base hash `d3352ca742f4`. The user's running Desktop session was preserved. All verification files were external and removed afterward. The requested camera-panel screenshot is retained as a documentation asset and shown in the README.

The option uses an unused camera flag bit; saved structure sizes and shared C++ layouts are unchanged. The drawing change is confined to overlays for excluded lights; the remesh implementation is untouched. See the [Voxel Remesh performance investigation](voxel_remesh_performance.md) for current pipeline costs, candidates and limits. Desktop packages and the public download have not been updated.

## Decimate result cache (2026-10-22)

Implementation commit: [`bb4bbad2a787`](https://github.com/MaxPuliero/Bmax/commit/bb4bbad2a787c5b424c461bc6d45c6540827b89c), included in `main`. The local Release INSTALL is verified; Desktop packages and the public Windows download remain separate.

**Cache Result** is enabled by default in the Decimate panel for all three modes. Disabling it releases existing snapshots on the next evaluation and bypasses cache comparison/storage. The choice is saved per modifier using a previously unused negative flag bit, so existing files also default to enabled without a migration. Decimate keeps one input/result pair per evaluated modifier and reuses the result when both its settings and incoming mesh match exactly. Later modifier changes no longer require rerunning decimation for an identical input; changes to upstream geometry, attributes, UVs, colors, weights, or Decimate settings are detected automatically. The Apply operator benefits when it supplies the same input. Saved structure sizes and shared C++ layouts are unchanged. Unsupported legacy custom-data layers conservatively bypass caching. The new build passed 69 background comparison/lifecycle cases with guarded memory allocation, including exact coordinate/normal comparison, upstream edits, all Decimate modes, undo/redo, and save/reload. On 327,680 input triangles, median downstream parameter updates took 0.252 ms versus 1,294.420 ms before; one Apply operation took 2.818 ms versus 1,328.242 ms. These synchronous background timings exclude interactive undo and drawing. The Cache Result checkbox follow-up is installed and passed 34 additional guarded-allocation checks, including old-file defaults, on/off cycles in all modes, geometry/normal equality, persistence, duplication, and undo/redo. See [technical notes and validation](decimate_cache.md). Desktop packages and the public download have not been updated.

## Hair Curves guide theme (2026-10-08)

- **Hair Curves guide theme:** dedicated Width/Selected/Unselected controls under Preferences > Themes > 3D Viewport > Hair Curves. Editable guides use four physical pixels by default, with yellow selected and dark yellow unselected colors in Edit/Sculpt Mode. Sculpt Cage Opacity remains effective; soft selection blends the colors. Geometry Nodes generated strands and physical hair radii retain their existing behavior. Previous preferences acquire these defaults without resetting other theme settings. The local runtime is updated and verified on OpenGL/Vulkan. Source commit: `0fedd7e24fb9`. The Desktop packages and public binary download have not been updated.

## Added to the published source on 2026-10-01

Commit: `a0f495c4`.

| Feature | Implemented behavior |
| --- | --- |
| Absolute Octahedral Radius | Per-bone radius controls the octahedral body's half-width and endpoint spheres independently of rest-bone length. Default: `0.02` Blender units. Available in Edit and Pose Mode under N sidebar > Item. |
| Pose scale and shear display | Octahedral bones retain evaluated pose scaling and shear, including nonuniform scaling. The change affects viewport display, not bone evaluation or constraints. |
| Independent Axis Size | Per-bone display-axis length independent of radius and bone length. Default: `0.03` Blender units, available in Edit and Pose Mode under N sidebar > Item. Object scale still applies. |
| Names and axes for selected bones | The armature Names and Axes toggles draw these overlays only for selected bones. Names and axes are hidden in Object Mode without changing their saved settings; Edit/Pose restore the chosen display. Selecting a head or tail in Edit Mode also qualifies the bone. |
| Pose/Edit hide synchronization | Per-bone hidden state transfers between Pose and Edit Mode. Hidden bones are deselected; Bone Collection visibility remains a separate filter. |
| Bmax branding | Custom splash logo and Windows icons, Bmax window titles and command-line version output, and a separate Bmax Windows application identity. The executable remains `blender.exe` and uses Blender 5.2 preferences and startup configuration. |

## Added to the published source on 2026-10-02

Commit: `ac5982c9`.

| Feature | Implemented behavior |
| --- | --- |
| Origin axes during transforms | Affect Only > Origins axes start at `0.2` Blender units. Uniform scaling is visible during the gesture and removed from the display on confirmation. Per-axis scaling remains visible. Cancellation, Undo/Redo, and save/reload preserve the intended state; object geometry keeps its world-space position. |
| Weighted Normal defaults | New modifiers use Face Area & Angle with Keep Sharp enabled. |
| Triangulate defaults | New modifiers have Keep Normals enabled. |
| Displace default | New modifiers use Strength `0.1`. Existing saved modifier settings are preserved. |
| UV Shell Outline | White outline drawn two physical pixels inward along UV shell boundaries, including holes. Width stays constant when zooming; internal UV edges are excluded. |
| UV Overlap | Red highlighting of the intersecting area, including partial overlap and overlap between objects. Opacity controls the fill from `0` (transparent) to `1` (opaque); the display updates as UV shells move. |
| Flipped UVs | Magenta highlighting of faces with reversed UV orientation. Red takes priority where overlap and flipped-face diagnostics coincide. |
| Shared UV controls in Object and Edit Mode | The same Geometry panel, diagnostic settings, fill opacities, and face visibility controls work in both modes. Object Mode inspects selected mesh objects. Shell Outline, Overlap, and Flipped use evaluated modifier UVs with Modified Edges enabled, and original UVs with it disabled. Only one surface is counted per object. |
| Independent UV background opacity | UV Editor > Overlays > Image > Opacity changes the image independently of UV geometry. Zero is transparent, one is fully visible; the setting also takes effect when the main Overlays toggle is off. |
| Stable UV framing when changing images | Adding, removing, or switching images preserves the UVs' size and position on screen, including resolution/aspect changes and automatic image changes from the active material. Pan and zoom remain usable. |

## Added to the published source on 2026-10-05

Source commits: Mesh Holes `a5cd97e8`; 20 cm bone defaults and armature selection ordering `cebe29eb`; Object Mode wire selection for empty, curve, lattice, and loose mesh geometry `9e6f22f9`.

| Feature | Implemented behavior |
| --- | --- |
| Mesh Holes | 3D Viewport > Overlays > Objects > Mesh Holes highlights open boundary edges of selected meshes in Object Mode. Enabled by default, including older saved viewports. Uses the selection color and half the selection-outline width, with a minimum of two physical pixels. Supports evaluated and subdivision meshes, X-Ray, In Front, clipping, and scene occlusion. Closed geometry, internal shared edges, loose edges, and edges incident to more than two faces receive no extra boundary lines. |
| Default new bone length | New armatures and Add Bone in Edit Mode default to 20 cm, adjusted for scene unit scale (`0.2` Blender units at standard metric scale). Explicit sizes are respected; existing bones, duplicates, and extrusions are unchanged. Armature object scale still applies. |
| Coincident selection outlines | Armature display submits unselected elements first, selected elements next, and selected active elements last. Selection outlines no longer depend on bone creation order at equal depth; existing depth tests and picking are retained. Object Mode also orders empty shapes/image frames, legacy curve wires, lattice cages, and loose mesh edges/points across their overlay passes. Coincident selected mesh-object outlines were also verified. |

See [Mesh Holes implementation and validation notes](mesh_holes.md).

## Multires Sculpt color painting added on 2026-10-05

Implementation commit: `92db31e2b2c8`.

Bmax implements Sculpt Mode color painting with Multires: Paint, Blur, Smear, per-attribute RGBA grid storage, seam stitching, level changes, undo/redo, save/reload, and transfer to a regular evaluated color attribute when applying the modifier. Float/Byte and Point/Corner attributes are supported. Sculpt masks block painting. Color Filter and Mask by Color report that Multires is unsupported. Classic Vertex Paint mode is unchanged. Color brush processing, GPU updates, and undo are localized to affected grids and their neighbors; persistent colors are committed once per stroke, and color-only strokes avoid geometry rebuilds between strokes.

The local benchmark measured median stroke times of 3.55 ms on 98,304 evaluated quads and 5.39 ms on 393,216 quads, versus 85.62 ms and 236.18 ms before optimization. These synchronous operator measurements exclude interactive GPU redraw and are specific to the documented test setup. See [Multires color implementation and validation](multires_color.md) for usage, persistence, compatibility, performance, and current limits.

This feature is part of the source on `main`; source publication does not update a separately copied Desktop build or publish a new Windows download.

## Bone display and UV overlay updates added on 2026-10-06

Implementation commit: `ee9bcdf37b32`. Source publication does not update the separately copied Desktop package or the public Windows download.

| Feature | Implemented behavior |
| --- | --- |
| Independent UV fill opacities | Overlap, Flipped UVs, and Faces have separate opacity sliders in the shared Geometry panel, defaulting to 0.5 (50%) for new settings. Faces opacity is independent of UV lines and paint-mode face opacity. Saved values, including zero, are retained; missing properties migrate to the new defaults. |
| Object Mode UV line priority | UV wire lines are submitted after Faces and Flipped/Overlap diagnostic fills, keeping the lines visible above their colors at the chosen UV line opacity, without automatic quarter-strength fading. In Edit Mode, shell outlines are below editable edges, vertices and pin markers; in Object Mode, white shell outlines remain on top. |
| Wire endpoint radius | Head and Tail spheres in Wire Edit Mode use the per-bone Octahedral Radius independently of rest-bone length. Selection and endpoint picking use the same sphere geometry. |
| Default bone rotation mode | Newly created pose channels and the Rotation Mode property default use XYZ Euler. Existing channels and copied bone rotation modes are preserved. |

## Bmax bug reporting

Implementation commit: `2334bd5436b8`.

**Help > Report a Bmax Bug**, the standalone system-information launcher, and Windows debug helpers direct Bmax reports to [GitHub Bmax issues](https://github.com/MaxPuliero/Bmax/issues). Runtime and standalone forms pre-fill version and system information and ask for an official Blender comparison. This routes custom-build reports through Bmax rather than Blender's upstream tracker.

## Object mesh tools added to the source on 2026-10-07

Implementation commit: `47896472`. The updated local Windows runtime is installed in `D:\blender_build\octahedral_radius\bin`; the Desktop package and public download remain separate.

| Feature | Implemented behavior |
| --- | --- |
| Object Mode Separate menus | Object > Separate and the Object context menu offer By Loose Parts and By Material, calling the existing C++ Separate operator. |
| Fast Fill Holes in Object and Edit Mode | Object > Clean Up and the Object context menu fill boundary loops of selected editable meshes without switching modes. Edit Mode retains selected-edge control. Simple cycles use direct C++ cap creation; other selected edge networks retain the general path. Default Sides is 0, with no hole size limit. Original non-manifold geometry is not repaired. |
| Face Sets for new hole patches | Optional New Face Sets in F9 assigns a different Sculpt Face Set to each connected new patch. Existing IDs are retained. With no pre-existing layer, original faces receive ID 1. The option defaults off and creates no layer on a no-op. |

The supplied 624,503-face scan measured 0.392 s for Loose Parts, 1.203 s for Material, 0.308 s for Object Fill Holes, 0.337 s with New Face Sets, and 0.203 s for the Edit Mode fill operator. All 28 boundary loops were closed and original positions stayed exact. These are background medians, one warm-up plus three runs, without interactive undo or redraw. Functional checks cover attributes, keys, shared data, selections, save/reload, Undo/Redo, and a successful Voxel Remesh of the filled scan. See [object mesh tools notes](object_mesh_tools.md).

## Windows icon update added to the source on 2026-10-07

Implementation commit: `5c0d7e11`. Both application and blend-file ICO resources use antialiased 32-bit bitmap entries through 96 pixels with matching transparency masks, and PNG entries from 128 to 256 pixels. Sixteen native sizes include intermediate DPI dimensions. The 1024-pixel Bmax logo artwork is unchanged.

All 16 frames passed round-trip pixel checks, all bitmap masks matched fully transparent pixels, and Windows native extraction/drawing of the compiled executable matched expected alpha composition on dark and light backgrounds within one channel level. See [Windows icon notes](windows_icons.md). The installed local runtime is updated; source publication does not update an existing Desktop copy or public download.

## Mesh Data normal weighting added to the source on 2026-10-07

Object Data Properties > Normals exposes Unweighted, Face Area, Corner Angle, and Face Area & Angle. Unweighted preserves the existing automatic normal calculation. Weight and Threshold affect the three weighted modes. Sharp edges/flat faces remain effective; explicit custom normals and the normal modifier take precedence over the data setting. Settings are saved per mesh, without generating a persistent custom-normal attribute. Official Blender ignores the extra fields and uses standard automatic normals in their absence. See [implementation and validation](mesh_normal_weighting.md). The local runtime has been fully rebuilt and verified: 80 background checks, OpenGL/Vulkan Undo and shading checks, Manifold Boolean/Sculpt Trim, and an official Blender file round trip passed. Cold normal calculation on the supplied scan measured 3.73 ms Unweighted and 5.72-6.37 ms weighted at Weight 50; weighted Edit geometry evaluation adds about 23-25 ms over Unweighted, excluding drawing. Source commit: `6f8c2738`. The separately copied Desktop packages and public Windows download have not been updated.

## Instance source random colors added to the source on 2026-10-07

Implementation commit: `f68b422571e9`, integrated into `main`. The local Windows runtime is installed; separately copied Desktop packages and the public download have not been updated.

Viewport Shading > Color exposes **Instances** for Random object/wireframe colors with one shared setting per viewport. Object Info nodes expose an independent checkbox affecting only Random, with EEVEE and Cycles SVM/OSL support. Both settings default off. Alt+D shared data, object/collection instances, Geometry Nodes references, generated prototypes, and nested instances group by geometry source. Realize Instances produces ordinary geometry. Generated prototype colors can change when prototype ordering changes.

170 background assertions, OpenGL/Vulkan viewport grouping and visible UI checks, actual Manifold Sculpt Trim, Manifold Boolean, and opening/rendering in official Blender passed. With Instances disabled, legacy OpenGL Solid/Wireframe captures were pixel-identical and Cycles values matched the previous build. See [technical notes and performance results](instance_random.md).

## Outliner range activation added to the source on 2026-10-07

Implementation commit: `87036d985cd3`, integrated into `main`. Shift-click makes the clicked endpoint active while retaining the range selection. Ctrl+Shift adds the range to the previous selection. Subsequent range selection starts from the new active endpoint. Data activation follows the existing selection-sync setting and mode-lock rules. Source publication and Windows packages remain separate.

The local Release runtime is installed. Nine GUI operator cases passed using simulated cursor positions and invoking the same item-activation operator as mouse selection: plain click, downward/upward Shift ranges, repeated range endpoints, Ctrl selection, and Ctrl+Shift ranges. Checks verified both the actual ViewLayer active object and the complete selected object set. The previous build reproduced the old A-active result for A to Shift+D; the new build retained A-D selection and activated D. Separately copied Desktop packages and the public Windows download have not been updated.

## Compatibility and persistence

The custom bone display properties, origin-axis scale compensation, UV diagnostic settings, background opacity, and UV view aspect are saved in Bmax `.blend` files. Multires Sculpt color uses named per-attribute RGBA grids saved with the base mesh; applying Multires materializes the detail as a regular evaluated color attribute. Old-file migration supplies defaults when the corresponding fields are absent. Explicit zero opacity values survive saving and reopening. Mesh Data weighting is also saved per mesh, defaults to Unweighted for older files, and is not baked into custom normals. Official Blender uses its standard automatic normals when no custom normals or normal modifier is present; re-saving there discards the Bmax weighting settings. Multires paint grids require Bmax; apply Multires in Bmax before transferring finished painted geometry to other builds. Official Blender may discard Bmax-specific properties when re-saving a file.

## Removed items

The bundled Max Puliero Pie Menu List addon was removed on 2026-10-02 (`00fbd0ac`) and is not included in the current feature list.

The removal of development tests and the branch cleanup are maintenance changes, not feature removals. All features listed above remain in `main`.

## Viewport polishing added to the source on 2026-10-08

Implementation commit: `5f6eba240126`.

- Enabled bone axes always draw in front of scene geometry and both armature layers; clipping and object selection keep their existing behavior.
- New armature objects default to Octahedral, In Front and object Wire. New bones default to Octahedral independently of their armature display type. Add Bone enables In Front and Wire on the armature object. Existing per-bone settings and copied/extruded display types are preserved.
- Mesh Holes uses at least two physical pixels, retaining the half-theme-width rule above that minimum. Its label and tooltip have Japanese, Italian, French and Spanish translations.

The local runtime is updated and verified; source publication does not update the separately copied Desktop packages or public Windows download. See the build guide for verification details.

## Bone body shape update added to the source on 2026-10-08

Implementation commit: `2e4febbdb1df`.

Octahedral display uses a flat square base and a tapered body between the real endpoint sphere boundaries. The Head and Tail sphere geometry, centers, radius and selection IDs are unchanged. Curved/rolled Bendy Bone segment bodies join at the actual neighboring segment positions, without intermediate spheres or radius-sized gaps at internal joints. Sphere trimming can cover multiple short segments; a fully covered body is omitted. Pose scale/shear and object scale remain effective, and bone evaluation is unchanged. The B-Bone box display type retains its existing geometry.

The local runtime is updated and verified. Source publication does not update the separately copied Desktop packages or public Windows download. Build and verification details are recorded in the build guide.

## Occluded Selection Outline theme (2026-10-13)

Preferences > Themes > 3D Viewport exposes **Occluded Selection Outline** as one RGBA color in the main category, directly below **Object Selected**. There is no child panel, separate opacity slider or custom-color checkbox. RGB controls the occluded object-outline color; alpha controls opacity (default orange, alpha 89/255, approximately 35%). Visible outlines and X-Ray retain their existing behavior. Bone-body wires, Edit Mode edges, origins and Mesh Holes are separate overlays.

The RNA getter/setter combines the existing three RGB storage bytes with the existing opacity byte, preserving ThemeSpace size and all member offsets. A version-2 initialization sentinel migrates the previous percentage-opacity controls and preserves zero alpha. The old custom-color field is used only to migrate the earlier local preferences; it is not exposed or consulted by rendering. Shared overlay globals retain their layout.

The local Windows Release runtime is rebuilt and installed in `D:\blender_build\octahedral_radius\bin`. The implementation is included in source commit `ad308b73519a` on `main`. Desktop packages and the public download have not been updated.

Six viewport cases and a GPU object pick passed per backend (OpenGL and Vulkan). The generated main-category panel was checked to contain exactly one RGBA entry, with the exact label and no previous child panel or separate controls. Green/blue RGB and alpha 0/0.5/1 changed only the occluded outline; the visible portion was unchanged. X-Ray ignored both RGB and alpha. Each nonzero-alpha comparison affected the same 1,124 occluded pixels.

Legacy local custom RGB plus 37% opacity migrated to RGBA, and legacy zero opacity remained zero. RGBA 0/0.5/1 alpha saved and reloaded correctly; zero also survived restart. Editing the new color left the neighboring theme title color intact. Verification scripts, preferences, captures and recovery files were external and removed afterward.

## Outline occlusion depth comparison: local update (2026-10-20)

The outline prepasses no longer shift clip-space Z toward the viewer by `1e-3`. Resolve compares unbiased camera-space distances using a relative tolerance of `1e-6` and a minimum margin corresponding to two representable scene-depth steps, whichever is larger. This replaces the old fixed projected-depth epsilon. Background depth is excluded and X-Ray bypasses the new comparison. Pixels without an outline are discarded before depth reads and reconstruction. No textures, geometry passes, draw calls, saved fields or selection shaders were added.

Release INSTALL completed in the existing local build directory. The implementation is included in source commit `1f04cb0020e9` on `main`; the installed runtime includes it. Compilation preceded the source commit, so the executable metadata does not identify this implementation commit. Desktop copies and the public Windows download are unchanged.

Ten Solid-mode offscreen viewport cases passed on each of OpenGL and Vulkan: perspective/orthographic projection, near clips 0.001/0.01/0.1/1 with far clip 1000, plus near 0.01/far 100000. A cube partially covered by a plane 0.02 units in front retained exactly 620 occluded pixels in perspective and 1,236 in orthographic across these clip settings. Before the change, the perspective case only detected occlusion at near clip 1, and none of the orthographic cases detected it. Alpha zero hid those portions; alpha one displayed them in the configured green. The two backends produced matching case counts, and the perspective captures were visually inspected.

Coincident, intersecting and X-Ray fixture images were byte-identical to the previous runtime on each backend. Outline width 4 also classified the covered section correctly. A coincident selected mesh retained its color whether created before or after its unselected twin. GPU picking and non-mesh prepass visual coverage were not revalidated in this focused check.

A pre-existing In Front limitation was also observed: Workbench writes zero scene depth at In Front pixels (`workbench_overlay_depth_frag.glsl`), while the common outline resolve compares against that scene depth. Such outlines can therefore receive the occluded color. Both the original depth predicate and the revised predicate classify that synthetic depth as occluding; this update does not redesign the In Front path.

Performance check: a selected 1,310,720-triangle icosphere, 512 x 512 offscreen Solid viewport, five warm-up draws and 21 timed draws per configuration. Timings include synchronous RGBA8 readback and NumPy conversion, not isolated GPU timestamps or interactive FPS. With outlines enabled, OpenGL medians were 2.033 ms before and 2.014 ms after. Vulkan measured 2.796 ms before, 6.061 ms in the first updated run and 1.63 ms on repetition; outline-disabled timings also varied substantially (2.188 / 5.861 / 1.96 ms). The Vulkan measurements do not isolate a reliable before/after cost. No additional work proportional to polygon count was introduced, but these measurements are not a universal performance guarantee.

Depth reconstruction cannot restore information already lost in the scene buffer. Extremely close surfaces or clipping ratios beyond the tested range may remain ambiguous; transparent occluders continue to follow the viewport's existing depth policy. Verification scripts, captures, scenes, logs and result files were external and removed after inspection; build caches and runtime dependencies were preserved.

### Orthographic signed-depth correction (2026-10-20)

The user-provided body/hood scene exposed a sign error in commit `1f04cb0020e9`: the comparison used `abs(view_z)` as a distance. Blender's orthographic viewport can include geometry on either side of view Z = 0, and absolute values can reverse or collapse depth ordering there. The original synthetic orthographic checks placed geometry entirely on the negative-Z side and missed this case. This is an implementation bug, distinct from finite depth-buffer precision.

The follow-up in source commit `42dbb0dd6bf2` on `main` uses signed depth `-view_z` for both surfaces and the precision-step reconstruction. Absolute values apply only to the magnitude used for relative tolerance. It adds no texture reads, buffers, draw calls or geometry passes. Release INSTALL completed before the source commit; the installed runtime includes the correction, although its executable metadata predates this implementation commit. The separately copied Desktop executables are still the earlier build.

The supplied file was opened read-only in separate factory-startup sessions. Actual viewport matrices were updated for orthographic view distances 0.2, 0.5, 0.8909104466 and 1.5. Alpha-zero/alpha-one image differences detected 2,315 / 910 / 504 / 295 occluded pixels on OpenGL and 2,315 / 910 / 505 / 295 on Vulkan; before the correction the hidden parts retained the visible color. Visual inspection confirmed that the hood outlines behind the forehead and face disappear at alpha zero and use the configured green at alpha one. The perspective control was byte-identical to the previous build for both alpha settings on each backend. GPU picking selected the body and hood correctly on both backends.

A separate synthetic symmetric orthographic projection tested five eye offsets and three clipping extents. At the ordinary tested extent 1000, the same 2,460-pixel hidden section was detected for every eye offset, including positive view Z and crossings of zero. A case exactly on a clip plane and a 0.02-unit gap at extreme extent 100000 remain subject to actual clipping and quantization respectively; this correction does not claim to remove those limits. No new performance benchmark was taken for this arithmetic-only follow-up; the earlier medians above belong to the first update.

All scripts, image arrays, captures, logs, result files, isolated configuration, and session recovery were placed in a dedicated external temporary directory and removed after validation. The original user file and existing Blender sessions were preserved.

## Outliner collection selection highlights (2026-10-13)

View Layer and Scenes displays highlight collections containing selected object rows, including nested ancestor collections. Collapsing a collection retains its derived highlight. Active selected objects propagate the active-row fill and border; other selected objects propagate the normal selected-row fill. The master Scene Collection row is unchanged. Shared collection paths and objects linked into multiple collections are evaluated by collection membership, so every containing branch receives the highlight.

The draw code collects selected object IDs through the complete tree, including closed descendants, and memoizes collection membership results for that draw. It does not modify TSE_SELECTED/TSE_ACTIVE or scene selection state, so collection-selection operators retain their existing behavior. Normal hover, search and drag/drop overlays remain in their existing order. No DNA or shared C++ layout changes are involved.

The local Release runtime is rebuilt and installed in `D:\blender_build\octahedral_radius\bin`. The implementation is included in source commit `d86a7a944cdf` on `main`. The user-provided comparison is included in the README as `doc/bmax/media/outliner_collection_highlight.png`; Desktop packages and the public download have not been updated.


Validation passed eleven View Layer cases on each of OpenGL and Vulkan: expanded three-level nesting; inner, middle and outer collection collapse; deselection while collapsed; selection moving to another collapsed branch; multi-selection and active-object changes; shared subcollections; objects linked to multiple collections; and clearing selection. Pixel measurements confirmed the expected highlighted row counts and unchanged master root. Existing object selection remained intact, and no inherited ancestor highlights appeared in the context as actually selected collections. An additional expanded Scenes case passed on both backends. Custom theme colors distinguished active and selected-row propagation. Scripts, scenes, captures and recovery files were temporary and removed afterward.

The active object remains identifiable after deselection through a brighter name. This text uses an 80% blend from the Outliner Text color toward Text Highlight: the default changes from RGB 195 to RGB 243 (`#F3F3F3`), below pure white. Selected active/other objects keep their existing orange theme colors, and hidden/excluded elements retain the usual fading. Seven cases per backend (OpenGL and Vulkan) verified an ordinary object, active deselected object, active selected object, another selected object, custom theme text/highlight colors, and hidden-object fading. Pixel checks confirmed unchanged unrelated text and selected-object colors; active and selection state remained intact. The local runtime is updated, the implementation is included in source commit `d86a7a944cdf`, and external verification files were removed.

## UV overlay curve crash correction (2026-10-14)

Object Mode UV diagnostics verify the original object's type before reading mesh data. Curves, surfaces, and text may be evaluated as meshes for drawing, but their original data is not a mesh. These objects keep the evaluated UV wire/face display and do not enter the original-mesh diagnostic path. Selected mesh objects retain diagnostics on their original UVs, including with modifiers.

The implementation is included in source commit `bcb82e789062` on `main`. Release INSTALL completed successfully in the existing build directory, and the corrected runtime is installed in D:\blender_build\octahedral_radius\bin. Desktop packages and the public download have not been updated.

The previous Desktop build reproduced the reported Mesh::active_or_default_uv_map_name / MeshUVs::object_sync crash when UV overlays were enabled for selected non-mesh objects, even with individual diagnostic filters off. The corrected build passed OpenGL and Vulkan GUI checks for beveled curves, extruded text, NURBS surfaces, individual and combined diagnostic filters, mixed-object selection, copy/paste into another scene, and deselection/reselection. Original object types were preserved. Object/Edit Mode mesh diagnostic screenshots with an Array modifier were byte-identical to the previous build in OpenGL and matched across backends. Validation used synthetic fixtures; the production .blend was not supplied. The user subsequently confirmed that the installed correction also resolves the reported problem. Verification files were external and removed afterward.

## Sculpt voxel, Face Set cuts, Bevel Mask, and Split (2026-10-21)

The implementation is included in source commit `b98ad0b25666` on `main`, developed from base `6f14da92` on `codex/sculpt-voxel-face-set-mask`. Full Release rebuild and subsequent incremental INSTALLs completed before the source commit; the installed runtime passed the verification below and still reports base hash `6f14da92f1c9`. Desktop packages and the public Windows download have not been updated.

- Saved mesh options **By Loose Parts** and **Fair Position** are exposed in Sculpt Remesh and Mesh Data, both initially disabled. Ctrl+R reads the same options. Components are remeshed and projected separately, then joined without welding.
- Every destructive remesh runs the existing simple native Fill Holes before voxelization and runs optional Fix Poles afterward (default enabled), including with Adaptivity. Optional Fair Position runs last, only on the interiors of the newly filled Face Sets after their reprojection. No pre-remesh tangency/refinement or separate fair-fill command remains. All stages form one operator and one undo step.
- **Sculpt > Fill Holes** exposes simple native filling as a separate Sculpt operation, creating new patch Face Sets by default. **Sculpt > Split** exposes By Face Sets, By Material, Masked, Visible, Faces by Edges, and Faces & Edges by Vertices; every variant keeps one object. The Face Sets menu also has a direct split shortcut. Masks replace Edit Mode selection for edge/vertex variants; empty masks mean the visible surface. Topology undo/redo stays in Sculpt Mode. Multires/Dyntopo are disabled for both operations, and Split is disabled with shape keys.
- Box/Lasso/Polyline/Line Face Set gestures have **Cut Geometry** enabled by default, with an explicit assignment-only option for the former behavior. Cutting inserts edges on base meshes and rejects Multires/Dyntopo; it does not separate objects or delete either side of the surface.
- **Bevel Mask** appears directly below Smooth Mask. Radius measures distance along mesh edges or sculpt-grid connectivity in object space. Profiles reuse Blender's falloff functions. The Custom curve is independent of brush/cavity curves and supports scene copy, save, and reload. The implementation handles mesh, Multires grids, and Dyntopo.

See [technical scope and validation](sculpt_voxel_masks.md). The later Sculpt Fill Holes/Split addition passed 95 GUI assertions per backend (OpenGL and Vulkan), covering all six modes, exact geometry undo/redo, custom data, point-only/non-manifold cases, native Edit Mode equivalence, and split/remesh integration. The corrected hole workflow passed 191 background assertions and 49 GUI assertions per backend (OpenGL and Vulkan), including equivalence to simple manual fill followed by remesh, fixed remeshed rims/existing regions during fairing, adaptive pole cleanup, and exact single-step undo/redo. Earlier checks covered the unchanged Face Set/Bevel Mask tools with 81 background assertions, 54 GUI assertions and 11 Multires/Dyntopo assertions per backend; the old pre-remesh fairing checks are superseded. Multires mask viewport crops exactly matched after undo, redo, and save/reload. Native Manifold Boolean and Sculpt Trim passed after the full DNA rebuild. A missing Multires dirty tag in mask undo/redo was corrected so restored masks are persisted. No performance benchmark is claimed.

## UV diagnostics follow Modified Edges (2026-10-30)

Shell Outline, Overlap and Flipped now follow the UV Editor's Modified Edges switch in Object and Edit Mode. Enabled diagnostics use the evaluated UV map, including Array copies, UV transformations and subdivision; disabled diagnostics use the original mesh/edit UVs. The original cage is not accumulated with the evaluated surface. Edit Mode respects source face visibility/selection when face mapping exists, and propagated face attributes for generated faces. Modifiers disabled in the current mode remain excluded by normal dependency-graph evaluation.

Release INSTALL completed locally. Twenty-eight GUI cases on each active backend, OpenGL and Vulkan, covered Object/Edit Mode, no modifiers, coincident and separated Array UV copies, UV Warp inversion, Subdivision UV smoothing, hidden faces, unselected faces with UV Sync disabled, and the main Overlays toggle. Pixel-count assertions passed and diagnostic counts matched between backends; representative captures were visually inspected. This focused check did not revalidate production modifier stacks, UV picking or undo/redo. C++ formatting and diff whitespace checks passed. Verification files were temporary and removed.

The implementation is included in source commit [`5b1bd4c7a742`](https://github.com/MaxPuliero/Bmax/commit/5b1bd4c7a742151fc546a4dfc0665e5fcac762eb) on `main`. Full evaluated UV precision is retained; no pixel approximation or simplification has been introduced. Dense modifier results require more diagnostic processing, and GPU subdivision may require CPU mesh evaluation. All diagnostics disabled skips this path. No performance benchmark or speedup is claimed. Desktop packages and the public Windows download have not been updated.

## Select Through Vertices and Wireframe Knife defaults (2026-10-30)

`SpaceView3D.use_select_through_vertices` uses a new bit in the existing viewport `flag2` field without changing DNA sizes or offsets. It defaults off and is saved per viewport. In mesh Edit Mode, click vertex picking and the vertex branches of Box/Lasso/Circle bypass depth occlusion while preserving hidden geometry and projection/clipping filters. Edge/face picking branches, paint modes, other object types, the X-Ray display and shading are unchanged. Standard vertex-to-edge/face selection flushing remains active. The header toggle and mesh Select menu share the same property; controls are disabled when vertex selection mode is not enabled.

Knife computes its default on invocation: Cut Through on in Wireframe, front-surface cutting otherwise. Explicit `use_occlude_geometry` arguments take priority. The built-in unmodified K binding and mesh menu no longer force occlusion; Shift+K keeps its explicit selected-only, through-cut configuration. The operator setting is excluded from remembered last properties so a Wireframe invocation does not change the next Solid default. C remains the modal toggle. Release INSTALL completed. Sixty-eight interactive checks passed on each active backend, OpenGL and Vulkan, with matching results. Coverage includes the default-off RNA/startup choice, the actual K/Shift+K keymap, Box/Lasso/Circle on/off/subtraction, unchanged edge/face-mode results, hidden vertices, multiple edited objects, ordinary X-Ray, a small box selecting one occluded vertex, mixed selection modes, click picking of an occluded vertex, real front-only/through Knife cuts, Wireframe-to-Solid reset, explicit overrides, modal C toggling and Knife Undo/Redo. The mesh Select menu and opaque viewport were visually inspected. Three separate background loads verified a file saved by the previous build and current saved off/on values. The synthetic selection/cutting fixtures used orthographic views; perspective/clipping gestures, custom user keymaps and production modifier stacks were not revalidated. The existing projection and hidden-element filters are reused. C++ formatting of changed code, Python syntax and diff whitespace checks passed. Verification scripts, scenes, captures, logs, preferences and recovery files were external and removed.

The implementation is included in source commit [`ec3e80c36fac`](https://github.com/MaxPuliero/Bmax/commit/ec3e80c36fac9033e6dc35851d72adb700b64cd1) on `main`, developed on `codex/select-through-wireframe-knife` from `54bc53feb418`. The user confirmed the feature. The local executable is updated; Desktop copies and public packages have not been updated.

## Bmax interface localization (local change, 2026-10-30)

Japanese, French, Spanish, Simplified Chinese, German, Russian, Portuguese (Portugal/Brazil) and Italian cover the audited Bmax interface additions, including labels, menus, tooltips and operator reports. Nine catalogs received 1,099 missing/fuzzy translations; 159 context/message keys per catalog pass coverage checks. Valid pre-existing translations are preserved. The Geometry Data Add labels use explicit complete-message translation markers, preserving their operations and tooltips.

The installed catalogs passed 1,431 MO lookup checks and 5,724 running-executable translation API checks. A separate OpenGL GUI session switched through all locales and exercised the Select menu and Geometry Data draw function; representative labels and glyphs were visually inspected. See [localization scope, installation and limits](localization.md). The local runtime files are updated; the implementation is included in source commit [`1d0507ec174c`](https://github.com/MaxPuliero/Bmax/commit/1d0507ec174c14d8814a9ad5cde9e7b66aae9a23) on `main`, and Desktop/public packages have not been updated. Verification files were external and removed after checking.

## Unified Select Through for mesh elements (local change, 2026-10-30)

The existing toggle now applies to vertices, edges and faces, including mixed mesh selection modes. It remains off by default and saved per viewport, with the visible name Select Through. The header and Select menu stay enabled in Edge and Face Mode and share the same property. Click picking and Box/Lasso/Circle use the stock through-selection projection paths when enabled; normal depth-occluded selection remains active when disabled. Solid, Material Preview and Rendered are supported without changing shading or X-Ray display settings.

The existing RNA identifier `use_select_through_vertices` and stored flag are retained for compatibility with saved files and scripts; their scope now includes all mesh element types. No second toggle, DNA layout or modifier evaluation change is introduced. Both new label and tooltip are localized in all nine catalogs from the preceding localization work. Existing localization edits are preserved on `codex/select-through-elements`. Release INSTALL completed. 474 checks passed on each actual backend, OpenGL and Vulkan, with matching results (948 total). The full matrix covers vertex/edge/face and all mixed modes, toggle on/off, Box/Lasso/Circle and subtraction in Solid, Material Preview and EEVEE Rendered. Separate checks cover occluded click picking for all three element types and shading modes, hidden geometry, multiple edited meshes, perspective projection, Cycles CPU Rendered selection, face-selection Undo/Redo, retained toggle state across selection-mode changes and the localized label/tooltip in all nine catalogs. A file saved by the previous executable retained the enabled flag in all ten saved 3D spaces, with the renamed RNA label and unchanged default-off value. Menus in Edge/Face Mode were visually inspected. The off-state click control accepts Blender's existing front-edge fallback but never a rear edge. Custom clip-volume gestures, modifier-deformed selection and production scenes were not revalidated.

The installed executable is timestamped 2026-10-30 12:55:13 JST and reports base hash `97e896e6079d`; the implementation is included in source commit [`1d0507ec174c`](https://github.com/MaxPuliero/Bmax/commit/1d0507ec174c14d8814a9ad5cde9e7b66aae9a23) on `main`. Python syntax, formatting of changed C++ and diff whitespace checks passed. The initial front-edge click harness expectation was adjusted to the existing fallback behavior; no production-code correction was required. All follow-up scripts, scenes, results, logs, captures, preferences and recovery files were external and removed after checking. Desktop and public binary packages remain unchanged.


## UV editing priority and pins (2026-11-09, local source change)

Shell Outline resolves before editable UV edges, face dots and vertices, so it
cannot cover vertex selection, edge selection or pinned-vertex indicators.
Object Mode retains the outline above its UV wireframe. Diagnostic fills,
constant physical outline width and Modified Edges behavior are preserved.

Pinned vertices are also submitted when ordinary vertex dots are hidden by the
selection mode; non-pinned vertices retain their previous visibility. Pin,
Unpin and Invert Pins explicitly use selected edge endpoints in Edge mode and
selected face corners in Face mode. Vertex/Island selection retains the native
vertex selection rules. Synchronized selection uses the native UV edge/face
tests, retaining sticky selection, hidden-face and multi-object handling.

The standard local runtime was rebuilt and installed on November 9. Validation
passed 243 background assertions across Vertex/Edge/Face, all three Sticky modes,
Sync off, and Sync on with both mesh-derived and valid UV selection. Cases cover
Pin/Unpin/Invert, separate UV corners, and preservation of pins outside selection.
OpenGL and Vulkan each passed 19 graphical assertions: outline on/off preserves
opaque selection pixels and vertex cores (including unselected vertices); pinned
markers are present at their UV positions in Edge/Face mode. The antialiased
fringes blend normally with the underlying outline. The preceding runtime
reproduced the Vertex Mode overlap. Actual UV captures were visually inspected.
These focused checks do not cover interactive undo/redo gestures or every modifier
stack. Source changes remain local and uncommitted; Desktop/public packages are
unchanged. All temporary verification artifacts were external and removed.
See the November 9 entry in [the build guide](BUILD_WINDOWS.md).

# Bmax artist guide

Bmax adds tools for sculpting, rigging, UV inspection and everyday scene work to Blender 5.3.1. This edition covers the `codex/bmax-5.3` branch. This guide focuses on what you can do and where to find it.

[Download Bmax for Windows](https://maxpuliero.gumroad.com/l/bmax) · [What's new](whats-new.md) · [Report a bug](https://github.com/MaxPuliero/Bmax/issues)

## Choose your workflow

| I want to… | Start here |
| --- | --- |
| Sculpt with layers, paint Multires or control brush depth | [Sculpting and painting](sculpt.md) |
| Zoom, export a UV layout, inspect shells or work with pins | [UV editing](uv.md) |
| Make bones easier to read and align | [Rigging](rigging.md) |
| Select and invert vertex groups or spot zero weights | [Vertex Groups](rigging.md#work-with-vertex-groups) |
| Read selection and restriction indicators in the Outliner | [Outliner](interface.md#read-selections-more-easily) |
| Clean scans, control shading or select through a mesh | [Modeling and cleanup](modeling.md) |
| Organize favorites, workspaces and scene visibility | [Interface and viewport](interface.md) |
| Share a project with someone using official Blender | [Saving and compatibility](compatibility.md) |

## Before you start

Download and extract the complete Windows package, then launch **blender.exe** from that folder. Keep the accompanying folders with the executable.

This guide describes the current Bmax features. Your downloaded version may include fewer features; check the download's release notes. The latest changes listed under **What's new** have not yet been added to the public Windows package.

Menu names in this guide use the English interface. For build and release details, see [Windows builds](../BUILD_WINDOWS.md).

## Feature reference

| Area | Features |
| --- | --- |
| Sculpt and paint | Modifier suspension, Shift-held Smooth and Blur, Sculpt Layers, Multires color painting and filtering, brush depth, Repeat Last Stroke, Blend Symmetry, Voxel Remesh and Fix Poles, Face Set cuts, Bevel Mask, Split, and mask extraction and slicing. [Sculpting and painting](sculpt.md) |
| Rigging and weights | Octahedral Radius and Axis Size, connected Bendy Bone display, name and axis visibility, synchronized bone hiding, Align Master, bone defaults, and vertex group selection, inversion and warnings. [Rigging](rigging.md) |
| Modeling | Mesh Holes, Fill Holes and patch Face Sets, Separate, normal weighting, Select Through, Knife and Scale behavior, origin axes, Decimate caching, and modifier defaults. [Modeling and cleanup](modeling.md) |
| UV editing | Shell Outline, Overlap, Flipped UVs and independent fills, Object Mode inspection, Modified Edges, image opacity and stable framing, and pins across selection modes. [UV editing](uv.md) |
| Interface and viewport | Outliner selection and restrictions, Shift numeric input, Quick Favorites, multi-object editing, workspace view continuity, Local View lighting and camera references, coincident selection outlines, Hair Curves themes, instance colors, and translations. [Interface and viewport](interface.md) |
| Files and Windows | Selective modified-image saving, Save as Official and color backups, Bmax branding and bug reporting, and GPU support in the Windows runtime. [Saving and compatibility](compatibility.md) · [Windows builds](../BUILD_WINDOWS.md) |

The [feature inventory](../FEATURES.md) records technical details, validation and changes across versions.

## Getting help

Choose **Help > Report a Bmax Bug**. Describe what you were doing, what you expected and what happened. A screenshot or a small example file helps. If possible, mention whether the same issue happens in official Blender.

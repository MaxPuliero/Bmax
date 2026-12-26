# Bmax — Blender for artists

Bmax is a custom Blender 5.3.1 build with tools for sculpting, rigging, UV editing and everyday scene work.

[**Download for Windows**](https://maxpuliero.gumroad.com/l/bmax) · [**Artist guide**](doc/bmax/manual/README.md) · [**What's new**](doc/bmax/manual/whats-new.md)

The December 26 changes are in the source and local Windows build. The Gumroad download has not yet been updated.

## Make room for your workflow

- **UV and Image Editors** — Zoom evenly with Ctrl + middle mouse drag and [export a UV layout](doc/bmax/manual/uv.md#export-a-uv-layout) without leaving Texture Paint.
- **Grease Pencil** — [See selected strokes](doc/bmax/manual/whats-new.md#grease-pencil-in-draw-mode) when using the Lasso in Draw Mode.
- **Outliner:** distinguish selected objects from their collections and spot visibility, selection and view layer restrictions inside collapsed hierarchies.
- **Vertex Groups:** find deform groups first in Object Data Properties, spot empty or zero-weight groups, activate groups without changing the viewport selection, and use the left-hand selection icon to select multiple groups and invert their weights in Weight Paint and Edit Mode. [Vertex group controls](doc/bmax/FEATURES.md#vertex-group-selection-and-weight-inversion)
- **Sculpt masks:** extract or slice masks to new objects while keeping material assignments, flat or smooth shading and object scale.
- **Sculpt and paint:** build adjustable Multires sculpt layers, paint color detail, control brush depth and blend symmetry. [Hold Shift to select and edit Smooth](doc/bmax/manual/sculpt.md#edit-smooth-while-holding-shift) before starting a stroke.
- **Rig with clearer bones:** adjust bone width and axis size, keep selected controls readable and align bones to a master.
- **Inspect UVs:** spot overlaps and flipped faces, outline shells and adjust the texture background independently.
- **Clean up meshes:** highlight open boundaries, fill holes, separate parts and control normal weighting.
- **Work comfortably:** manage Quick Favorites, carry your view between workspaces, edit selected objects together and [type numeric property values with Shift held](doc/bmax/manual/interface.md#enter-numbers-while-shift-is-already-held), using the number row or keypad.
- **Save textures selectively:** inspect modified images in a compact scrolling list, select individual images or all images, and save each UDIM set as one image. See [Saving and compatibility](doc/bmax/manual/compatibility.md#choose-which-modified-images-to-save).

Browse the [artist guide](doc/bmax/manual/README.md) for practical instructions, images and feature limits.

The Blender 5.3.1 build is compiled and verified locally on `codex/bmax-5.3`. The preserved 5.2.3 source is on `codex/bmax-5.2.3`; the public download has not been replaced with the 5.3 build. See [5.3.1 build verification](doc/bmax/BUILD_WINDOWS.md#blender-531-update-2026-12-09).

See the [Outliner and Sculpt mask verification](doc/bmax/FEATURES.md#outliner-selection-and-visibility-and-sculpt-mask-extraction).

## Recognize deform groups and zero weights

Deform groups appear first in Object Data Properties. A bone icon identifies
a weighted deform group and the vertex group icon identifies a weighted regular
group. A warning replaces either icon when a group is empty or its weights are
all zero.

<img src="doc/bmax/media/vertex_group_status.png" alt="Vertex Groups list with selection icons on the left, a bone for a weighted deform group, vertex group icons for regular groups, and warning icons for empty or zero-weight groups" width="214">

## Choose which modified images to save

With **Save Modified Images: Ask**, the project-save prompt lists modified images
and lets you choose which ones to save or pack with the project.
[Read the saving guide](doc/bmax/manual/compatibility.md#choose-which-modified-images-to-save).

<img src="doc/bmax/media/modified_images_save_prompt.png" alt="Project-save prompt listing modified base color, normal and roughness images with individual save checkboxes" width="659">

## Get started

Local Windows runtimes rebuilt on November 14 include NVIDIA CUDA/OptiX and AMD HIP kernels. See the [build audit](doc/bmax/BUILD_WINDOWS.md#cuda-optix-and-hip-rebuild-524-upgrade-2026-11-14) for tested hardware and package status. Public downloads are updated separately.

Download and extract the complete Windows package, then run **blender.exe** from its folder. Keep the accompanying files together.

The guide describes the current Bmax features. Recent improvements may arrive in a later download; see [What's new](doc/bmax/manual/whats-new.md) and the download's release notes.

## Share your work

Use **File > Save as Official…** to prepare a separate copy for official Blender. Read [Saving and compatibility](doc/bmax/manual/compatibility.md) for painted Multires assets, Sculpt Layers and instance colors.

## Get help

Choose **Help > Report a Bmax Bug**, or visit the [Bmax issue tracker](https://github.com/MaxPuliero/Bmax/issues). Include your version, reproduction steps and a screenshot or small example file when possible.

## About Bmax

Bmax is an independent Blender build by Max Puliero, based on Blender by the Blender Foundation and its contributors. It is licensed under the GNU General Public License, version 3; see [COPYING](COPYING). Bundled components retain their respective licenses.

For contributors: [development documentation](doc/bmax/DEVELOPMENT.md).

### GPU support in future Windows builds

Keep NVIDIA CUDA and OptiX, AMD HIP, and precompiled GPU kernels enabled:
`WITH_CYCLES_DEVICE_CUDA=ON`, `WITH_CYCLES_DEVICE_OPTIX=ON`,
`WITH_CYCLES_DEVICE_HIP=ON`, `WITH_CYCLES_CUDA_BINARIES=ON`, and
`WITH_CYCLES_HIP_BINARIES=ON`. Prepare the matching CUDA, OptiX and HIP toolchains
before configuring. Disabling kernel packaging can prevent supported GPUs from
appearing in Cycles on computers without the compilers installed.

Distribute the complete installed runtime, including `scripts/addons_core/cycles/lib`.
Verify CUDA/OptiX device detection and GPU rendering, and check that every expected
HIP kernel is packaged. AMD hardware rendering requires a separate AMD validation.
Follow the [current Windows build instructions](doc/bmax/BUILD_WINDOWS.md#cuda-optix-and-hip-rebuild-524-upgrade-2026-11-14).

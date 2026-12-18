# Aisjam's Blender Tools

Welcome to my collection of Blender scripts, add-ons, and experiments.

I use Blender for 3D modelling, animation, visualisation, and procedural workflows. Over time, I've developed various tools to simplify repetitive tasks, experiment with new techniques, and improve my creative workflow.

This repository is where I share those tools with anyone who might find them useful.

## Publicly available modules

### Procedural & parametric modelling

| Module | Description | Compatibility |
| --- | --- | --- |
| [Parametric Modelling Suite](https://github.com/Aisjam/blender-parametric-modelling) | Ten non-destructive Geometry Nodes modifier assets for forms, structures, surfaces, distribution and detailing. Includes a workflow for saving customised modifiers to the Asset Browser. | Blender 4.3+ |
| [Splinewright](https://github.com/Aisjam/blender-spline-wright)<br>[Download v0.2.0](https://github.com/Aisjam/blender-spline-wright/raw/main/dist/Splinewright_0.2.0.zip) | Rule-based modular assembly along splines and planar grids, with automatic fitting, corner-aware alignment, pattern variation and optional curve deformation. | Blender 4.3+ |

### Mesh modelling & fabrication

| Module | Description | Compatibility |
| --- | --- | --- |
| [ThreadMaker](https://github.com/Aisjam/blender-threadmaker)<br>[Download v0.4.0](https://github.com/Aisjam/blender-threadmaker/raw/main/dist/ThreadMaker-0.4.0.zip) | Makes visual screw threads directly from selected cylindrical geometry, with optional matching cap threads. Intended for visual modelling, not manufacturing tolerances. | Blender 4.2+ |
| [LP Cracks Toolkit](https://github.com/Aisjam/blender-lowpoly-cracks-toolkit)<br>[Download v0.3.3](https://github.com/Aisjam/blender-lowpoly-cracks-toolkit/raw/main/releases/LP_Cracks_Toolkit_0.3.3.zip) | Generates seeded stress cracks, branching Y fractures, lightning cracks, chipped edges, corners and surface pits using Boolean cutters. Supports cracks that follow connected faces, density-based scattering and non-destructive damage with a baked-copy option. | Blender 4.2+ (tested 4.3.2) |

### Materials & texturing

| Module | Description | Compatibility |
| --- | --- | --- |
| [Gradient Mapper](https://github.com/Aisjam/blender-gradient-mapper)<br>[Download v0.5.8](https://github.com/Aisjam/blender-gradient-mapper/raw/main/dist/Gradient_Mapper_0.5.8.zip) | Selection-driven gradient atlas texturing with baked UV shading, raycast ambient occlusion, custom material profiles, topology-flow and screen projection. Uses standard `UVMap`, a single material slot and Principled BSDF for game-ready assets. | Blender 4.2+ (tested 4.3.2) |

### Object & scene utilities

| Module | Description | Compatibility |
| --- | --- | --- |
| [Origin Toolkit](https://github.com/Aisjam/blender-origin-toolkit)<br>[Download v1.0.0](https://github.com/Aisjam/blender-origin-toolkit/raw/main/dist/origin_toolkit-1.0.0.zip) | Brings origin controls into one sidebar panel. Snap pivots to object bounds, world axes or selected geometry for precise spawning, scaling and rotation. Supports shared pivots for multi-part assets. | Blender 4.2+ (tested 4.3.2) |
| [Rename Mesh Children](https://github.com/Aisjam/Blender-renamemeshchild) | Renames mesh datablocks to match their owning object names from the Outliner right-click menu. | Blender 3.6+ |
| [Align Origin Axes to Cursor](https://github.com/Aisjam/Blender-Align-Origin-Axes-to-Cursor) | Aligns a selected local axis of each mesh towards the 3D Cursor without moving its visible geometry. | See module README |

### Sound design

| Module | Description | Compatibility |
| --- | --- | --- |
| [Mesh to Wavetable](https://github.com/Aisjam/blender-mesh-to-wavetable) | Converts orthographic mesh projections into mono audio wavetables for synthesizers such as Vital, with six directions, multiple objects, projection zoom and waveform previews. | Blender 4.2+ |

### Game development & export

| Module | Description | Compatibility |
| --- | --- | --- |
| [Blender to Horizon Studio Export](https://github.com/Aisjam/blender-to-horizon-studio-export) | Exports USDA assets with PNG texture validation and normalisation, batch export, non-destructive geometry preparation, and optional material detection, naming and channel packing. Prototype; verify importer compatibility with your own assets. | Blender 5.2+ |
| [Blender to Game Engine](https://github.com/Aisjam/Blender-to-Game-Engine-Addon) | Exports individual, grouped or scene assets to OBJ/FBX for game engines. | Legacy — Blender 2.74 |

Where a direct download is provided, use the versioned installer ZIP rather than GitHub's **Code → Download ZIP** source archive. Follow the installation instructions in each module's repository.

Existing bundled modules are included as Git submodules under `Addons/`. Other modules can be downloaded from their linked repositories. Clone the collection with:

```bash
git clone --recurse-submodules https://github.com/Aisjam/Blender.git
```

For an existing clone, run `git submodule update --init --recursive`.

## YouTube

I also create videos covering 3D modelling, Blender, creative software, and projects I'm working on.

- [Aisjam 3D — Blender and 3D content](https://www.youtube.com/@aisjam3D)
- [Aisjam — Main channel](https://www.youtube.com/@Aisjam)

Where possible, I'll include demonstrations or tutorials showing how the tools work.

## Using the Tools

Some projects are complete Blender add-ons, while others are standalone Python scripts, node setups, or experimental files.

Each project will have its own instructions where needed.

Please check compatibility with your version of Blender before using any scripts or add-ons.

## Feedback

If you find a bug, have a suggestion, or want to share something you've created using these tools, feel free to open an issue.

---

## Support & Connect

If you find this tool useful, consider giving the repository a ⭐ on GitHub. It helps others discover the project and supports the continued development of free creative tools.

- [Website](https://aisjam.com.au/)
- [GitHub](https://github.com/Aisjam)
- [YouTube — Aisjam](https://www.youtube.com/@Aisjam)
- [YouTube — Aisjam 3D](https://www.youtube.com/@aisjam3D)
- [YouTube — Aisjam Immersive](https://www.youtube.com/@AisjamImmersive)
- [Explore more Blender tools](https://github.com/Aisjam/Blender)

Created by [Aisjam](https://aisjam.com.au/)

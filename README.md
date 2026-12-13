# Aisjam's Blender Tools

Welcome to my collection of Blender scripts, add-ons, and experiments.

I use Blender for 3D modelling, animation, visualisation, and procedural workflows. Over time, I've developed various tools to simplify repetitive tasks, experiment with new techniques, and improve my creative workflow.

This repository is where I share those tools with anyone who might find them useful.

## Publicly available modules

### Procedural & parametric modelling

| Module | Description | Compatibility |
| --- | --- | --- |
| [Parametric Modelling Suite](https://github.com/Aisjam/blender-parametric-modelling) | Ten non-destructive Geometry Nodes modifier assets for forms, structures, surfaces, distribution and detailing. Includes a workflow for saving customised modifiers to the Asset Browser. | Blender 4.3+ |
| [Splinewright](https://github.com/Aisjam/blender-spline-wright) | Rule-based modular assembly along splines and planar grids, with automatic fitting, corner-aware alignment, pattern variation and optional curve deformation. | Blender 4.3+ |

### Mesh modelling & fabrication

| Module | Description | Compatibility |
| --- | --- | --- |
| [ThreadMaker](https://github.com/Aisjam/blender-threadmaker) | Makes visual screw threads directly from selected cylindrical geometry, with optional matching cap threads. | Blender 4.2+ |

### Object & scene utilities

| Module | Description | Compatibility |
| --- | --- | --- |
| [Rename Mesh Children](https://github.com/Aisjam/Blender-renamemeshchild) | Renames mesh datablocks to match their owning object names from the Outliner right-click menu. | Blender 3.6+ |
| [Align Origin Axes to Cursor](https://github.com/Aisjam/Blender-Align-Origin-Axes-to-Cursor) | Aligns a selected local axis of each mesh towards the 3D Cursor without moving its visible geometry. | See module README |

### Sound design

| Module | Description | Compatibility |
| --- | --- | --- |
| [Mesh to Wavetable](https://github.com/Aisjam/blender-mesh-to-wavetable) | Converts orthographic mesh projections into mono audio wavetables for synthesizers such as Vital, with six directions, multiple objects, projection zoom and waveform previews. | Blender 4.2+ |

### Game development & export

| Module | Description | Compatibility |
| --- | --- | --- |
| [Blender to Horizon Studio Export](https://github.com/Aisjam/blender-to-horizon-studio-export) | Exports USDA assets with PNG texture validation and normalisation, batch export, non-destructive geometry preparation, and optional material detection, naming and channel packing. Prototype; Horizon Studio importer testing pending. | Blender 5.2+ |
| [Blender to Game Engine](https://github.com/Aisjam/Blender-to-Game-Engine-Addon) | Exports individual, grouped or scene assets to OBJ/FBX for game engines. | Legacy — Blender 2.74 |

Existing bundled modules are included as Git submodules under `Addons/`. Other modules can be downloaded from their linked repositories. Clone the collection with:

```bash
git clone --recurse-submodules https://github.com/Aisjam/Blender.git
```

For an existing clone, run `git submodule update --init --recursive`.

## Gradient Mapper

Selection-driven gradient atlas texturing for Blender 4.2+ with raycast ambient occlusion, gradient profiles and standard UV mapping. Version 0.5.8 enforces Principled BSDF, one material slot and `UVMap`, and repairs legacy emission materials when loading Blender files.

- [Gradient Mapper repository](https://github.com/Aisjam/blender-gradient-mapper)
- **[Download Gradient Mapper v0.5.8 (Blender installer ZIP)](https://github.com/Aisjam/blender-gradient-mapper/raw/main/dist/Gradient_Mapper_0.5.8.zip)**

Repository access is required for this download.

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

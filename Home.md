# NormalBake

A clean-room C# (.NET 8) texture baker: high-poly detail into a low-poly mesh's UV space.

NormalBake bakes normal, height, AO, curvature, thickness, position, ID, mask and coverage maps with a projection bake (Cignoni et al. 1998), a MikkTSpace-faithful tangent basis and a managed watertight BVH ray tracer. Output is bit-identical for fixed parameters, whatever the thread count.

## Where it fits

NormalBake is the **third** stage of a three-tool asset pipeline:

```
quadremesh (retopology) → uvbake (UV unwrap) → normalbake (texture bake)
```

The other two: [quadremesh](https://github.com/mattscott/quadremesh) · [uvbake](https://github.com/mattscott/uvbake). Each tool works on its own.

## Formats

OBJ, binary glTF (.glb) and binary FBX in; PNG (8/16-bit), DDS (BC5/BC7) and EXR out.

## Pages

- [[Getting Started]]: build, test and install
- [[CLI Reference]]: every command-line option
- [[Library API]]: using it from C#
- [[Design Docs]]: the research and plans behind it

## Samples

Procedural test meshes baked by NormalBake (normal, AO, curvature):

| | Normal | AO | Curvature |
|---|---|---|---|
| sphere | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/sphere_normal.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/sphere_ao.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/sphere_curvature.png) |
| box | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/box_normal.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/box_ao.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/box_curvature.png) |
| cylinder | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/cylinder_normal.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/cylinder_ao.png) | ![](https://raw.githubusercontent.com/mattscott/normalbake/main/docs/samples/cylinder_curvature.png) |

## Contributing and security

Bug reports with a reproducing mesh are the most useful thing you can send. See
[CONTRIBUTING.md](https://github.com/mattscott/normalbake/blob/main/CONTRIBUTING.md). Report security issues privately, as described in
[SECURITY.md](https://github.com/mattscott/normalbake/blob/main/SECURITY.md), not in a public issue.

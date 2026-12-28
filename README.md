# interactor-bake-guest

Alpha culling and texture atlases for avatar meshes as a `godot-sandbox` guest, the CPU part of RFD66606-2284's bake stage.

## What it is for

`bake.elf` takes UVs, indices and RGBA8 pixels and returns arrays. It drops triangles whose texture is mostly transparent, packs a mesh's textures into one atlas, and moves the UVs into it. It has no filesystem, sockets or host objects, so it runs unmodified in any sandbox host. [RFD66606-2284](https://github.com/V-Sekai-fire/manuals-weftspun/tree/main/rfd/2284-a-quest-variant-by-sandbox-guests) owns the bake stage, and `bake.h` declares the functions.

## Build and run

```sh
tools/build.sh --precision double --out build
```

This writes one ELF for the precision, single or double, with a list of the commits it was built against and the licences of what is linked into it. It finds `contract-runtime-guest` and `repository-riscv64-sysroot` through `GUEST_RUNTIME_ROOT` and `RISCV64_SYSROOT`, or under `WEFT_ROOT`, the goal manifest's workspace.

```sh
tests/bake/build.sh
```

It builds the guest and, given a sandbox host, runs each gate against a clean input and a planted defect that must fail. The script's header names the toolchain and checkouts it reads.

## Status

The `guest` workflow builds both precisions and releases them from `main`. The gates are run by hand with `tests/bake/build.sh`, which needs a sandbox host.

## Licence

MIT. See `LICENSE`.

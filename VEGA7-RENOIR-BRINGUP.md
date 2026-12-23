# Vega 7 / Renoir bring-up

This branch targets the Radeon Vega 7 integrated GPU in the Ryzen 7 Pro 4750U (Renoir, GFX9 / gfx90c).

## What is already in the tree

- The `amdgpu-port` feature compiles the Linux AMDGPU kernel driver into Stela's Linux environment.
- The `radv` feature selects the AMDGPU + Mesa RADV Vulkan path for Stela's Metal implementation.
- The RADV host test has a Renoir fixture. It creates RADV against Mesa's no-op AMDGPU DRM shim, exercises a compute pipeline and submission path, and checks that the ioctls used are registered by Stela's AMDGPU port.

The fixture is deliberately hardware-independent. It does **not** test the laptop's firmware loading, real GPU reset behaviour, display output, actual memory mapping, or sustained rendering.

## Build and test

Run from the repository root on a supported build host with the toolchain described in the main README:

```sh
cargo xtask gpu fetch
cargo xtask gpu radv-test
cargo xtask boot build --radv
```

The RADV test is a software/shim test, not a physical-GPU benchmark. Keep its output and logs.

## Physical laptop validation

The target machine is the Ryzen 7 Pro 4750U with its integrated Radeon Vega 7. The expected AMDGPU PCI identity for Renoir is vendor `1002`, device `1636`; confirm the actual PCI ID from the machine rather than assuming firmware exposes it identically.

Boot the generated image from UEFI and collect the Stela boot log. Validation must establish, in order:

1. PCI discovery identifies the integrated AMD GPU.
2. Stela's AMDGPU probe admits the device and loads the required firmware.
3. RADV enumerates the physical device as an integrated GPU.
4. The first Vulkan submission completes without a timeout or GPU reset.
5. The Metal service opens and a simple rendered frame reaches the laptop's internal display.
6. Suspend/resume and repeated rendering do not leave the GPU or display in a broken state.

Until those checks pass on the actual laptop, describe Renoir as **experimental**, not supported. A successful compile or shim test is not a substitute for a real boot.
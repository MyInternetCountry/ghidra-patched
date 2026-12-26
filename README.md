# Ghidra Patched

A Ghidra fork with fixe for reverse engineering ARMV5T devices.

## Differences from stock Ghidra

- [ARM5T false `BL` bug](): disables standalone Thumb-1 `BL`/`BLX` halfwords on ARM5T so erased flash (`FF FF`) is not analyzed as calls. Complete 32-bit calls and ARM4T behavior are preserved.

## Build

Requires JDK 25, Python 3, and a native C/C++ toolchain.

```bash
./build.sh
```

Sources are cached in `build/`; the host-platform ZIP is written to `dist/`.

Prebuilt archives: [Releases](https://github.com/MyInternetCountry/ghidra-patched/releases).

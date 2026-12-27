# lzhang_cosmos_wired

Cosmos-generated split keyboard (RP2040, Lemon wired microcontrollers),
imported from `firmware-cosmotyl-v1.zip` and renamed from `cosmotylv1`.

Device version: 12.2.0.

## Build

From the root of this repository, build each half separately.
The `uf2-split-left` and `uf2-split-right` targets build the
handedness-specific UF2 and then attempt to flash it, so they
require the microcontroller in bootloader mode (RP2-RP2 drive).
The built UF2 is also left in `.build/`.

```sh
qmk compile -kb cosmos/lzhang_cosmos_wired -km default -t uf2-split-left
qmk compile -kb cosmos/lzhang_cosmos_wired -km default -t uf2-split-right -e TARGET=cosmos_lzhang_cosmos_wired_default_right
```

Flash both halves: enter bootloader mode on each microcontroller
(double-tap reset) and copy the matching `.uf2` file to the
RP2-RP2 drive.

# lzhang_cosmos_wired

Cosmos-generated split keyboard (RP2040, Lemon wired microcontrollers),
imported from `firmware-cosmotyl-v1.zip` and renamed from `cosmotylv1`.

Device version: 12.2.0.

## Build

```sh
keyboards/cosmos/lzhang_cosmos_wired/build.sh
```

The script builds each half separately and checks that the two
UF2s are handedness variants of one firmware. The UF2s land in
`.build/`.

Manual equivalent, from the root of this repository. The
`uf2-split-left` and `uf2-split-right` targets build the
handedness-specific UF2 and then attempt to flash it, so they
require the microcontroller in bootloader mode (RP2-RP2 drive).
`PROGRAM_CMD=true` skips the flash attempt when building without
hardware:

```sh
qmk compile -kb cosmos/lzhang_cosmos_wired -km default -t uf2-split-left -e PROGRAM_CMD=true
qmk compile -kb cosmos/lzhang_cosmos_wired -km default -t uf2-split-right -e TARGET=cosmos_lzhang_cosmos_wired_default_right -e PROGRAM_CMD=true
```

Flash both halves: enter bootloader mode on each microcontroller
(double-tap reset) and copy the matching `.uf2` file to the
RP2-RP2 drive.

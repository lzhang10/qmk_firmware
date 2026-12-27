# lzhang10 additions on `lzhang10-v2`

This file lists only keyboards and keymaps added on `lzhang10-v2`.
Each entry points to the directory that holds its build instructions.
Upstream keyboards and keymaps are not listed here.

Base: `lzhang10-v2` contains 11 commits on top of upstream
`master` at `08c662f286ddfd12a985f57b584b02eca5af0ae6`
(2026-09-05). Verify with:

```sh
git merge-base upstream/master HEAD
git log --oneline $(git merge-base upstream/master HEAD)..HEAD
```

## Keyboards

| Keyboard | Keymaps | Notes |
|---|---|---|
| `keyboards/cosmos/lzhang_cosmos_wired/` | `default` | Cosmos-generated split RP2040 keyboard. Build with `keyboards/cosmos/lzhang_cosmos_wired/build.sh`. See `keyboards/cosmos/lzhang_cosmos_wired/readme.md`. Commits: `d3b0242764`, `d76c4b7b34`, `71069b494a`. |

## Keymaps

All keymaps below run on the upstream `converter/usb_usb/leonardo`
keyboard. Build from the repository root:

```sh
qmk compile -kb converter/usb_usb/leonardo -km <keymap>
```

Do not flash from a sandbox. Flashing needs the USB device on the
host. See `keyboards/converter/usb_usb/keymaps/AGENTS.md`.

| Keymap | Purpose | Notes |
|---|---|---|
| `keyboards/converter/usb_usb/keymaps/lzhang10.advantage2/` | Kinesis Advantage 2 passthrough | See `keyboards/converter/usb_usb/keymaps/lzhang10.advantage2/README.lzhang.md`. Commit: `8ea1a394dc`. |
| `keyboards/converter/usb_usb/keymaps/lzhang10.magic/` | Apple Magic Keyboard passthrough | See `keyboards/converter/usb_usb/keymaps/lzhang10.magic/README.lzhang.md`. Its `common` entry is a symlink to `../lzhang10.advantage2`. Commit: `80242c3d47`. |

## Supporting changes to upstream files

These edits make the keymaps above work. They are not new
keyboards or keymaps.

| File | Change | Commit |
|---|---|---|
| `keyboards/converter/usb_usb/custom_matrix.cpp` | Disable unused USB hubs and add idle-keepalive wake tap. | `da3e0997f5`, `2837fb0ee0` |
| `tmk_core/protocol/usb_hid/parser.cpp` | Support Apple USB Magic Keyboard (A1644) non-standard reports. | `e76fddd791` |

# zmk-humla

ZMK firmware for my [Humla keyboard](https://github.com/jimmerricks/humla),
a 36-key wireless unibody board with a nice!nano v2 controller. The repo is
a fork of [nekoewen/zmk-ewen-humla](https://github.com/nekoewen/zmk-ewen-humla).

The keymap is a port of my QMK Microdox keymap
([toddky/qmk_firmware](https://github.com/toddky/qmk_firmware/tree/main-20240625/keyboards/boardsource/microdox/keymaps/toddyamakawa)).
It lives in `config/boards/shields/humla/humla.keymap`.

## Build

Every push builds the firmware with GitHub Actions. The `.uf2` file is in
the `firmware` artifact of the run. ZMK is pinned to the `v0.3` release in
`config/west.yml` and `.github/workflows/build.yml`.

To build locally from a ZMK `v0.3` west workspace:

```
west build -p -s app -d build/humla -b nice_nano_v2 -- \
    -DZMK_CONFIG=/path/to/zmk-humla/config -DSHIELD=humla
```

The output is `build/humla/zephyr/zmk.uf2`.

## Flash

1. Plug the board in with a USB-C data cable.
2. Double-tap the reset button next to the controller. The board mounts as
   a USB drive named `NICENANO`.
3. Copy the `.uf2` file onto the drive. The board reboots with the new
   firmware. Bluetooth pairings are kept.

## Reading the diagrams

- Each key has two lines. The bottom line is what a tap sends. The top
  line is the shifted symbol, or the modifier you get by holding the key.
- An empty key does nothing new on that layer. It passes through to the
  layer below.
- A small box marks the thumb key you are holding to be on that layer.

## Hold/tap keys

These match QMK `TAPPING_TERM 0` with `RETRO_TAPPING`. The modifier is
active the moment the key goes down. The tap key is sent only if you
release without pressing any other key in between.

| Key                       | Hold  | Tap       |
|---------------------------|-------|-----------|
| Right inner thumb         | Shift | Backspace |
| Right middle thumb on NAV | Shift | Space     |

S, D and F on NAV are plain Gui, Alt and Ctrl. They no longer send Tab
when tapped.

## Base layer: Qwerty

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │       │       │       │       │  │       │       │       │       │       │
│   Q   │   W   │   E   │   R   │   T   │  │   Y   │   U   │   I   │   O   │   P   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │       │       │   :   │
│   A   │   S   │   D   │   F   │   G   │  │   H   │   J   │   K   │   L   │   ;   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │   <   │   >   │   ?   │
│   Z   │   X   │   C   │   V   │   B   │  │   N   │   M   │   ,   │   .   │   /   │
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │       │       │       │  │ SHIFT │       │       │
                │CONTROL│ NUMBER│  NAV  │  │ BKSPC │ SPACE │  FUNC │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

## Alternate base layer: Colemak-DH

Switch with CONTROL + K. Switch back with CONTROL + J. The board starts on
Qwerty every time it powers up.

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │       │       │       │       │  │       │       │       │       │   :   │
│   Q   │   W   │   F   │   P   │   B   │  │   J   │   L   │   U   │   Y   │   ;   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │       │       │       │
│   A   │   R   │   S   │   T   │   G   │  │   M   │   N   │   E   │   I   │   O   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │   <   │   >   │   ?   │
│   Z   │   X   │   C   │   D   │   V   │  │   K   │   H   │   ,   │   .   │   /   │
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │       │       │       │  │ SHIFT │       │       │
                │CONTROL│ NUMBER│  NAV  │  │ BKSPC │ SPACE │  FUNC │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

## NAV layer (hold left inner thumb)

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │       │       │       │       │  │       │       │       │       │       │
│  ESC  │  DEL  │  PGUP │  PGDN │  HOME │  │       │       │ INSERT│       │       │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │       │       │       │
│ ENTER │  GUI  │  ALT  │  CTRL │ BKSPC │  │   ←   │   ↓   │   ↑   │   →   │  TAB  │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │       │       │       │
│ SHIFT │ CTRL-X│ CTRL-C│ CTRL-V│  END  │  │  HOME │  PGDN │  PGUP │  END  │ CTRL-F│
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │       │       │  ┌─┐  │  │       │ SHIFT │       │
                │       │       │  └─┘  │  │       │ SPACE │       │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

## NUMBER layer (hold left middle thumb)

Left hand is a number pad. Hold Shift (right inner thumb) with a number
for the symbol above it.

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │   (   │   *   │   &   │       │  │       │       │       │       │       │
│   ~   │   9   │   8   │   7   │       │  │   `   │   (   │   )   │   \   │   |   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│   )   │   #   │   @   │   !   │       │  │       │       │       │       │       │
│   0   │   3   │   2   │   1   │   -   │  │   "   │   {   │   }   │   -   │   _   │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │   ^   │   %   │   $   │       │  │       │       │       │       │       │
│   `   │   6   │   5   │   4   │       │  │   '   │   [   │   ]   │   =   │   +   │
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │       │  ┌─┐  │       │  │       │       │       │
                │       │  └─┘  │       │  │       │       │       │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

## CONTROL layer (hold left outer thumb)

The left half is your Microdox control layer. The right half adds the
Bluetooth keys, which the Microdox did not need.

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │       │       │       │       │  │       │       │       │       │       │
│       │       │  VOL+ │  VOL- │       │  │  BT 1 │  BT 2 │  BT 3 │  BT 4 │  BT 5 │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │  CTRL │  CTRL │  CTRL │       │  │       │       │       │       │       │
│       │   ←   │   ↑   │   →   │       │  │       │ QWERTY│COLEMAK│       │       │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │ MEDIA │ MEDIA │ MEDIA │       │  │   BT  │       │       │ CLEAR │  BOOT │
│       │  PREV │  PLAY │  NEXT │       │  │ CLEAR │USB/BLE│       │ ALL BT│ LOADER│
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │  ┌─┐  │       │       │  │       │       │       │
                │  └─┘  │       │       │  │       │       │       │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

Ctrl-←, Ctrl-↑ and Ctrl-→ are the macOS shortcuts for previous workspace,
show workspaces and next workspace.

| Key          | Position  | What it does                                       |
|--------------|-----------|----------------------------------------------------|
| BT 1 to BT 5 | Y U I O P | Select a Bluetooth profile, one paired device each |
| BT CLEAR     | N         | Forget the pairing on the current profile          |
| BT CLEAR ALL | .         | Forget the pairings on all five profiles           |
| USB/BLE      | M         | Toggle output between USB and Bluetooth            |
| BOOT LOADER  | /         | Reboot into the bootloader for flashing over USB   |

## FUNC layer (hold right outer thumb)

```
┌───────┬───────┬───────┬───────┬───────┐  ┌───────┬───────┬───────┬───────┬───────┐
│       │       │       │       │       │  │       │       │       │       │       │
│  F11  │   F9  │   F8  │   F7  │       │  │       │       │SCRLLCK│CAPSLCK│NUMLOCK│
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │ PRINT │  │       │       │       │       │       │
│  F10  │   F3  │   F2  │   F1  │ SCREEN│  │       │  CTRL │  ALT  │  GUI  │ SHIFT │
├───────┼───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┼───────┤
│       │       │       │       │       │  │       │       │       │       │       │
│  F12  │   F6  │   F5  │   F4  │       │  │       │       │       │       │       │
└───────┴───────┼───────┼───────┼───────┤  ├───────┼───────┼───────┼───────┴───────┘
                │       │       │       │  │       │       │  ┌─┐  │
                │       │       │CONTROL│  │       │       │  └─┘  │
                └───────┴───────┴───────┘  └───────┴───────┴───────┘
```

The CONTROL layer is also reachable from FUNC with the left inner thumb.

## Differences from the Microdox keymap

- No physical keys are missing. Both boards are 3x5+3, 36 keys.
- S, D and F on NAV are plain Gui, Alt and Ctrl. On the Microdox each
  also sent Tab when tapped.
- Z on NAV is Shift. On the Microdox it held the FUNC layer.
- The RGB layer is gone.
- Bluetooth keys are added on the right half of the CONTROL layer.
- The Qwerty and Colemak keys switch layers instead of setting a default
  layer. In use it is the same.

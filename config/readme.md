# Takieyda's Corne v3 Layout

## Description

Modifications for the [PandaKB Corne V3 Choc PCB Kit](https://pandakb.com/shop/pcb-kit/corne-v3-choc-pcb-kit/) (Should work for other Corne boards running ZMK.).

A layout that adapts my Planck/Preonic layout and adds a number of other ZMK features. Semper tinker!

## Building / Flashing Instructions

> Additonal instructions at [How to Flasch NICENANO Firmware | PandaKB](https://pandakb.com/guides/how-to-flash-nicenano-firmware/).

### Building Firmware

1. Clone the repo
2. Modify files as desired
3. Commit changes. Upon commit, GitHub workflow will build new firmware artifacts
4. Download and extract artifacts ZIP archive

### Flashing Firmware

1. Choose appropriate `.uf2` files for left and right halves
2. Power off halves
3. Connect left or right half to USB
4. Press reset button twice. Controller will mount as a storage drive
5. Copy `[left|right].uf2` file to the controller
6. Eject the storage drive
7. Disconnect USB
8. Repeat for other half

## Features

### Layers

- Layers
  - QWERTY `Adjust+J`
  - Colemak `Adjust+K`
  - Lower: Symbols, F-keys, Media controls
  - Raise: Numbers, other symbols, PgUp/PgDn, Home/End
  - Nav: Hold `Esc`, Volume controls, and VIM style arrow keys.
  - Adjust: Hold `Lower`+`Raise`, BT Controls, BLE/USB output, external power toggle
  - Underglow Control (UGCTL): Hold `Lower`+`Nav` to access underglow controls, external power toggle
  - Underglow Show (UGSHO): `Adjust+L` to display an underglow/per-key color gradient
    - Return to QWERTY or Colemak to exit
  - Extra1/2/3: Unassigned, For ZMK Studio support to add additional layers
- Momentary UG RGB on layer hold (Lower, Raise, Nav, Adjust)

### Behaviors

- Home Row Mods
- Sticky Shift / Capdace: Hold for `Shift`, tap for sticky shift, double tap for Caps Lock
- Momentary UG RGB on layer hold (Lower, Raise, Nav, Adjust)
  - Via a likely kludge of Macros and Behaviors

#### Home Row Mods

|   A    |   S   |    D    |    F     |     |    J     |    K    |   L   |   ;    |
| :----: | :---: | :-----: | :------: | :-: | :------: | :-----: | :---: | :----: |
| LShift | LCtrl |  LGUI   |   LAlt   |     |   RAlt   |  RGUI   | RCtrl | RShift |
| &uArr; |   ^   | &diams; | &#x2325; |     | &#x2325; | &diams; |   ^   | &uArr; |

### Combos

Held over from Nick Coutsos' ZMK [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) Demo board.

![Combos image](assets/keymap_combos.png)

## Bluetooth / USB

### Bluetooth Connections

Four connected devices (more capable, just only setup four). With a connection profile selected, the connection can be cleared if there is an issue.

- Select device 1-4 `Adjust+A|S|D|F`
- Clear connection `Adjust+Esc`
  - After device is selected

### Data Output Selection

Data output control. [ZMK documentation](https://zmk.dev/docs/keymaps/behaviors/outputs) states when USB is connected that keypress data is sent via USB. If USB connection is a power source only for charging, then set output to BLE.

- BLE output `Adjust+E`
- USB output `Adjust+R`

## Underglow Control

Each half is configured for 27 RGB LEDs (1-6 underglow, 7-27 per-key). [ZMK documenatation](https://zmk.dev/docs/keymaps/behaviors/power) indicates that external power via VCC can be cut off from the LEDs to save battery power, and that this is saved to flash storage and will persist restarts and firmware flashes.

>`UGCTL` = `LOWER`+`NAV`

- External Power Toggle `UGCTL+Y`
- UG Toggle `UGCTL+U`
- Cycle Effects `UGCTL+I`
- Solid Cyan `UGCTL+O`
- Hue: `UGCTL`+`J` increase, `M` decrease
- Saturation: `UGCTL`+`K` increase, `,` decrease
- Brightness: `UGCTL`+`L` increase, `.` decresea
- Speed: `UGCTL`+`;` increase, `/` decrease

> Effects: Solid, Breathe, Spectrum, Swirl.

## Layout

### QWERTY

JSON layout file [here](assets/corne_layout.json).

![Layout image.](assets/corne_layout.png)
> Generated using [Keyboard-Layout-Editor.com](https://www.keyboard-layout-editor.com).

### COLEMAK

JSON layout file [here](assets/corne_layout_COLEMAK.json).

![Layout image.](assets/corne_layout_COLEMAK.png)
> Generated using [Keyboard-Layout-Editor.com](https://www.keyboard-layout-editor.com).

# Alejandro's Corne ZMK config

One keymap, two keyboards:

| Keyboard    | Keymap file                   |
|-------------|-------------------------------|
| Typeractive | `config/corne.keymap`         |
| Eyelash     | `config/eyelash_corne.keymap` |

Edit keys in `config/corne_shared.dtsi`. Both keyboards use it.

## Flashing

Every push builds firmware in GitHub Actions. Download the zip from the run:

- `Typeractive-left` / `Typeractive-right`
- `Eyelash-left` / `Eyelash-right`
- `settings_reset`: clears Bluetooth pairings (flash to each half)

## Keymap

![Keymap](keymap-drawer/corne.svg)

Drawn automatically on every push. Based on
[markstos' Corne layout](https://mark.stosberg.com/markstos-corne-3x5-1-keyboard-layout/).

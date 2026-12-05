# Notes for Claude

## Setup
- Two Cornes, one shared keymap (`config/corne_shared.dtsi`):
  - Typeractive = HOME keyboard, classic 42-key (nice!nano v2 + nice!view): `config/corne.keymap`, `config/corne.conf`
  - Eyelash = WORK keyboard (Mac), joystick + knob unused: `config/eyelash_corne.keymap`, `config/eyelash_corne.conf`;
    board module pinned to commit a7d93082 (newer upstream needs forked ZMK)
- The user wants both to feel identical; when in doubt, copy the Eyelash settings.
- Layout: markstos-based, tuned for Windows + Mac. `main` is the live layout.
  - `markstos-stock` = history of the markstos port (kept, no longer worked on)
  - `original-layout` = the pre-markstos layout
- Mac: System Settings > Keyboard > Modifier Keys swaps Control <-> Command for the Corne,
  so firmware is written Windows-style (Ctrl). Mac-specific bindings must account for the swap.
- User: Windows at home, Mac at work, uses nvim (avoid combos that break nvim, e.g. D+F broke `df`).

## Workflow
- Use jj, not git. Run `jj git fetch` first: the Draw workflow pushes `[Draw]` commits.
- No history-rewriting pushes (blocked). Merge, don't rebase.
- Every push builds firmware in GitHub Actions; the user flashes left + right for each keyboard.
- Always show the exact diff and wait for an explicit "go" before editing or pushing.

## Decisions & lessons
- Thumb hold-taps (Backspace/RAISE, Tab/LOWER, Enter/GUI, Esc/Ctrl) send the tap on release,
  so a quick tap lags slightly. Plain keys are the only zero-lag option.
- `require-prior-idle-ms` was tried and REVERTED (2026-12): fast typing into a layer gave the
  tap instead (Tab + `o` instead of `(`). User prefers the plain markstos timing, as on the work
  keyboard. Don't add it to layer thumbs again.
- Kept `quick-tap-ms = 150` on thumb_lt only (Backspace, Tab): tap then hold = repeat.
  Not on thumb_mt (Enter/GUI, Esc/Ctrl), so Esc then Ctrl in nvim stays reliable.
- Both keyboards use debounce press 2 ms / release 12 ms (the Eyelash's original values).
- Keys felt fast on Windows but laggy on the Mac. Suspect Mac Bluetooth (slower connection
  interval); test over USB before changing BLE connection settings. Also check macOS Slow Keys.
- `CONFIG_ZMK_BLE_EXPERIMENTAL_FEATURES=y` is on to fix Mac reconnects (it also turns off 2M PHY).
- The old config (`../corne_eyelash` repo, `markstos` branch) had the same hold-tap Backspace.
  It is retired; don't edit it.

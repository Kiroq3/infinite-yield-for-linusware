# Infinite Yield 6.5: linusware fix

A modified copy of **Infinite Yield FE 6.5** that makes its interface usable on the **linusware** external executor.

On this executor, GUI objects do not deliver their events (`MouseButton1Click`, `MouseEnter`, text changes), so the original script draws its interface but does not react to input. This version handles input through `UserInputService` instead.

## Features

| Feature | How it works | Status |
|---|---|---|
| Button clicks | Own hit test under the cursor | Working |
| Menu opening on hover | Cursor position polling | Working |
| Keybinds, including toggles | Fallback for reading typed text | Working |
| Command search | Built from key presses | Not yet tested |
| Running commands with Enter | Built from key presses | Not yet tested |

## Usage

1. Join a game.
2. Run `iy_clickfix.lua` in linusware.
3. Calibrate the cursor (see below).

## Calibration

The mouse position reported to the script is offset from the on-screen interface, so it has to be calibrated.

1. Hover over the **gear icon** on the Infinite Yield bar (bottom right).
2. Press **F8**, **Right Ctrl**, **Home** or **`**.
3. A `Click calibration` notification confirms it.

Calibrate again after restarting the script, after moving or resizing the game window, or when clicks start missing.

## Commands

Click the command bar, type the command by hand (for example `fly`) and press **Enter**.

## Keybinds

1. Open the gear, then **Keybinds**, then **Add**.
2. Click **Click to bind** and press a key.
3. For an on/off bind, enable **Create Toggle**.
4. Type the command (for example `cfly`, and `uncfly` in the second field).
5. Press **Add**.

## Known limitations

- Window dragging and button hover highlights may not work.
- Typed text is collected from key presses: use Latin letters, digits, space, `.`, `-`, `_` and Backspace.
- Pasting and editing in the middle of a line are not supported.
- Tab autocomplete may not work.

## Troubleshooting

Open the executor console and look for lines starting with `[IY shim]`, `[IY keybind]` or `[IY search]`.

To hide the `[IY shim]` messages, set `DEBUG = false` at the top of the `CLICK FALLBACK SHIM` block.

## Credits

Infinite Yield is created by [Edge and contributors](https://github.com/EdgeIY/infiniteyield). This repository only adds compatibility changes.

## Disclaimer

Using script executors breaks the Roblox Terms of Use and can get your account banned. Use at your own risk.

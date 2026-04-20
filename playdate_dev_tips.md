# Playdate Developer Tips & Tricks

## Key Links
- SDK download & overview: https://play.date/dev
- Full API reference: https://sdk.play.date
- Changelog: https://sdk.play.date/changelog/
- Dev forum: https://devforum.play.date
- Bug reports: https://devforum.play.date/c/bugs/47

## Hardware Specs
| Feature | Detail |
|---|---|
| Display | 400x240 monochrome LCD |
| Refresh rate | 30 fps default, 50 fps max |
| RAM | 16MB (shared: code, images, runtime) |
| Storage | 4GB |
| Input | D-pad, A/B buttons, crank, accelerometer, microphone |

## SDK & Tools
- **Current SDK**: 3.0.5 (macOS / Windows / Linux)
- **Languages**: Lua (primary) or C (performance-critical code)
- **Pulp**: Web-based no-code/low-code game editor — good for prototyping
- **Playdate Mirror**: Desktop app for screen mirroring and video capture
- **pdc**: Playdate Compiler — set `PLAYDATE_SDK_PATH` env var for CLI use
- **Nova** (macOS): IDE extension with syntax highlighting and one-key compile

## Project Structure
```
my_game/
  main.lua       ← required entry point
  images/
  sounds/
  *.lua
```
All assets and scripts live in a single project directory. Output is a `.pdx` bundle.

## Game Loop
```lua
function playdate.update()
    -- called before every frame draw
    -- handle input, update logic, manage sprites here
end
```

## Input Handling

### Buttons
```lua
-- Polling
playdate.buttonIsPressed(playdate.kButtonA)

-- One-frame events
playdate.buttonJustPressed(playdate.kButtonA)
playdate.buttonJustReleased(playdate.kButtonA)

-- Callbacks
function playdate.AButtonDown() end
function playdate.AButtonUp() end
```

### Crank
```lua
-- Smooth/continuous input
local delta = playdate.getCrankChange()

-- Discrete steps
local ticks = playdate.getCrankTicks(n)  -- n = steps per revolution
```

## Performance Tips
- Alias frequently-used namespaces at file top to avoid repeated table lookups:
  ```lua
  local gfx = playdate.graphics
  local pd  = playdate
  ```
- Use `<const>` for constants — minor but free speed gain.
- **Audio is the biggest file size culprit** — compress aggressively or use the synth API instead of samples.
- Target game bundle size: 20–40MB (synthesized-audio games can be far smaller).
- Display is monochrome — design graphics for 1-bit rendering from the start.
- Simulator runs considerably faster than real hardware — **test on device regularly**.

## State & Save Data
```lua
-- Save on exit/sleep
function playdate.gameWillTerminate() saveState() end
function playdate.deviceWillSleep()   saveState() end

-- Simple save (Lua table → JSON)
playdate.datastore.write(myTable)
local data = playdate.datastore.read()
```

## Debugging
```lua
print("message")         -- white in simulator, blue from device
playdate.drawFPS(0, 0)   -- overlay current FPS on screen
playdate.restart()       -- test restart logic
```

## Accessibility
```lua
-- Respect system preferences
playdate.getReduceFlashing()   -- avoid rapid flashing
playdate.getFlipped()          -- screen orientation
```

## Localization
Add `en.strings` and `jp.strings` to your source root for English/Japanese support.

## Uploading to Device
1. Connect Playdate via USB and unlock it.
2. In the Simulator: **Device → Upload Game to Device**.

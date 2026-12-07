# Friday Night Funkin' Never '2' Engine — Lua Scripting API

Documentation for Lua scripters (menus, UI, effects, `GameStage`).  
Most helper functions (`doTween*`, `runTimer`, `after`, `every`, `lerp`, `getProperty`, `setProperty`, `updateEngine`) are available globally once `script/lua/main.lua` is loaded.

> **Important:** To keep tweens and timers running, always call `updateEngine(elapsed)` inside `onUpdate(elapsed)`.

---

## Table of Contents
1. [Script Templates (JSON Scene vs GameStage)](#1-script-templates-json-scene-vs-gamestage)
2. [Callbacks / Functions (Scene Events)](#2-callbacks--functions-scene-events)
3. [Object Properties (`Property`)](#3-object-properties-property)
4. [Tweens](#4-tweens)
5. [Timers & Delays](#5-timers--delays)
6. [Math Helpers](#6-math-helpers)
7. [Sprites, Animations & Audio](#7-sprites-animations--audio)

---

## 1. Script Templates (JSON Scene vs GameStage)

### A. JSON-based Scene Template (Menus / UI)
Use this template when your scene loads its objects from a `.json` file (e.g., `ModesMenu.json`, `PresentMenu.json`).  
**Do not use this in `GameStage`** — characters, notes, and stage objects are spawned separately by the gameplay system.

```lua
if package and package.path then
    package.path = "script/?.lua;script/modules/?.lua;" .. package.path
end

local sceneConfigLoader = require("modules.scene_config")

local CONFIG_PATH = "script/ModesMenu.json"
local configuredObjects = {}
local objectsById = {}

function onCreate()
    local sceneConfig = sceneConfigLoader.load(CONFIG_PATH)
    if sceneConfig then
        configuredObjects, objectsById = sceneConfigLoader.spawnObjects(sceneConfig)
    end
end

function preload_complete()
    if #configuredObjects > 0 then
        sceneConfigLoader.showAndPlayAll(configuredObjects)
    end
end

function onUpdate(elapsed)
    updateEngine(elapsed)
end
```

### B. `GameStage` / Standalone Script Template
Use this in `GameStage` or lightweight effect scripts where you don't load a scene via `scene_config`:

```lua
function onCreate()
    -- Spawn custom sprites / initial setup
end

function onUpdate(elapsed)
    updateEngine(elapsed)
end
```

---

## 2. Callbacks / Functions (Scene Events)

Functions automatically called by the engine in your Lua script.

### Core Callbacks (Available in Engine)

| Function | When it runs |
| --- | --- |
| `onCreate()` | Once, when the scene / script starts. |
| `preload_complete()` | After assets finish preloading (ideal for showing objects and starting intro tweens). |
| `onUpdate(elapsed)` | Every frame. `elapsed` is the time since the last frame in seconds (delta time). |

### Planned / Proposed `GameStage` Callbacks (To Be Implemented in Engine)

| Function | Intended Use |
| --- | --- |
| `onCreatePost()` | Right after characters, strums, and HUD are created in `GameStage` (safe for modifying HUD elements). |
| `onDestroy()` | When leaving or closing the scene (cleanup for custom resources). |
| `onSongStart()` | When the song / first note begins. |
| `onSongEnd()` | When the song finishes (before transitioning to results). |
| `onBeatHit(curBeat)` | On every beat of the song (e.g. for `doTweenScale` / HUD bop). |
| `onStepHit(curStep)` | On every step (1/4 beat — for fast rhythmic effects). |
| `onPause()` / `onResume()` | When the game is paused or resumed. |
| `goodNoteHit(id, direction, noteType, isSustain)` | When the player hits a note. |
| `noteMiss(id, direction, noteType, isSustain)` | When the player misses a note. |
| `onKeyPress(key)` / `onKeyRelease(key)` | Keyboard input handling in menus or minigames. |

---

## 3. Object Properties (`Property`)

| Function | Description |
| --- | --- |
| `getProperty(id, propPath)` | Gets the current value of an object's property. |
| `setProperty(id, propPath, value)` | Sets an object's property value. |
| `addProperty(id, propPath, delta)` | Adds `delta` to a numeric property. |
| `subProperty(id, propPath, delta)` | Subtracts `delta` from a numeric property. |

**Supported `propPath` values:**
- `"x"`, `"y"` — position
- `"scale.x"`, `"scale.y"`, `"scale"` — scale
- `"angle"` — rotation (in degrees)
- `"alpha"` — opacity (`0` – `255`)
- `"visible"` — visibility (`true` / `false`)
- `"z_order"`, `"layer"`, `"follow_frame"` — draw order, layer, camera follow
- `"currentAnim"`, `"frames"`, `"frames.<animName>"` — read-only animation info
- `"effects.parameters.<paramName>"` — shader parameters (e.g. `"effects.parameters.intensity"`)

```lua
setProperty("story_mode", "x", 900)
addProperty("story_mode", "angle", 15)
local curAlpha = getProperty("story_mode", "alpha")
```

---

## 4. Tweens

Smoothly animate object properties over time.

### Creating Tweens

| Function | Description |
| --- | --- |
| `doTween(tag, id, propPath, targetVal, duration, easeName, onComplete)` | Tweens any numeric property (including shader parameters). |
| `doTweenX(tag, id, targetX, duration, easeName, onComplete)` | Tweens the X position. |
| `doTweenY(tag, id, targetY, duration, easeName, onComplete)` | Tweens the Y position. |
| `doTweenAlpha(tag, id, targetAlpha, duration, easeName, onComplete)` | Tweens opacity (`0` – `255`). |
| `doTweenAngle(tag, id, targetAngle, duration, easeName, onComplete)` | Tweens rotation angle. |
| `doTweenScale(tag, id, targetX, targetY, duration, easeName, onComplete)` | Tweens `scale.x` and `scale.y`. If `targetY` is omitted, `targetX` is used for both axes. |

**Parameters:**
- `tag` (`string | nil`) — tween identifier (`nil` auto-generates a tag; reusing a tag replaces the previous tween).
- `id` (`string`) — target object ID.
- `duration` (`number`) — duration in seconds (`<= 0` applies immediately).
- `easeName` (`string | function | nil`) — easing name or custom function `function(t) return ... end` (defaults to `"linear"`).
- `onComplete` (`function | nil`) — callback when finished: `function(tag) ... end`.

### Controlling Tweens

| Function | Description |
| --- | --- |
| `cancelTween(tag)` | Cancels and removes the tween with the given tag. |
| `cancelTweensOf(id)` | Cancels all active tweens targeting `id`. |
| `pauseTween(tag)` | Pauses a tween. |
| `resumeTween(tag)` | Resumes a paused tween. |

### Available Easings
`linear` · `quadIn` · `quadOut` · `quadInOut` · `cubicIn` · `cubicOut` · `cubicInOut` · `sineIn` · `sineOut` · `sineInOut` · `expoIn` · `expoOut` · `expoInOut` · `backIn` · `backOut` · `backInOut` · `elasticOut` · `bounceOut`

```lua
-- Slide in with overshoot + chained scale pop
doTweenX("logo_in", "logo", 640, 0.6, "backOut", function()
    doTweenScale("logo_pop", "logo", 1.15, 0.15, "quadOut")
end)

-- Separate X and Y scaling
doTweenScale("stretch", "logo", 1.3, 0.8, 0.25, "elasticOut")

-- Tweening a shader parameter
doTween("glitch_fade", "bg", "effects.parameters.intensity", 0.0, 0.5, "sineOut")
```

---

## 5. Timers & Delays

| Function | Description |
| --- | --- |
| `runTimer(tag, duration, loops, callback)` | Starts a timer. `loops = 1` (default) runs once; `loops = 0` loops infinitely. Callback receives `(loopsLeft, tag)`. |
| `after(delay, callback)` | One-shot delay in seconds (returns the generated `tag`). |
| `every(interval, callback)` | Infinite loop every `interval` seconds (returns the generated `tag`). |
| `cancelTimer(tag)` | Stops and removes a timer. |
| `pauseTimer(tag)` | Pauses a timer. |
| `resumeTimer(tag)` | Resumes a paused timer. |

```lua
after(0.5, function()
    showSprite("press_enter")
end)

local loopTag = every(0.2, function()
    addProperty("spinner", "angle", 15)
end)

after(2.0, function()
    cancelTimer(loopTag)
end)
```

---

## 6. Math Helpers

| Function | Description |
| --- | --- |
| `lerp(a, b, tOrSpeed, elapsed)` | With 3 args: standard linear interpolation (`t` in `0..1`). With 4 args (`elapsed`): FPS-independent smoothing (`1 - math.exp(-speed * elapsed)`). |
| `clamp(val, minVal, maxVal)` | Clamps `val` between `minVal` and `maxVal`. |
| `remap(val, inMin, inMax, outMin, outMax)` | Maps a value from one range to another. |
| `round(val, decimals)` | Rounds to `decimals` decimal places (default `0`). |
| `approach(current, target, maxDelta)` | Moves `current` toward `target` by at most `maxDelta`. |
| `wave(time, speed, minVal, maxVal)` | Smooth sine wave oscillating between `minVal` and `maxVal`. |

```lua
function onUpdate(elapsed)
    updateEngine(elapsed)

    -- FPS-independent smooth cursor follow
    local curY = getProperty("cursor", "y") or 0
    setProperty("cursor", "y", lerp(curY, targetY, 12, elapsed))
end
```

---

## 7. Sprites, Animations & Audio

| Function | Description |
| --- | --- |
| `makeSprite(id, path, x, y)` | Creates a static sprite. |
| `makeAnimSprite(id, path, x, y)` | Creates an animated sprite. |
| `addSprite(id, visible, inFront, zOrder)` | Adds the sprite to the scene. |
| `destroySprite(id)` | Destroys the sprite. |
| `showSprite(id)` / `hideSprite(id)` | Shows / hides the sprite. |
| `playAnim(id, animName)` | Plays an animation by name. |
| `getSprite.currentAnim(id)` | Returns the name of the currently playing animation. |
| `getSprite.Frames(id, animName)` | Returns the frame count for an animation (`animName` is optional). |
| `playSound(path)` | Plays a sound from the given file path. |
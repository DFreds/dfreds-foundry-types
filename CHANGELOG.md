# Changelog

Each version matches the Foundry VTT version its types describe. See the README
for how the numbering works.

## 14.370.0

Synced from pf2e `v14-dev` at commit `2a509c19664`, moving to Foundry 14.370.

- pf2e now types `TokenDocument#overrides`, so `0014` only adds the `clone`
  overloads and `addSource`.
- `Hooks` was missing `onError`, and callbacks for hooks without their own types
  could not declare parameter types. (`0018`)
- The `levels` set on placeable documents was typed to hold `null`, which
  Foundry never stores. (`0019`)
- `Drawing` was missing `interface`. (`0020`)
- `Note` was missing `author`. (`0021`)
- `NoteDocument`, `DrawingDocument` and `AmbientSoundDocument` were missing
  their static methods, such as `create`. (`0022`)
- `Scene.metadata` was missing `defaultLevelId`. (`0023`)
- The base `Document` metadata was missing `labelPlural`. (`0024`)
- The prepared `ActiveEffect#duration` typed `remaining` as a string. It is a
  number. `secondsRemaining` was missing. (`0025`)
- `Game#togglePause` took the old `push` boolean instead of the options object,
  and returned nothing instead of the new paused state. (`0026`)
- `render` on Handlebars applications did not accept `parts`. (`0027`)
- `Token#effects` was missing `bg` and `overlay`. (`0028`)
- `CombatTracker#_formatEffectsTooltip` did not accept effects with no image.
  (`0029`)
- `Semaphore#add` did not accept callbacks with typed arguments, and did not
  return the callback's result. (`0030`)
- `ApplicationV2` was missing the static `waitForImages`. (`0031`)
- The global `getDocumentClass` was missing. (`0032`)

## 14.369.1

Synced from pf2e `v14-dev` at commit `d1412e4ff05`.

## 14.369.0

Synced from pf2e `v14-dev` at commit `3d99a25c991`, moving to Foundry 14.369.

- pf2e now types `BasePlaceableHUD#activePalette`, so `0001` only adds
  `togglePalette`.
- pf2e rewrote the `ActiveEffect` types. `EffectChangeData` now follows
  Foundry's own definition, where `key` is optional. `0011` now only types
  `ActiveEffect#system`, where `key` is required.
- pf2e now types `Canvas#level`, so `0015` only adds `Level#elevation.base`. It
  is renamed to `0015-level-elevation-base.patch`.

## 14.366.1

Synced from pf2e `v14-dev` at commit `64c0e3ae6b8`.

- `Tile`, `Note`, `AmbientSound`, `AmbientLight`, `Drawing` and `Wall` were
  missing `levels`. (`0003`-`0006`, `0016`)
- `Note` and `Drawing` were missing `elevation`. (`0003`, `0016`)

## 14.366.0

Synced from pf2e `v14-dev` at commit `54e70a5288c`, moving to Foundry 14.366.

- `Canvas` was missing `level`, and `Level#elevation` was missing `base`. (`0015`)

## 14.365.2

- `ActiveEffect#system` was untyped, so `system.changes` could not be read.
  (`0011`)
- A window header control was missing `onClick` and allowed only a boolean for
  `visible`. (`0013`)
- `DocumentCloneContext` was missing `addSource`. (`0014`)

## 14.365.1

- `BasePlaceableHUD` was missing `activePalette` and `togglePalette`. (`0001`)
- `Sidebar.TABS` was declared on instances rather than statically, and
  `SidebarTabDescriptor` was missing `documentName` and `gmOnly` and required
  `tooltip` and `icon`. (`0002`)
- `DrawingDocument` was missing `name`. (`0003`)
- `AmbientLightDocument` was missing `name`. (`0004`)
- `AmbientSoundDocument` was missing `name`, `elevation` and `effects`. (`0005`)
- `TileDocument` was missing `name` and `elevation`, and its `occlusion`
  described `mode` and `radius` instead of `modes`. (`0006`)
- `LightData` was missing `negative` and `priority`. (`0007`)
- `CONFIG.Canvas` was missing `darknessAnimations`, `CONFIG` was missing
  `soundEffects`, and `CONFIG.Folder` was missing `sidebarIcon`. (`0008`)
- `SceneControls#controls` allowed `undefined` values instead of
  `Record<string, SceneControl>`. (`0009`)
- `Token#_drawOverlay` took `number | null` for its tint rather than `Color`.
  (`0010`)
- An effect change was missing `key`. (`0011`)

## 14.365.0

First release. Synced from pf2e `v14-dev` at commit `d895642a67c`.

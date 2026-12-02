# Supplies-room hover chain and HGBB tooltip (1.163)

[All findings](../README.md) · [Engine index](README.md) · [GUI shell initializer frame](gui-shell-initializer-frame.md) · [Native GUI cookbook](../../../hf_graphics/native-gui.md) · [Images and sprites](../../../hf_graphics/images-and-sprites.md)

Why a custom supplies-room item can be visible and clickable yet never hover, and how the HGBB shop offer was rebuilt so the native hover pass shows its tooltip. Steam 1.163, image base `0x140000000`.

Status: addresses and branch targets re-checked read-only in Ghidra on `Highfleet.exe.unpacked.exe v1.163` on 2026-12-02. The HGBB layout, icon resource and clone recipe were read from the local `highfleet-allies` CCU v0.2.35 source and media. The in-game observations (black atlas icon, correct `Tex_Extra` icon) are reported from the CCU test builds, not re-run for this note. Tags: legend in [`../../README.md`](../../README.md).

## The native hover chain

| Stage | Address | What it does |
|---|---|---|
| Mouse move | `Input_HandleMouseMove` `0x140187260`, call site `0x140187377` | feeds the current cursor into the hover refresh |
| Hover refresh | `Scene_UpdateHoveredNode` `0x14018d8c0` | converts the cursor position, runs the pick query and updates the global hover links |
| Spatial pick | `Scene_PickNodeAtScreenPoint` `0x14021b240` | walks the pick cells at `0x143a531c0` / `0x143faa4c0`, calls the candidate's pick virtual |
| Cell rebuild | `GuiMapMap_RegisterHudMarkers` `0x14015de50` | rebuilds the cells and registers only elements with `focusable` (`+0xa38`) != 0 |
| Body test | `Body_PickAtPoint` `0x14002de30` | state `+0x48` through vtable `+0x78`; skips the held node `+0x9e1`; requires `helpIndex` `+0xa34` when asked and a positive radius `+0x20c`; tests the rect at `+0x218`/`+0x21c` |

`Body_PickAtPoint` converts the cursor into room space only when the body is **not** a GUI element and **not** scalable:

```text
point *= ZOOM_LEVEL * (1 / 7) / z(+0x90c)    when gui (+0x91c) == 0 and scalable (+0x91d) == 0
```

That conversion is the reason a room item with `gui = 1` can be visible but unhoverable: its screen-pixel cursor is compared against room-space extents.

### Enter and leave

* **Enter:** `Gui_OnHoverEnter` `0x14012da30` calls `mainMap` `0x140140630`. The branch at `0x1401432a0` compares the hovered identifier with `"SUPPLIES_AMMO"` (string at `0x1403641a8`). On a match it walks the element's child DLL at `element+0x100` (each child at `node+0x10`) and writes `1.0f` to every child's opacity `+0x8f8`.
* **Leave:** `Gui_DrawMiscLabelsIntelBadges` `0x14012dad0` (slot `+0x128`) calls `miscLabelsIntelBadges` `0x1401436c0`. The branch at `0x140145f69` repeats the same `SUPPLIES_AMMO` test and child walk, writing `0.0f` to the same `+0x8f8` fields.

The native ammo shelf uses that pair to keep its `SUPPLIES_AMMO_ICON` child invisible until the shelf item is hovered. The tooltip is a child, not a separate world pick.

## Why a manually built room item never hovered

The CCU `add_shop_element` path initially set `Body.gui = 1` on the offer. `Body_PickAtPoint` then compared screen pixels with the element's room-space extents, so the pick never matched. The tooltip child also started at opacity `1.0`, so the hover-enter write of `1.0f` was a no-op and there was no visible change.

The fix is two field values:

* clear `Body.gui = 0` on the room parent, so `Body_PickAtPoint` converts the cursor into room space;
* start the tooltip child at `opacity = 0.0`, so hover-enter can raise it and leave can lower it.

`focusable` must also be non-zero for the item to enter the pick cells at all. The native registration at `0x14015de50` checks `+0xa38` before adding an element.

## `SetBackground_`, `DrawScaledShape` and pick geometry

`SetBackground_` `0x14001be50` does **not** size or position anything. It creates a `0x1a8` sprite, sets its name, and appends it to the body's sprite vector at `+0x8c0`. The pick and draw geometry must be built separately.

The mesh path is:

```text
SetBackground_ 0x14001be50          creates and appends the sprite
DrawScaledShape 0x140052070         width/height -> handleBodyMesh_
handleBodyMesh_ 0x14001c300         builds the polygon mesh and calls vtable +0x1f8
Body_ComputeMeshBounds 0x140054720  writes the bounds used by draw and pick
```

`Body_ComputeMeshBounds` sets:

* `+0x218` / `+0x21c` - full width / height;
* `+0x210` / `+0x214` - centre;
* `+0x20c` - half-diagonal radius.

Without that step the radius at `+0x20c` stays zero, `Body_PickAtPoint` rejects the body, and the sprite draws at the origin.

Sprite fields involved:

| Field | Meaning |
|---|---|
| `+0x58` / `+0x5c` | sprite position |
| `+0x68` / `+0x6c` | sprite scale |
| `+0x64` | z / parallax |
| `+0x188` / `+0x18c` | animation's natural pixel size |

The pick rect identity for a non-GUI, non-scalable room body is:

```text
mesh_units * 7 * z = pixels
```

The native 1.8x art matches that relation. If the art looks the wrong size but picks correctly, check the sprite scale before changing the mesh.

## Custom icon texture

The 4096 `Midground7` atlas route produced a **black square** for the custom HGBB icon. The same art as a plain **64 x 64 PNG** in `Media/Tex_Extra` rendered correctly. `Media/Tex_Extra` is the plain 2D texture folder, not the `Media/Tex` 4096 atlas scan, and `Extra.res` is already included from `media.res` line 1. Append the blocks there:

```text
Texture HGBB_TEX
{
 filename = Media/Tex_Extra/HGBB_ICON.png
 resgroup = 0
}

Animation HGBB_ICON
{
 texture = HGBB_TEX
 rect = 1,1,53,54
 hotspot = 26,27
 zorder = 0.000000
 resgroup = 0
 frames = 1
}
```

The 64 x 64 animation is drawn at its texture size, so scale it by `53 / 64 * 1.4` to match a native 53 px icon. The control box stays at `10.6 x 10.8` room units (`53/7 * 1.4` by `54/7 * 1.4`).

## Tooltip clone

`ISerializable::Serialize` `0x140190820` clones a native `SUPPLIES_AMMO_ICON` child. The clone preserves the native translucent mesh box, font and text grid, which is more reliable than recreating them by hand.

The CCU v0.2.35 sequence is:

1. allocate a GUI and `Serialize` the native `SUPPLIES_AMMO_ICON` into it;
2. attach the clone to the custom `SUPPLIES_HGBB` parent;
3. set its identifier, font, position and `stage`;
4. start its opacity at `0.0`;
5. call `Gui_LayoutText` `0x1401636d0` to rebuild the plain HGBB text grid.

The native child mesh uses `meshRender = 1` and `meshColor = 0x77000000`. The custom parent itself uses the `HGBB_ICON` background sprite; the clone supplies the tooltip box and text.

## Diagnostic lessons

* **A custom animation renders black while the native one works.** Isolate texture/resource failure from transform failure by swapping only the animation's `texture` and `rect` while keeping the same sprite and control. If the native texture draws, the problem is the resource/atlas path, not the transform.
* **No hover and the sprite at the origin have the same root cause.** Both point at missing mesh bounds: `+0x20c` stays zero for the pick, and `+0x210..+0x21c` stay zero for the draw. Run `DrawScaledShape` after `SetBackground_`, then verify `+0x20c`, `+0x218` and `+0x21c`.
* **A visible item that never reacts to the cursor.** Check `gui` and `scalable` first; a room item with `gui = 1` is tested in screen space, not room space.

Local source: [`highfleet-allies/ccu/src/hgbb_shop.rs`](../../../../highfleet-allies/ccu/src/hgbb_shop.rs). The initializer and direct-field context is in the [GUI shell initializer frame](gui-shell-initializer-frame.md).

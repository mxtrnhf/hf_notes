# Supplies-room hover chain and HGBB tooltip (1.163)

[All findings](../README.md) · [Engine index](README.md) · [GUI shell initializer frame](gui-shell-initializer-frame.md) · [Native GUI cookbook](../../../hf_graphics/native-gui.md) · [Images and sprites](../../../hf_graphics/images-and-sprites.md)

Why a custom supplies-room item can be visible and clickable yet never hover, and how the HGBB shop offer was rebuilt so the native hover pass shows its tooltip. Steam 1.163, image base `0x140000000`.

Status: hover addresses re-checked read-only in Ghidra 1.163 on 2026-12-02; a later static review corrected the tooltip construction and text-rendering claims. The v0.2.55 CCU source and media were read locally. **None of the tooltip geometry has been confirmed in game yet, and whether the sprite draw applies `z` is still open.** Tags: legend in [`../../README.md`](../../README.md).

> **Corrections in this revision.** Earlier text said `ISerializable::Serialize` cloned a native `SUPPLIES_AMMO_ICON` child. That is wrong: `Serialize` is the save-stream writer and returns immediately when the serializable gate at `+0x40` is clear. The native tooltip is a plain GUI built by the shell initializer at `0x1401cc56c`; v0.2.55 builds a manual `140 x 85` quad instead. The affected sections below carry inline **Correction** notes.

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

### Native shelf icon geometry

The native ammo parent sets the sprite scale and `z` (`+0x90c`) both to the panel scale: **1.8 for shells**, **1.4 for rockets**. It sets the sprite rect to animation pixels / 7, and the position to screen pixels / 7 * scale + anchor.

`Body_PickAtPoint` divides by `z`, so the scale/`z` choice does not change the pick rect. Whether the sprite draw also applies `z` is **unverified**.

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

## Native `SUPPLIES_AMMO_ICON` construction

> **Correction:** this is not a clone. `ISerializable::Serialize` `0x140190820` is the generic save-stream writer. At `0x14019082a` it does `CMP byte [RCX+0x40],0`; when the gate is clear it returns `1` at `0x140190836` without touching the destination. It cannot copy a GUI, and a clone attempt built this way silently produces nothing.

The native `SUPPLIES_AMMO_ICON` child is a plain GUI built by the shell initializer (vtable `+0x2c0`) at `0x1401cc56c`:

* position `(0,0)`;
* width `140.0` (constant `0x14035486c`) and height `85.0` (constant `0x140372380`);
* `meshRender = 1` (`+0x8ec`);
* `meshColor = 0x77000000` (`+0x8f0`);
* `opacity = 0.0` (`+0x8f8`);
* font `flash_large`;
* `focusable = 0`.

`Body_DrawMeshPolygon` `0x14004d8e0` draws the `140 x 85` quad at scale `1.0`. Its alpha is `0x77 / 255` times the effective opacity at `+0x98c`.

## Rich-text tooltip grid

> **Correction:** earlier text described the tooltip as a separate sprite plus a label. The text is one rich-text grid, and the icon is an inline animation cell inside it.

`Gui_BuildBuyAmmoPanel` builds the tooltip text as one four-line rich-text grid, not a sprite plus a label:

```text
{font=flash_large}{color=4293514025}{align=2}<display_name2>@00<milimeterage>@5 {animation=<sign_ammo>} @ <rightPadInteger(count)>
```

The final count field ends with a trailing space (constant `0x140352a18`). The pieces are:

* prefix `{font=flash_large}{color=4293514025}{align=2}` (constant `0x14036cb78`);
* ammo `display_name2` (`Ammo+0x48`);
* `@00` (constant `0x140355bd8`);
* ammo `milimeterage` (`Ammo+0x68`);
* `@5 {animation=` (constant `0x14036cb68`);
* ammo `sign_ammo` name (`Ammo+0xa8`);
* `} @ ` (immediate `0x2040207d`) plus `rightPadInteger(count)` `0x14016c1c0` and a trailing space (constant `0x140352a18`).

Colour `4293514025` is `0xFFE9D329` (golden yellow). The `{animation=...}` part is an inline animation text cell drawn at natural size, not a separate sprite.

`Text_ProcessAtDirectives` `0x1401626e0` implements the syntax:

* `@` is a line break (branch at `0x1401628b5`); one or two following digits add that many pixels of vertical gap.
* `{key=value}` is split at `=` and dispatched through vtable `+0x2e0` (`0x140164180`). `animation` loads the media by name into the GUI vector at `+0xd28` and emits an inline cell; `font`, `color` and `align` switch the font, line colour and alignment.

### Text vertical origin

The GUI draw `0x140166420` computes:

```text
y = screen.y - rect_height(+0x21c) / 2 + (+0xdc0)    when gui == 1 and scalable == 0
```

so the text top edge is the box's top edge. `+0xdc0` is the vertical offset added after centring.

### Two independent text renderers

* The rich grid is `Gui.str` at `+0xd08`, length `+0xd18`; it is filled only by `Gui_LayoutText` `0x1401636d0`, which clears it first.
* The plain label is `Gui.text` at `+0xca8`, consumed by `Gui_RenderElementPass` `0x14014f370` (call site example `0x140154595`).

Setting both draws the label twice. Use the rich grid for the tooltip markup and leave `Gui.text` empty.

## Child position and stage

> **Correction:** earlier text treated the child position as independent of the parent. Both position and stage are relative to the parent; the native tooltip uses local `(0,0)` and relative stage `0`.

**Position is relative.** A child created at local `(0,0)` sits at the parent's anchor. Passing the parent's absolute anchor to both the parent and the child doubles the offset and pushes the child a full panel away. This was observed in game.

**Stage is relative.** `Body::Add` `0x140019ab0` stores a child's stage relative to its parent through `Body_GetInheritedStage` `0x140033b00`. The native tooltip's relative stage is `0`. The in-game draw-order consequence is **unverified**.

## Listing and name lookup

The GUI element list count is only bumped in `LoadAllGuiElementsIntoGlobal` (`0x140224ba3` and `0x140224c08`). Same-frame siblings may therefore not be listed yet while `supplyRoom` is still building the room. That is why a scan for a native `SUPPLIES_AMMO_ICON` during the shop build seam finds nothing.

`FindGuiElement` `0x1401a9170` returns the first element with a given name, and every native ammo tooltip is named `SUPPLIES_AMMO_ICON`, so a filtered name lookup can return a native child. The reliable route is the parent's child list: `Node.children` is a `SentinelList` at `+0x100` (head at `+0x100`, list node `next` at `+0`, stored child at `+0x10`); a sentinel head means an empty list.

## Current v0.2.55 shape

The mod now draws a manual `140 x 85` quad (`20 x 12.14` room units) with `meshRender = 1`, `meshColor = 0x77000000` and `opacity = 0.0`. It lays out the native markup including `@5 {animation=HGBB_ICON} @ ` so the icon is a text cell, not a separate sprite.

The geometry is still **not confirmed in game**. The sprite-draw `z` question remains open.

## Diagnostic lessons

* **A custom animation renders black while the native one works.** Isolate texture/resource failure from transform failure by swapping only the animation's `texture` and `rect` while keeping the same sprite and control. If the native texture draws, the problem is the resource/atlas path, not the transform.
* **No hover and the sprite at the origin have the same root cause.** Both point at missing mesh bounds: `+0x20c` stays zero for the pick, and `+0x210..+0x21c` stay zero for the draw. Run `DrawScaledShape` after `SetBackground_`, then verify `+0x20c`, `+0x218` and `+0x21c`.
* **A visible item that never reacts to the cursor.** Check `gui` and `scalable` first; a room item with `gui = 1` is tested in screen space, not room space.
* **A tooltip lands a panel away.** Check whether the child position is local; do not add the parent's absolute anchor twice.
* **Duplicated or missing label.** Check both text paths: `Gui.str` (`+0xd08`) and `Gui.text` (`+0xca8`). Set only one.
* **A tooltip lookup returns the wrong child.** Use the parent's `Node.children` list at `+0x100`, not a global name lookup.

Local source: [`highfleet-allies/ccu/src/hgbb_shop.rs`](../../../../highfleet-allies/ccu/src/hgbb_shop.rs). The initializer and direct-field context is in the [GUI shell initializer frame](gui-shell-initializer-frame.md).

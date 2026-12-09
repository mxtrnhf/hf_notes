# Why a native child of `MAPMODE_FLEET` is under the panel (1.163)

Program `Highfleet.exe.unpacked.exe v1.163`, image base `0x140000000`. Study date 2026-12-09,
round 2. Read-only.

CCU v0.3.61 creates `CCU_KNOBS` as a `Gui` child of `MAPMODE_FLEET` (stage 2, two
`radio_switch_01(_sh)` sprites). The log shows it active at `(-150,-287)` under the panel,
but it is not visible. The vanilla knob children of the same panel are visible.

Status: **complete for the marker-layer mechanism, the coordinate frame and the composite
block; the last leg of the panel's own art path is still open (§5, §7).**

The short answer, for the reader in a hurry:

* The child is **not** behind the panel composite and **not** missing from any target. It is a
  live body in the tree and it does get sprite markers — **one layer lower than the vanilla
  knobs**, because `SetBackground_` writes its `index` argument into `Sprite+0x114`, that field
  is the per-sprite layer offset, and CCU passes `index = -1` while the vanilla knob builder
  passes `0`. `Body_UpdateHudMarkers` adds the offset to the body's layer, so the vanilla
  knobs land on the parent's layer and CCU's land on `parent - 1`, below the parent's own art
  in the same band. No refresh, rebuild or `Load` call is involved; the marker table is
  rebuilt every frame.
* The `MAPMODE_FLEET` block at `0x14030d9b5` is **not** the panel surface. It draws one
  **static** sprite over a 197 x 287 render target at the panel's local point `(90, -312)`
  plus the `displayShortage` text. It walks neither `+0x8c0` nor the children.

---

## What was read

| address | function / object | method | result |
|---|---|---|---|
| `0x1401e2e80`-`0x1401e3340` | `initializeFleetMapGui?` | `disassemble_bytes` | the four `MAPMODE_FLEET` backgrounds with their **`SetBackground_` index** and the initializer arguments |
| `0x1401e2ec5` | same | — | the preceding element's `+0x8d8 = 0x40`; no `+0x8d8` write for `MAPMODE_FLEET` |
| `0x1401e32f1`-`0x1401e332b` | same | — | `vtable+0x88`, `resetGuiStrings`, `+0xa38 = 0`, `+0x8f8 = 1.0`, `+0x488 = [+0x128]`, `SetLink(0x143a13e90)` |
| `0x1400495f0`-`0x14004962e` | `Body_InitDefaultFields` | `disassemble_bytes` | **`Body+0x8d8 = 2` by default** (`0x140049613`), `+0x8ec`/`+0x8f0 = 0xff000000`/`+0x8f4` |
| `0x140033b00` | `Body_GetInheritedStage` | decompile | adds `+0x8d8` over the whole master chain |
| `0x14002d7b0` | `Body_UpdateHudMarkers` | decompile (already in n3) | layer = `clamp(inherited + 4*floor + sprite+0x114, 0, 0x45)`; own sprites first, **children last** |
| `0x14001be50` | `SetBackground_` | decompile | **writes `param_2` (index) to `Sprite+0x114`** |
| `0x1402dfc60` | `Sprite_InitDefaultFields` | (n3) | fresh sprite `+0x114 = 0`, `+0x128 = 1.0` |
| `0x1402fd1a0`-`0x1402fd4da` | `Hud_MarkerRenderLayers` | decompile + disassembly | **campaign band starts at layer 6**, ends at `0x28` (exclusive); battle starts at 1 |
| `0x14030c3e1`, `0x14030cea6` | `VideoTask_RenderMapScene` | disassembly | loops `0x28..0x3b` and `0x3c..0x45` |
| `0x14030d9b5`-`0x14030da75` | same | `disassemble_bytes` | the `MAPMODE_FLEET` post-post block: one sprite + `displayShortage` |
| `0x1402e8d19`-`0x1402e8daf` | `setupVideoTask?` | `disassemble_bytes` | `RenderTarget_Create(287, 197, DXGI 28)` -> `0x14800efc8`, wrapped into the sprite `0x14800efc0` |
| `0x1400839d0` | `RenderTarget_Create` | decompile | width/height/format/usage signature confirmed |
| `0x14016cbb0` | `HGE_CreateRenderTarget` | decompile | `vtable+0x300` thunk to the above |
| `0x140171d50` | `GfxQuad_Constructor` | decompile | `(quad, texture, x, y, w, h, rect1*, rect2*)`; reads texture size at `+0x318`/`+0x320` |
| `0x140172ee0` | `Gfx_QuadSetCornerField8` | decompile | the corner `+8` write (not a Z setter) |
| `0x140162xxxx` vtable `0x140362098` | `Panel` | `read_memory` slot decode | `+0xb0 = 0x14002d7b0`, `+0x238 = 0x140167310`, `+0x248 = 0x14004d8e0`, `+0x350 = 0x14012e7e0` |
| `0x140167310` | `Panel_Draw` | decompile | caption + label + `handleAmmoInBattle_` + base draw; **no sprite walk, no child walk of its own** |
| `0x140202e30` | `Gui_CreateStdChild` | decompile | 5x5 `gui_std` child; **no stage, no sprite** |
| `0x1402c8950`-`0x1402c8a1c` | `CreateLevelSingleton` | `disassemble_bytes` | the GUI/level root at `0x147fc6f88` (`0x128` bytes, ctor `0x14027f200`, state 2) |
| `0x1402c89xx` | `SetStatePushDeadList` | decompile | `0x140281330` is the state setter, not a stage setter |

Not decompiled, by rule: `Gui_RenderElementPass`, `initializeFleetMapGui?`,
`setupPropsSecondaryMapModes`, `!ClickFunc`, `SomethingWithLevelSerias`, `creatureLogic`,
`mainDialogWithChoices`, `VideoTask_RenderMapScene` as a whole.

---

## 1. How `MAPMODE_FLEET` and its children are drawn

### 1.1 The element itself

`MAPMODE_FLEET` is a `Panel` (vtable `0x140362098`, `0xe98` bytes) created in
`initializeFleetMapGui?` at `0x1401e2f03`/`0x1401e2f7d` and attached to the root
`[0x147fc6f88]` through that root's `vtable+0x50` (`Node::Add` `0x140019ab0`) at
`0x1401e2f96`. At the end of the builder its focusable word is cleared (`+0xa38 = 0`,
`0x1401e3305`), its opacity is set to `1.0` (`0x1401e330e`) and its shake base is copied from
`+0x128` (`0x1401e3318`).

It carries four background sprites, and **each `SetBackground_` call passes an `index` that
becomes the sprite's marker-layer offset**:

| # | call site | index (`EDX`) | art | `sprite+0x58` / `+0x5c` | `sprite+0x114` |
|---|---|---|---|---|---|
| 0 | `0x1401e2fb9` | `-1` | `detachment_back` (`0x14036db20`) | `259.0` / `238.0` | `-1` |
| 1 | `0x1401e3090` | `2` | built `fleet_panel_01`\|`_04` (`0x14036db30`, tail swapped by `[0x1403c0e1c] == 2`) | `338.0` / `2.0` | `2` |
| 2 | `0x1401e3198` | `0` | `fleet_panel_03` (`0x14036db40`) | `-109.0` / `230.0` | `0` |
| 3 | `0x1401e32a0` | `0` | `fleet_panel_04` (`0x14036db50`) | `-187.0` / `-410.0` | `0` |

(two corrections to n3 §1.1: there are **four** backgrounds, not three, and the `-109/230`
call is `fleet_panel_03`; the `-187/-410` one is `fleet_panel_04`.)

The element's own stage is never written: the only `+0x8d8` store in the function is the one
for the *previously created* element at `0x1401e2ec5` (`0x40`). `Body_InitDefaultFields`
writes the default `+0x8d8 = 2` at `0x140049613`, so the panel keeps **2**.

### 1.2 The three marker bands, and why "layer 0" is not a thing

This is the part that decides everything and that round 1 got wrong. There are **three**
places that iterate the per-layer marker table, and they tile the whole range:

| band | owner | site | layers |
|---|---|---|---|
| A | `Hud_MarkerRenderLayers` `0x1402fd1a0` | loop head `0x1402fd243`, test `CMP EBP,0x28` / `JL` at `0x1402fd4d7` | **campaign: 6 .. 0x27**; battle (`IS_IN_CAMPAIGN_` and `BOOL_147fc6fd2` both clear): **1 .. 0x27** |
| B | `VideoTask_RenderMapScene` | index `0x14030c3e1`, bound `CMP R15D,0x3c` `0x14030c626` | `0x28 .. 0x3b` |
| C | `VideoTask_RenderMapScene` | `MOV EDI,0x3c` `0x14030cea6` | `0x3c .. 0x45` |

`Hud_MarkerRenderLayers` is the "cockpit band" N3 could not find (§9 item 1 there). Its
decompiled head:

```c
uVar8 = 1;
if (IS_IN_CAMPAIGN_ || BOOL_147fc6fd2) uVar8 = 6;     /* 0x1402fd1b0..0x1402fd1c0 */
...
do { ... Hud_MarkerType4Render / Type2Render / Type1Render ... } while (++layer < 0x28);
```

So in the campaign the low band is **6 .. 0x27**, not `0..0x27`, and the two map-scene loops
continue from `0x28`. Layers 0..5 are never drawn on the strategic map.

Why 6 is exactly the right number: the root `[0x147fc6f88]` is a body built by
`0x14027f200` (default `+0x8d8 = 2`), the panel adds its own 2, and the panel's **knob
children** add their own 2 — so a vanilla knob's markers land on layer `2 + 2 + 2 = 6`, the
first layer the campaign band draws. That is the same arithmetic that makes the engine name
`0x28` as the boundary between the cockpit band and the map band.

### 1.3 `Body_UpdateHudMarkers` is per-frame, and the parent comes first

`Body_UpdateHudMarkers` (`Body` vtable `+0xb0`, and the slot is `0x14002d7b0` for `Panel` —
verified in the vtable) is called for the whole tree every update. Per body it

1. returns if `+0x78`-virtual is false or `opacity (+0x8f8) <= 0`;
2. computes `L = clamp(inherited_stage + 4*floor(+0x9b8), 0, 0x45)`;
3. for every sprite with `+0x128 != 0` computes `Ls = clamp(L + sprite->+0x114, 0, 0x45)` and
   appends a **type-2** marker at `Ls` (the `sprite+0x50 & 1` branch widens the span in steps
   of 4 for "tall" sprites);
4. appends a type-4 marker (GUI nodes) at `L` and a type-1 marker at the max layer used;
5. **then** recurses into children (`Node_ChildCallB0`).

Two consequences that matter for CCU:

* **Per frame, not per build.** A child created at any time is in the table on the next
  update. There is no static list to invalidate and no `Load`/refresh to call.
* **Within one layer, parent art is submitted before child art** (step 3 before step 5), so a
  child whose sprites sit on its parent's layer draws **on top of** the parent's art, and a
  child whose sprites sit one layer lower draws **under** it.

### 1.4 What is actually on the panel's own layer

With the arithmetic above: `detachment_back` (`+0x114 = -1`) -> 3, `fleet_panel_01|_04`
(`+0x114 = 2`) -> 6, `fleet_panel_03` and `fleet_panel_04` (`+0x114 = 0`) -> 4, the type-1
marker (label draw) -> 4.

Only the **index-2 sprite** lands inside the campaign band. That sprite is the one whose name
is built at `0x1401e3013`-`0x1401e3037` from `0x14036db30` with the tail chosen by
`[0x1403c0e1c] == 2` and by `coreLanguage` (the `_eng` append at `0x1401e3225`) — i.e. the
language-specific **main panel face**, which is why the panel reads as `fleet_panel_04` in
game. The index-0 copies at `0x1401e3198`/`0x1401e32a0` sit on layer 4 and are not submitted
by the campaign band; the index-`-1` `detachment_back` sits on 3 and is not submitted either.
That is consistent with the observed screen (one panel face, not four stacked faces) and it
is the reason the *index argument* is the field to look at for any new art.

---

## 2. The `[0x14800efc0]` composite

Read instruction by instruction, `0x14030d9b5`-`0x14030da75`:

```text
14030d9b5  LEA RCX, "MAPMODE_FLEET"          ; 0x14036d050
14030d9bc  CALL FindGuiElement               ; 0x1401a9170
14030d9c1  RBX = element ; JZ 0x14030da7a    ; nothing drawn when the element is not active
14030d9cd  local = {90.0f, -312.0f}          ; 0x42b40000 / 0xc39c0000, body-local
14030d9e5  CALL [element->vtable + 0xe8]     ; Panel virtual: transform that local point
14030d9ff  CALL Body_ProjectPointToScreen    ; 0x14004ec80 -> 0x14030da40 read back
14030da14  CALL D3DEngine_DrawVertices1ToTarget 0x1400835a0
14030da19  RAX = [0x14800efc0]
14030da20  [RAX + 0x168] = 6                 ; blend state
14030da3b  CALL Gfx_QuadSetCornerField8       ; 0x140172ee0, corner -1, one float
14030da51  CALL hgeSprite::Render             ; 0x1401725c0, x/y from the projected point
14030da67  CALL displayShortage               ; 0x1402f84d0, list at [RBP+0xb0]
14030da75  CALL D3DEngine_FlushAndRestoreDefaultShader 0x140083b50
```

The sprite and its texture are built **once**, in `setupVideoTask?`:

```text
1402e8d19  RCX = [0x143a119e0]                ; HGE
1402e8d2b  EDX = 0x11f (287)                  ; width
1402e8d36  R8D = 0xc5  (197)                  ; height
1402e8d30  R9D = 0x1c  (DXGI_FORMAT 28 = R8G8B8A8_UNORM)
1402e8d23  [rsp+0x20] = 1                     ; usage / render-target flag
1402e8d3a  CALL [vtable+0x300]                ; HGE_CreateRenderTarget 0x14016cbb0 -> RenderTarget_Create 0x1400839d0
1402e8d40  [0x14800efc8] = RAX                ; the 197x287 target
1402e8d47..da5  New(0x1a8) + GfxQuad_Constructor(sprite, target, ...)
1402e8daf  [0x14800efc0] = RAX                ; the sprite
```

`RenderTarget_Create` was decompiled to confirm the parameter order
(`this+8, width, height, format, usage`) and `HGE_CreateRenderTarget` is the
`vtable+0x300` thunk, so 197 x 287 is not a guess.

**Static or rebuilt?** The target object and the sprite are created once per video task and
destroyed only in `VideoTask_Destructor` (`0x1402eb392`/`0x1402eb3b8` read/write
`[0x14800efc0]`, `0x1402eae99`/`0x1402eaeaf` read/write `[0x14800efc8]`). The *contents* of
the target are re-rendered by whoever binds it (see next paragraph); the geometry, UVs and
the pressed-in blend state are set in the composite block every frame and never rebuilt.

**Does it contain the panel's children or knobs?** No evidence for it, and the geometry says
no: a 197 x 287 surface drawn at the panel-local point `(90, -312)` (screen `(1596, 228)` at
1920 x 1080) is a sub-rectangle in the panel's **upper right**, while the panel face is
829 x 1080 at screen `(1506, 540)` centre. The same target is read in the landing-visuals
block (`0x14030e49b`, `0x1402f73f0(&list, [0x14800efc8])`) and the sibling
`[0x14800efe8]` (350 x 300) is the landing radar — i.e. these are small scene-HUD surfaces
(`hf_graphics/battle-ship-panels.md` §"open" already called them "a third smaller HUD view").
The composite is therefore best read as **the fleet roster / preview sub-view plus the
`displayShortage` labels**, redrawn after the map post so it stays legible.

The block **never** touches `+0x8c0`, `+0x8c8`, the child list or `Gui_RenderElementPass`, and
it is gated only on `FindGuiElement` returning an active element.

---

## 3. Why `CCU_KNOBS` is hidden, and the native remedy

### 3.1 The child is registered correctly

Log dump #20 (`Highfleet_2026-12-09_13-05-10.log`, 13:07:20) has
`CCU_KNOBS[Gui] act=2 pos=(-150,-287) size=124x41 vt=0x360ed8`, the plain `Gui` vtable, and
the same dump lists the vanilla knob child as `[Gui] act=2 pos=(359,-51) size=72x72
vt=0x360ed8` (its 17-character name is blank in the dumper). Both are children of
`MAPMODE_FLEET[Panel] act=2 pos=(546,0) size=829x1080 vt=0x362098`.

### 3.2 The one structural difference: `SetBackground_`'s index

`SetBackground_` `0x14001be50` ends by writing its second argument into the sprite:

```c
*(undefined4 *)((longlong)&(sprite->base).joints + 4) = param_2;   /* Sprite+0x114 */
```

`Body_UpdateHudMarkers` reads exactly that field as the per-sprite layer offset
(`iVar12 = *(int *)(lVar10 + 0x114)`, then `iVar3 = iVar12 + layer`). So:

| sprite | `+0x114` | marker layer (panel = 4) | in the campaign band 6..0x27? |
|---|---|---|---|
| vanilla `radio_switch_01` / `_sh` | `0` (calls pass `EDX = 0`) | 6 | **yes** |
| CCU `radio_switch_01(_sh)` x4 | **`-1`** (CCU passes index `-1`) | **5** | **no** |

That is the whole bug: `map_overlay.rs::configure_native_knobs` calls
`set_background(child, -1, name, -1.0, 0, -1)` — the first `-1` is the *index*, and it is also
the marker offset. The child body itself is on layer 6 (own `+0x8d8 = 2` plus the panel's 4),
which is why the *element* is active and the dump looks right, but its four sprite markers are
all one layer lower, outside the band that `Hud_MarkerRenderLayers` starts at.

Even with the band at 1, the same offset would put the knobs **under** the panel face: the
parent's own sprite markers are appended before the recursion into children, so layer 5 is
submitted before layer 6 and the opaque panel face overwrites the knobs. `-1` is wrong under
either band.

### 3.3 The remedy

No rebuild, no `Load`, no `setupVideoTask?` re-run, no vtable call. Three lines at most, all
already in the mod's vocabulary:

```text
; in configure_native_knobs, after each SetBackground_ call
*(u32*)(sprite + 0x114) = 0        ; same marker layer as the vanilla knob sprites
```

or equivalently pass `index = 0` instead of `-1` to `SetBackground_`
(`set_background(child, 0, name, -1.0, 0, -1)`), which writes `+0x114 = 0` for you. Keep
`insert = -1` (the sixth argument) so the sprite is still appended in vector order.

The four appended sprites then land on layer 6, in vector order, **after** the parent's own
sprite markers of that layer (step 3 before step 5 in `Body_UpdateHudMarkers`), so:

* they are inside the campaign band and are drawn before the map post;
* they are drawn above the panel face and above the index-0 backgrounds on layer 4;
* they inherit the panel's transform (`+0x95c`/`+0x96c`/`+0x970`/`+0x980`/`+0x988`), its
  opacity chain (`+0x98c`) and its `+0x954` shader float, exactly like the vanilla knobs;
* they are dimmed by `MAPMODE_SHADOW` (layer `0x3f`) and by the map post, and hidden with the
  panel (`+0x48`, `+0x8f8`), because both loops test those before the transform.

If a belt-and-braces separation from the panel face is wanted (for example if a future panel
variant moves the face onto layer 6 as well), also raise the child body one layer:
`*(i32*)(child + 0x8d8) = 4` (currently 2), which yields layer 8 — still inside the band and
strictly above everything on 6. Both changes are safe with respect to the band because 8 is
well below `0x28`.

Do **not** try to solve this by creating the child earlier (end of `initializeFleetMapGui?`,
or from the panel's creation). Timing has no effect: the marker table is rebuilt every frame
from the live tree. The dump proves the child is already in the tree and active; only its
marker offset is wrong.

### 3.4 The coordinate frame is parent-relative

The dump positions settle it. `MAPMODE_FUEL_HANDLE` is created with
`x = 359.0`, `y = -51.0` (`0x1401e4721`, constants `0x140372564`/`0x140372764`) and the dump
prints `pos=(359,-51)`. CCU centres its knobs at `KNOB_CENTERS = (1355, 253)` in the
top-left 1920x1080 frame, and `ensure_native_knobs` computes
`x = 1355 - 960 - 546 = -151`, `y = 253 - 540 - 0 = -287`; the dump prints `(-150,-287)`.
So `+0x128`/`+0x12c` are **parent-local, centre-origin**, and `Body_ProjectPointToScreen`
(and `Sprite_PrepareRenderQuad`, which adds `[0x14801fd10]`/`[0x14801fd14]` = screen half
extents) turns the accumulated body position into screen pixels. Both the vanilla knob child
and `CCU_KNOBS` therefore sit at screen `(1356, 253)` — the arithmetic in the mod is right;
only the marker layer was wrong.

---

## 4. Shading: the composite vs the panel art vs M11

There are **two** different shading regimes on the same panel, and they must not be confused:

| surface | draw site | inside map post (brightness 0.9 / contrast 1.2 / glitch / screen_on)? | above `MAPMODE_SHADOW` (0x3f)? | inside ESC shade / landing `BLACK`? |
|---|---|---|---|---|
| panel face and its knob children | marker band 6..0x27 (`0x1402fd243`) | **yes** | **no** (6 < 0x3f) | yes |
| roster / preview sprite + `displayShortage` | `0x14030d9b5`, after `0x14030d9b0` | **no** | **yes** | yes (it is before `0x14030db31`) |
| CCU counter and button | M11 `0x14030dae4` | **no** | **yes** | yes |

So "the panel's pixels are a post-post composite" is only true of the **roster/preview** part;
the **panel face and the knobs are inside the post and under the shadow overlay**, which is
precisely why a seam sprite could never match them (n3 §3.4 items 2-5 still stand) and why
the native child is the right mechanism — its shading is the vanilla knob's shading by
construction.

What the composite does to its pixels, precisely: it sets the sprite's corner field `+8` to
one float (`0x14030da3b`, `Gfx_QuadSetCornerField8`, corner `-1`), sets blend state 6 at
`+0x168`, and renders with the map-post shader already flushed
(`D3DEngine_FlushAndRestoreDefaultShader` at `0x14030da75` afterwards). There is no tint in
the block: the corner field is written from `XMM12`, which the map-post context already
carries, and no `Body+0x954` upload happens here (that upload is per marker body at
`0x14030d31d`/`0x14030d33a`, inside loop C, and applies to the marker band only). In other
words the composite is shaded by **being drawn after the post**, not by a shader of its own.

### Can the M11 counter/button match the panel?

* Against the **composite**: yes, and that is what v0.3.61 already does — M11 is after
  `0x14030d9b5` and before the shade, so both are post-free and both are dimmed by ESC.
* Against the **panel face / vanilla knobs**: no. M11 is outside `brightness`/`contrast`/
  `glitchPower`/`isOffsetY`/`screen_on` and above `MAPMODE_SHADOW`; the marker band is inside
  both. Replicating the two scalars from `0x143a1198c`/`0x143a11990` fixes the average level
  but not the CRT roll/tear or the shadow overlay's gradient (n3 §3.4, 04 §4 item 4).
* The only native way onto the composite's surface is to *be drawn by that block* — i.e. a
  patch at `0x14030d9b5`-`0x14030da75` that submits extra quads after `hgeSprite::Render`
  and before `displayShortage`. That is not an attachment API and it is out of scope for a
  mod that only owns an element; treat it as the documented last resort.
* Practical rule: **knobs native (marker band), counter and button at M11**, and accept that
  the counter reads as part of the post-post roster rather than as part of the painted face.
  If the counter must look like the face, the honest alternative is to paint it into the
  index-2 panel art (`fleet_panel_01|_04`) and keep only the digits dynamic
  (04 §7 already reached the same split from the other direction).

---

## 5. Confirmed / uncertain

Confirmed `[code]`:

1. `MAPMODE_FLEET` keeps the default stage `2` from `Body_InitDefaultFields`
   (`0x140049613`); no `+0x8d8` write exists for it in `initializeFleetMapGui?`.
2. `Body_GetInheritedStage` `0x140033b00` adds `+0x8d8` along the whole master chain, so the
   panel is 4 and its knob children are 6 when the root is 2.
3. The campaign cockpit band is **6 .. 0x27**, drawn by `Hud_MarkerRenderLayers`
   `0x1402fd1a0` (`uVar8 = 6` when `IS_IN_CAMPAIGN_` or `BOOL_147fc6fd2`, loop test
   `CMP EBP,0x28` at `0x1402fd4d7`); the map scene then draws `0x28..0x3b` (`0x14030c3e1`)
   and `0x3c..0x45` (`0x14030cea6`).
4. `SetBackground_` `0x14001be50` writes its `index` argument to `Sprite+0x114`, and
   `Body_UpdateHudMarkers` `0x14002d7b0` uses that field as the per-sprite layer offset.
   CCU passes `-1`; the vanilla knob builder passes `0`.
5. `Body_UpdateHudMarkers` registers the body's own sprites before recursing into children,
   so same-layer children draw over the parent and `layer-1` children draw under it.
6. The marker table and the body list are rebuilt every frame; there is no build-time
   registration that a late child can miss.
7. `MAPMODE_FLEET`'s post-post block (`0x14030d9b5`-`0x14030da75`) draws one sprite over the
   static render target `[0x14800efc0]`/`[0x14800efc8]` plus `displayShortage`; it walks
   neither sprites nor children, and it is gated only on `FindGuiElement`.
8. The target behind that sprite is created once as
   `RenderTarget_Create(287, 197, DXGI_FORMAT 28, usage 1)` at `0x1402e8d3a`
   (`[0x14800efc8]`), wrapped by `GfxQuad_Constructor` at `0x1402e8da5`
   (`[0x14800efc0]`), and only freed in `VideoTask_Destructor`.
9. Child positions (`+0x128`/`+0x12c`) are parent-local centre-origin; the vanilla knob child
   dumps as `(359,-51)` and CCU's as `(-150,-287)`, both matching their constructors.
10. `Panel_Draw` `0x140167310` is caption/label/`handleAmmoInBattle_` and the base draws; it
    does not draw sprites or children itself.

Uncertain / not read:

* **The last leg of the panel face.** The index-2 sprite lands on layer 6 and explains one
  visible face, but the index-0 `fleet_panel_03`/`fleet_panel_04` sprites land on layer 4 and
  the index-`-1` `detachment_back` on 3, i.e. below the campaign band. Either those three are
  deliberately invisible in the campaign (and `fleet_panel_04` is the *localized* name of the
  index-2 sprite, which the `_eng` branch at `0x1401e3225` supports), or a clamp/offset I did
  not find lifts them. A live read of the panel's four `Sprite+0x114` values and of
  `[0x147fc6f88]+0x8d8` would settle it in one dump.
* Whether `fleet_panel_04` (as opposed to the index-2 sprite) really is the face the player
  sees in the English build; `hf_graphics/gui-button-states.md` assumes it is. If the panel
  face is the index-2 sprite, painting a button into `fleet_panel_04` per that page needs
  re-checking.
* The exact value of `XMM8`/`XMM12` at the composite call (the sprite's own w/h and the corner
  field); the argument registers were read, the constants only partially
  (`0x1403784e4 = 197.0`, `0x1403784e8 = 287.0`).
* What binds `[0x14800efc8]` as a render target during normal map play (the landing block at
  `0x14030e49b` is one binder; the map-play binder was not found).
* Whether `Body+0x8f4` (maskMesh) is set on `MAPMODE_FLEET`, which decides whether P1 draws it
  through `vtable+0x248` (`Body_DrawMeshPolygon` `0x14004d8e0`) as a mesh.

---

## 6. Rename and improvement suggestions

Recorded only; nothing applied.

| address | current | suggestion | evidence |
|---|---|---|---|
| `0x1402fd1a0` | `Hud_MarkerRenderLayers` | keep; plate "campaign band starts at layer 6, battle at 1, ends at 0x28" | decompile head + `CMP EBP,0x28` |
| `0x1402fd4d7` | — | plate "the 0x28 boundary is where `VideoTask_RenderMapScene` takes over" | two loops at `0x14030c3e1`/`0x14030cea6` |
| `Sprite+0x114` | `joints+4` | `markerLayerOffset` (written by `SetBackground_`, read by `Body_UpdateHudMarkers`) | §3.2 |
| `0x14030d9b5` region | none | `MapScene_DrawFleetPanelRoster` (not "panel composite") | one 197x287 sprite + `displayShortage`, no sprite/child walk |
| `0x14800efc8` | `DAT_` | `g_pFleetRosterTarget` | `RenderTarget_Create(287,197,...)` in `setupVideoTask?` |
| `0x14800efc0` | `DAT_` | `g_pFleetRosterSprite` | `GfxQuad_Constructor` over the above |
| `0x14083a90`/vtable `+0x300` | `HGE_CreateRenderTarget` | keep | thunk to `RenderTarget_Create` |

Corrections to existing pages:

* n3 §1.1 lists three `MAPMODE_FLEET` backgrounds; there are four, and the `-109/230` one is
  `fleet_panel_03`. n3 §9 item 1 ("which renderer draws layers 0..0x27") is answered by
  `Hud_MarkerRenderLayers` with the campaign floor of **6**.
* n3 §1.1's "constructor default 0" for `+0x8d8` is wrong: the default is **2**
  (`0x140049613`), which is why the vanilla knobs are exactly on the first campaign layer.

---

## 7. Remaining questions

1. One live dump of `[0x147fc6f88]+0x8d8`, `MAPMODE_FLEET+0x8d8`, the four
   `MAPMODE_FLEET` sprite `+0x114` values and `CCU_KNOBS+0x8d8` — settles the layer
   arithmetic and the panel-face question in §5 at once.
2. Which function binds `[0x14800efc8]` during normal map play, and what it renders into it
   (the roster? the preview? both?).
3. Whether the index-2 sprite is the *only* visible panel face in the English build, and
   therefore whether `fleet_panel_04` painting is still the right route for static art.
4. Whether `Hud_MarkerRenderLayers`'s battle floor of 1 also applies to any map sub-scene
   (landing, shipworks), which would change where a child of a panel can be put.

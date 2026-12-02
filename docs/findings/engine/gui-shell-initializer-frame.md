# GUI shell initializer frame and the HGBB shop icon (1.163)

[All findings](../README.md) · [Engine index](README.md) · [Native GUI cookbook](../../../hf_graphics/native-gui.md) · [Images and sprites](../../../hf_graphics/images-and-sprites.md)

The body virtual slot `+0x2c0` is `Body_ConfigureGuiShell` at `0x14016a350`. It is the initializer behind every native panel, label and shop control: it copies the identifier and shell strings into the `Body`/`Gui`, sets the GUI metadata, and calls `CreateShell` (`0x14004edd0`) for the mesh box and world position.

Status: addresses and body reads re-checked read-only in Ghidra on `Highfleet.exe.unpacked.exe v1.163` on 2026-12-02. The HGBB layout and icon resource were read from the local `highfleet-allies` CCU source and shipped media. The 14-slot call frame below is the one adopted by CCU v0.2.33; it was **reported to crash** and reverted in v0.2.34, so the exact ABI caveat at the end matters. Tags: legend in [`../../README.md`](../../README.md).

## The 14-slot frame

This is the semantic frame adopted by CCU v0.2.33. The read-only caveat at the end records the extra width/height stack slots that the native body actually reads; keep both in view before using this as a call recipe.

| Slot | Where | Role | Body field |
|---|---|---|---|
| 1 | `RCX` | `this` (`Body`/`Gui`) | - |
| 2 | `RDX` | identifier / element name | `+0xa40` |
| 3 | `R8` | ignored pointer | - |
| 4 | `R9` | ignored pointer | - |
| 5 | `XMM0` | mesh box width | `CreateShell` extent |
| 6 | `XMM1` | mesh box height | `CreateShell` extent |
| 7 | `XMM2` | shell position x | `+0x128` |
| 8 | `XMM3` | shell position y | `+0x12c` |
| 9 | stack | text (optional; `null` skips the copy) | `+0xca8` |
| 10 | stack | background resource name | `+0xab8` |
| 11 | stack | background_focus resource name | `+0xad8` |
| 12 | stack | background_use resource name | `+0xaf8` |
| 13 | stack | font name | `+0xd88` |
| 14 | stack | font scale | `+0xda8` |

The function body reads the stack arguments at `[RSP+0x100]`..`[RSP+0x128]` into `RBP`, `RSI`, `R14`, `R15`, `R12` and the font scale, then copies them to the fields above:

```asm
14016a38a MOV RBP,[RSP+0x100]   ; text          -> +0xca8
14016a392 MOV RSI,[RSP+0x108]   ; background    -> +0xab8
14016a39a MOV R14,[RSP+0x110]   ; focus         -> +0xad8
14016a3a2 MOV R15,[RSP+0x118]   ; use           -> +0xaf8
14016a3aa MOV R12,[RSP+0x120]   ; font          -> +0xd88
14016a4d9 MOVSS XMM0,[RSP+0x128] ; font_scale  -> +0xda8
```

The identifier is copied to `+0xa40`. `CreateShell` is called with `XMM2`/`XMM3` as the position and with the mesh box extents from the two stack slots immediately before the text.

### The Rust declaration

```rust
type GuiShellInitFn = unsafe extern "C" fn(
    *mut u8,
    *const u8,
    *const u8,
    *const u8,
    f32,
    f32,
    f32,
    f32,
    *const u8,
    *const u8,
    *const u8,
    *const u8,
    *const u8,
    f32,
);
```

Two nearby shapes do not reproduce the call sites:

* a **16-slot type with two extra floats inserted before the text** shifts the text by two slots;
* the **legacy 12-argument type** with only two pointers before the floats puts text and background in `R8`/`R9` and leaves the stack strings in the wrong slots.

### Verified call sites

| Site | Caller | Use |
|---|---|---|
| `0x1401cc39c` | `Gui_BuildBuyAmmoPanel` (`0x1401cc2a0`) | main ammo shop panel |
| `0x1401cc56c` | `Gui_BuildBuyAmmoPanel` (`0x1401cc2a0`) | ammo icon label, then `+0xd88` is overwritten with `flash_large` |
| `0x1402d7a69` | pre-combat builder (`0x1402d7620`) | `PRECOMBAT_OK` and related pre-combat controls |
| `0x1401e1c18` | `Map_RenderSky` (`0x1401e1750`) | full-frame map sky/blackout controls |

## Why a misaligned initializer shows a visible but empty GUI

The initializer only stores strings and geometry. Text is laid out later:

* **`Gui_LayoutText`** `0x1401636d0` (vtable `+0x2d8`) clears the grid at `+0xd08`, resolves the font name from `+0xd88` through `Font_SetupByName`, builds the glyph/icon grid, applies the font scale from `+0xda8`, and writes the metrics at `+0xd70` (width) and `+0xd74` (height).
* If `Font_SetupByName` returns null, the function tidies the input string and returns **without writing the grid or metrics**. The control still exists, still has its geometry and backgrounds, and still draws - it just has no text cells. That is the visible-but-empty result of a shifted font argument.
* **`GUI::Load`** `0x140163110` (vtable `+0x88`) only resolves the background (`+0xab8`), foreground (`+0xb38`) and badge sprites, then calls `Body::Load`. It does not lay out text.

The safe order is: set the strings through the initializer, call `+0x88` to load the sprites, then call `+0x2d8` when the text/icon markup is final.

## HGBB shop case study

The original HGBB shop offer used a **grandchild label** under an invisible parent. The supplies-room pass draws its direct children, so the label was never visible. Ammo Extended's proven shop grid ([`shop.rs`](https://github.com/logdot/ammo-extended/blob/main/ammo_extended/src/shop.rs)) uses one **direct room child** that owns the label, background and font:

* create one `SUPPLIES_HGBB` child directly under the supplies room;
* pass the label, background, focus, pressed and font names to the `+0x2c0` initializer;
* set `stage += 4`, above the room masks/foreground (`+2`) and receipt (`+3`);
* call vtable `+0x88` (`GUI::Load`), then let the native text layout run over the markup.

The final CCU shape is one direct `SUPPLIES_HGBB` child with:

* `gui_std` background, `gui_std_focus` / `gui_std_click` for the other states;
* `mesh_render = 1` and `mesh_color = 0x77000000` (the translucent shell box);
* `stage = 4`, `font_scale = 1.4`, `align = 2`;
* the label markup:

```text
{font=flash_large}{color=4293514025}{align=2}HGBB x250@00 1 GOLD@5 {animation=HGBB_ICON} @ 100 LEFT
```

The `{animation=HGBB_ICON}` directive is resolved by `Gui_LayoutText`, which is why the icon only appears after the text layout path runs with a valid font.

Local source: [`highfleet-allies/ccu/src/hgbb_shop.rs`](../../../../highfleet-allies/ccu/src/hgbb_shop.rs).

### Icon resource: a free `media.res` include slot

`media.res` includes `Media/Tex/Midground6.res`, but that slot is claimed by another mod. Use the next free slot, **`Media/Tex/Midground7.res`** (also absent from vanilla 1.163). The CCU media block is:

```text
Texture Midground7
{
 filename = Media/Tex/Midground7.png
 resgroup = 0
}

Animation HGBB_ICON
{
 texture = Midground7
 rect = 1,1,53,54
 hotspot = 26,27
 zorder = 0.000000
 resgroup = 0
 frames = 1
}
```

The atlas must be **4096 x 4096**, matching the `Media/Tex` texture space described in [images and sprites](../../../hf_graphics/images-and-sprites.md). The icon occupies `1,1` with size `53 x 54` and hotspot `26,27`. Do not use `Midground6` if another mod may own it; a different mod's include is left untouched rather than overwritten.

## Read-only re-check and ABI caveat (2026-12-02)

The body reads six stack slots as listed above, but a read-only pass over the same function and its callers shows **two more stack floats immediately before the text**. At all four call sites the caller writes:

* `[RSP+0x20]` = mesh width;
* `[RSP+0x28]` = mesh height;
* `[RSP+0x30]` = text;
* `[RSP+0x38]` = background;
* `[RSP+0x40]` = focus;
* `[RSP+0x48]` = pressed/use;
* `[RSP+0x50]` = font;
* `[RSP+0x58]` = font scale.

`Body_ConfigureGuiShell` reads the six string/scale slots starting at `[RSP+0x100]` (`entry RSP + 0x38`), i.e. the **third** stack slot, and reads `[RSP+0xf0]` / `[RSP+0xf8]` (the first two stack slots) for `CreateShell`'s extents:

```asm
14016a52a MOVSS XMM3,[RSP+0xf8]   ; entry+0x30: mesh height
14016a533 MOVSS [RSP+0x20],XMM3
14016a539 MOVSS XMM3,[RSP+0xf0]   ; entry+0x28: mesh width
14016a542 MOVAPS XMM2,XMM7        ; entry XMM3: position y
14016a545 MOVAPS XMM1,XMM6        ; entry XMM2: position x
```

So the physical Win64 frame has **16 declared slots**, not 14: four pointers, six floats (two ignored, then x, y, width, height), five string pointers and the font scale. The 14-slot declaration in CCU v0.2.33 moved width/height into `XMM2`/`XMM3` and x/y onto the stack; the native body then treats x/y as the mesh extents and one of the string slots as text. The CCU changelog records that build crashing at `0x14016a463`, and v0.2.34 restored the 12-argument call.

Treat the frame table above as the **semantic map** of the initializer, and the 14-slot Rust type as the corrected-shape attempt that still needs a non-crashing, in-game-verified call before it is used as a recipe. The 16-slot declaration that matches the call sites is:

```rust
type GuiShellInitFn = unsafe extern "C" fn(
    *mut u8,        // this
    *const u8,      // identifier
    *const u8,      // ignored
    *const u8,      // ignored
    f32,            // ignored
    f32,            // ignored
    f32,            // shell x
    f32,            // shell y
    f32,            // mesh width
    f32,            // mesh height
    *const u8,      // text
    *const u8,      // background
    *const u8,      // background_focus
    *const u8,      // background_use
    *const u8,      // font name
    f32,            // font scale
);
```

Call it as `(gui, id, null, null, 0.0, 0.0, x, y, width, height, text, background, focus, pressed, font, scale)`. Confirm the first six slots against the target build before relying on this: the native body does not read `XMM0`/`XMM1`, and a value placed there is ignored.

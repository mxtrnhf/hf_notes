# Location item list and the CURRENT_LOCATION global

Verified on `Highfleet.exe.unpacked.exe v1.163` (read-only Ghidra, 2026-12-03).

## The global is a `Location`, not a `Node`

`CURRENT_LOCATION` at `0x143a11940` is written only by `LoadCity_` (`0x14026361c`):

```c
CURRENT_LOCATION = *(longlong *)(city + 0x340);
```

So it points at the city's `Location` object. It is **not** a `Node` prefix: reading
`Node::id` (`+0x78`) or `Node::name` (`+0xc8`) from it returns unrelated bytes, which is
why a key built from those fields never matched a saved value.

Fields observed on `Location`:

| Offset | Meaning |
|---|---|
| `+0x25c` | `int` city type (2 = `$`, 3 = `#` markers in `Gui_ShowRepairMerchantCity`) |
| `+0x26c`, `+0x274` | `float` fuel prices / amounts, read by `supplyRoom` |
| `+0x27d` | `char` "has shipworks" flag |
| `+0x288` | level seria name, MSVC string: buffer `+0x288`, length `+0x298`, capacity `+0x2a0` |
| `+0x338` | `DLL<Item>` item list head |
| `+0x340` | item count |
| `+0x348` | owner node (`Shop_TransferItemForLocation`) |

The seria name is saved with the campaign, so it identifies a city across sessions.

## Item list calls

| Call | Address | Signature | Return |
|---|---|---|---|
| `Ship_GetAmmoCount` | `0x1400f0060` | `(owner, char *name)` | stored count, 0 when absent |
| `AddAmmoToLocation` | `0x140110470` | `(Location *, int itemIndex, int amount)` | delta **clamped to the existing count**; **0 when it creates the item** |
| `Location_ChangeAmmoCountByName` (old `RemoveAmmoFromLocation`) | `0x1401105b0` | `(Location *, char *name, int amount)` | same clamping rules |

Both edit functions **add a signed amount** to `Item +0x4c`: a positive amount stocks the
location, a negative amount takes from it. The old name `RemoveAmmoFromLocation` is
misleading — it removes only when the amount is negative. The return value is
`min(amount, existing count)`, and a total at or below zero unlinks the node, frees it
and destroys the item.

A purchase that passes a positive amount therefore *adds* crates to the city: every
order fails the applied-amount check and the city's stock grows by the attempted
quantity each time.

Consequences for a mod:

- never require the returned delta to equal the requested amount — that rejects a sale
  into a city holding fewer crates, and every call that creates the item;
- take the applied amount from `Ship_GetAmmoCount` before and after the call;
- `supplyRoom` (`0x1401f99f0`) only builds an ammo panel when
  `Ship_GetAmmoCount(CURRENT_LOCATION, "ITEM_...") != 0`, so an item absent from the
  list has no shelf panel.

## Name arguments are C strings

`FindAmmoIndex` (`0x14021abb0`) and everything built on it compare with C string
semantics. Passing a Rust `&str` pointer (no NUL terminator) makes the lookup miss the
record even when it exists; use `&CStr` / `c"..."`.

## Trigger map on an untouched profile

The profile trigger map (`Profile +0x3f0`, MSVC `unordered_map`: list head `+0x08`,
bucket vector `+0x18`, mask `+0x30`, bucket count `+0x38`) has **no bucket array until
its first insert** (`bucket_count == 0`, buckets null). A reader that validates the
bucket array before looking a key up therefore fails on a brand-new campaign and must
treat an empty map as "no value". The game's own `CreateTriggerVal` allocates the
buckets, so inserting needs no bucket validation on the caller side.

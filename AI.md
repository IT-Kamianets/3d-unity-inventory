# AI.md: 3d-unity-inventory (for coding agents)

`com.itkamianets.3d-unity-inventory` holds items for games: a fixed number of slots, each slot one kind of item
up to a stack limit, with add, remove and move between containers, and conversion to and from the portable
data of `3d-inventory-schema`. It does not know what an item is: ids are the game's own strings (`wood`,
`iron-sword`). Namespace `ITKamianets.Engine.Inventory`, assembly `ITKamianets.Engine.Inventory` (Runtime, no
references, no UnityEngine API used) and `Tests/Editor` (EditMode tests). No dependencies. Unity 6000.6.
Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/ItemContainer.cs` | `enum InventoryStatus { Ok, InvalidQuantity, NotEnoughSpace, NotEnoughItems }`; `sealed class ItemContainer`: ctor `(slotCount, stackLimit = 99)` (both at least 1, else `ArgumentOutOfRangeException`); `SlotCount`, `StackLimit`, `TotalItems`, `UsedSlots`, `IsEmpty`, `LoadProblem`; `Count(id)`, `SpaceFor(id)`, `Items()`; `TryAdd(id, qty)` and `TryRemove(id, qty)` (all or nothing, return a status), `AddUpTo(id, qty)` (returns how many were added); static `Transfer(from, to, id, qty)` and `TransferAll(from, to)` (return how many moved); `Clear()`; event `Changed`; `ToData()`, `Load(data)`, static `FromData(data)`. |
| `Runtime/InventoryData.cs` | `[Serializable] ItemEntry { itemId, quantity }`; `[Serializable] InventoryData { schemaVersion, slots, stackLimit, items }` and `InventoryData.CurrentSchemaVersion` (1): field for field the `3d-inventory-schema` (camelCase, for `JsonUtility`). |
| `Tests/Editor/ItemContainerTests.cs` | NUnit EditMode tests. |

## Usage rules

- Keep item meaning (names, icons, prices, weights, recipes) in the game, keyed by the id string. This package
  has no item definitions, no UI and no networking, and depends on nothing.
- Use `TryAdd` and `TryRemove` when the operation must be all or nothing, `AddUpTo` and `Transfer` when
  "as many as fit" is right. Check the `InventoryStatus`; do not assume `Ok`.
- Redraw UI from `Changed`; it fires after every change, including `Load` and `Clear`.
- Save with `ToData()` through `3d-unity-save` (or any JSON); load with `FromData` (new container, sized by
  the data) or `Load` (into an existing one). Keep `InventoryData` identical to `3d-inventory-schema`; a
  schema change is made there first.

## Traps

- `Items()` returns totals per item id, not slots: a save does not remember which slot held what.
- `Load` is forgiving: invalid entries are skipped and what does not fit is dropped, so data can silently
  lose items when loaded into a smaller container. Data with a newer `schemaVersion` leaves the container
  empty and sets `LoadProblem`; check it. `FromData(null)` returns null.
- `FromData` clamps `slots` and `stackLimit` to at least 1.
- `Transfer` from a container to itself moves nothing.
- Removal takes from the last stacks first, so earlier slots stay full.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode) in Unity
6000.6 before opening a pull request and say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.

# Inventory Sync

**Editor class:** `MEH_ModuleInventorySync`

Shares cargo between linked crates and saves it on the server. Adding or removing items in one crate updates crates with the same identifier.

## Setup

Sync all participating crates to one module. Assign a case-sensitive identifier; decide whether editor-placed inventory is retained or previous stored data cleared. Inventory data is saved only on the server. Inventories are checked every 0.25 seconds on the server.

You can place multiple Inventory Sync modules in one mission. Give each
independent set of crates a different **Unique Identifier** and sync its crates
to the corresponding module. Containers with the same identifier share cargo;
containers with different identifiers do not. One server-side CBA per-frame
handler updates all registered containers every 0.25 seconds.

## Add a container from a script

Call `meh_modules_fnc_inventorySync_addInventory` **on the server** after the
container exists globally (for example, from `initServer.sqf`). The identifier
must match the editor module's **Unique Identifier**;
no editor synchronization link is needed for the added container.

```sqf
[_crate, "myIdentifier"] call meh_modules_fnc_inventorySync_addInventory;
// Keep the crate's existing cargo and merge it into the shared inventory:
[_crate, "myIdentifier", true] call meh_modules_fnc_inventorySync_addInventory;
```

Arguments: `[container, identifier, addContents]`.
`addContents` defaults to `false` (replace the crate's cargo with the saved
inventory); `true` merges its current cargo into that inventory. The function
returns `true` when registered, or `false` if called off-server, given invalid
arguments, or passed a container already registered. It does not forward
client calls to the server. Do not pass a locally created object.

## Editor attributes

| Editor attribute | Purpose | Default |
| --- | --- | --- |
| Unique Identifier | Crates with the same case-sensitive identifier share an inventory. | `myIdentifier` |
| Clear Saved Inventory | Clear the saved inventory for this identifier when the mission starts. | `false` |
| Include Editor Inventory | Merge the contents of linked crates into the saved inventory. If disabled, clear them before syncing. | `true` |

## Module properties

- `isGlobal = 0`
- `isTriggerActivated = 0`
- `isDisposable = 1`
- `is3DEN = 1`

See [[Module Properties]] for the meaning of these config flags.

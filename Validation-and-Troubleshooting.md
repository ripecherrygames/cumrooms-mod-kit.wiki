# Validation and Troubleshooting

## Before every build

- Use Unity 2022.3.62f2.
- Wait for script compilation to finish.
- Clear all Console errors.
- Save prefabs, assets, and scenes.
- Run the Level Validator for level content.
- Use a dedicated output folder.

## Build finds no content

Confirm the data asset is under `Assets` and its content checkbox is enabled in the Mod Builder. A model or prefab alone is not a mod entry; it needs the matching `ModItemData`, `ModCharacterData`, `ModLevelData`, or `ModSexAnimationData` asset.

## Holdable item has no prefab

An item with Unlockable Type `No` requires a Hand Prefab. Assign the prefab, save the item asset, and rebuild.

## `ModContent.dll` is missing

- Put custom scripts under `Assets/ModContent`.
- Keep `ModContent.asmdef` in that folder.
- Fix every compilation error.
- Reference the script from exported content.
- Build again after Unity recompiles.

## Script loads but references are null

Assign serialized fields on the hand prefab. For `ModItemScript`, use `ModItemReferences` for Unity objects and retrieve it with `GetReferences()`.

## Network spawn validation fails

Use a unique valid Spawn ID, assign the prefab, keep lifetime between `0` and `300`, and put the `Rigidbody` on the prefab root when synchronized physics is enabled.

## Mod is rejected by the game

Check the top-right error notification and game log. Common causes are:

- Different Unity version.
- Missing bundle for the current operating system.
- Invalid or incompatible manifest.
- Missing content bundle or dependency.
- Duplicate stable Mod ID or content name.
- Missing `ModContent.dll`.

## Materials are pink or missing

Confirm the material uses a shader included in the exported dependencies and that every texture is inside the project. Test the actual built AssetBundle, not only the prefab in the ModKit.

## Enemy does not move

Confirm the level has a valid NavMesh, the enemy begins on it, connected rooms share navigation, and obstacles do not cut away the full corridor.

## Level cannot be completed

Check the player spawn, exit, ladder requirement, puzzle markers, and all required interactables. Run several procedural seeds when applicable.

## Workshop upload fails

- Confirm Steam is running and logged in.
- Select the folder containing `manifest.json`.
- Enter a title.
- Accept the Workshop legal agreement.
- Retry with SteamCMD only when the normal publisher fails.

## Multiplayer connection is rejected

Every player needs the same stable Mod IDs and versions. Update or remove mismatched mods, restart the game, and reconnect.

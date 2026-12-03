# Updating an Existing Mod

Updates must preserve the identity of the published mod.

## 1. Keep the original project

Continue from the project that created the published package. Back up the project and its `ProjectSettings/CumroomsModKitSettings.json`, which stores the stable Mod ID locally.

## 2. Do not regenerate the Mod ID

The stable Mod ID connects saves, multiplayer matching, local builds, and Workshop updates. Regenerating it makes the build a different mod.

## 3. Make and test changes

Update the source assets, increment the version in the Mod Builder, and adjust the target game version when required.

Build locally and test:

- Existing saves and unlocks.
- Every changed content type.
- Repeated game launches.
- Multiplayer with matching updated packages.
- Clean installation without the older package.

## 4. Rebuild the correct platform

Switch Unity to the release target and build into the mod's dedicated output folder. Verify `manifest.json` contains the expected Mod ID and new version.

Do not mix stale platform folders or files from another mod into the output.

## 5. Update the same Workshop item

Open the Workshop Publisher and select the rebuilt package. Confirm the existing Workshop Item ID is filled in, add a change note, and publish.

Never clear the ID unless you intentionally want a separate Workshop page.

## 6. Verify the update

Subscribe through Steam, wait for the download, and launch the game from a clean state. Confirm the new version loads and multiplayer accepts another player with the same update.

Keep a copy of the previous working upload until the update has passed testing.

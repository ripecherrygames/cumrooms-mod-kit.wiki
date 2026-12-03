# Building and Local Testing

Build only after Unity has finished compiling and the Console has no errors.

## 1. Select the target platform

Open **File → Build Settings** and switch to the same platform as the game build.

The current release target is **Windows x64**. AssetBundles are platform-specific even when the assets look identical.

## 2. Open the Mod Builder

Select **Cumrooms Mod Kit → Mod Builder** and enter:

- Mod name and author.
- Version.
- Description.
- Target game version.
- A dedicated output folder outside `Assets`.

The Stable Mod ID is generated once. Do not regenerate it when rebuilding or updating the same mod.

## 3. Select content

Enable the content types that belong to this package:

- Items
- Characters
- Levels
- Sex Animations

The number beside each type shows how many matching data assets the builder found anywhere under `Assets`.

## 4. Build

Click **Build Mod**. The builder validates the content, builds the active platform's bundles, copies `ModContent.dll` when scripts are used, and creates `manifest.json`.

A Windows package looks like:

```text
MyMod/
├── manifest.json
└── windows/
    └── bundles/
        ├── bundles
        ├── mod_<name>
        ├── scene_<name>
        └── ModContent.dll
```

Scene bundles and `ModContent.dll` appear only when required.

## 5. Check the manifest

`manifest.json` records the stable Mod ID, version, Unity version, Mod API version, target platform, content types, script assembly, and bundle name.

Do not edit it manually. Fix the source data and rebuild instead.

## 6. Copy to local testing

Set **Game Data Folder** in the Mod Builder, then click **Copy to Testing Folder**.

Windows game data folder:

```text
C:\Users\<Name>\AppData\LocalLow\Moon Loom Studio\Cumrooms
```

The resulting package is copied to:

```text
<Game Data Folder>/Mods/Testing/<ModName>/
```

## 7. Test a clean load

1. Remove older copies of the same mod from the testing folder.
2. Start the game from a clean main-menu launch.
3. Check the loaded-mod count and top-right error notifications.
4. Check the game log for `[ModManager]` messages.
5. Test every included content type.
6. Quit and launch again to test repeated loading.

## 8. Test scripted and multiplayer content

For scripted items, confirm `ModContent.dll` is present and test missing references, repeated equip/use cycles, and save reloads.

For multiplayer items, use a host and client with identical mod versions. Test spawning, physics, despawning, late joining, scene changes, and rejection when the mod lists differ.

Workshop levels are currently intended for single-player.

# Standalone Script Mods

Use the [experimental ModKit](https://github.com/ripecherrygames/cumrooms-mod-kit/tree/experimental) with Cumrooms V1.0.2.

## 1. Add your plugin

Create `Assets/ModContent/RoomPropsPlugin.cs` and paste this example. The game creates one instance of your plugin when it loads the mod.

```csharp
using Mods;
using UnityEngine;

public sealed class RoomPropsPlugin : ModPlugin
{
    public override void OnModLoad(ModContext context)
    {
        context.RegisterProceduralProp(new ModProceduralPropDefinition
        {
            id = "toy-car",
            builtInObjectId = "fun-car-toy-blue",
            spawnPointTags = new[] { "Floor" },
            weight = 1f,
            perRunLimit = 3
        });
    }

    public override void OnProceduralGenerationComplete(ModContext context, int seed)
    {
        Debug.Log($"{context.ModId} loaded {context.LevelName} with seed {seed} as {context.RunMode}.");
    }
}
```

Declare one concrete `ModPlugin` with a public parameterless constructor. Register procedural props during `OnModLoad`. A script-only package can request built-in prop IDs without shipping prefabs.

## 2. Export the package

1. Open **Cumrooms Mod Kit → Mod Builder**.
2. Fill in the name and author, and use target game version `V1.0.2`.
3. Select **Scripts** and turn off the asset content options.
4. Click **Build Mod**. The output folder contains `manifest.json` and `ModContent.dll`.
5. Copy that folder to your [local testing folder](Building-and-Local-Testing) and restart the game.

When shipping assets alongside scripts, select the asset categories you need. The builder includes the DLL with that target’s AssetBundles.

## Plugin callbacks

| Callback | When it runs |
|---|---|
| `OnModLoad(context)` | Once per game session, before the mod participates in generation |
| `OnLevelLoad(context)` | When a level becomes active, including the Office |
| `OnProceduralGenerationComplete(context, seed)` | After a generated layout is applied locally, using the host's layout on clients |
| `OnLevelUnload(context)` | When leaving the active level |
| `OnModUnload(context)` | When the game unloads the mod runtime |

`ModId` identifies the package. `LevelName` is the current scene name when a level is active. `RunMode` is `SinglePlayer`, `Host`, or `Client`. `OnModLoad` typically runs from the main menu before joining a co-op session. Use the level callbacks to check the role for that session.

Callback failures are logged with the mod ID. Registrations are removed when the mod runtime unloads. Use in-game role checks when a callback changes gameplay that should run only on the host.

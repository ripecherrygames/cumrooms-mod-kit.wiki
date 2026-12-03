# Item Scripting

Use a custom script when an item needs input, sound, animation, particles, or gameplay behavior.

## 1. Create the script

Create the file under `Assets/ModContent`. The file and class names should match.

```csharp
using Mods;
using UnityEngine;

public sealed class NoiseMaker : ModItemBehaviour
{
    [SerializeField] private AudioClip useSound;
    [SerializeField] private ParticleSystem particles;

    public override void OnEquip()
    {
        CumroomsAPI.ShowNotification("ITEM", "Noise Maker equipped");
    }

    private void Update()
    {
        if (!Input.GetMouseButtonDown(0)) return;

        CumroomsAPI.PlaySoundAt(useSound, transform.position);
        particles?.Play();
        CumroomsAPI.UseCurrentItem();
    }
}
```

Wait for Unity to compile before continuing.

## 2. Attach it to the hand prefab

1. Open the item's hand prefab.
2. Select the prefab root or the object that should control the behavior.
3. Add the custom component.
4. Assign its serialized references.
5. Save the prefab.

The Mod Builder records the script class and object references. The script is compiled into `ModContent.dll` and loaded before the prefab is instantiated in the game.

## 3. Use the item callbacks

`ModItemBehaviour` provides:

- `OnEquip()` when the item becomes active.
- `OnUnequip()` when the player switches away.
- Normal Unity methods such as `Update`, `OnEnable`, and trigger callbacks.

Use `CumroomsAPI` for game-controlled actions instead of searching for internal game objects.

Common calls include:

```csharp
CumroomsAPI.PlaySound(clip);
CumroomsAPI.ShowMessage("Message");
CumroomsAPI.ShowNotification("TITLE", "Description");
CumroomsAPI.ShakeCamera();
CumroomsAPI.GetClosestEnemyToPlayer();
CumroomsAPI.UseCurrentItem();
CumroomsAPI.UnequipCurrentItem();
```

## 4. Alternative: `ModItemScript`

`ModItemScript` is a plain C# item controller instead of a component attached to the prefab.

1. Derive a class from `ModItemScript`.
2. Enter its class name in the item's **Script Class** field.
3. Add `ModItemReferences` to the hand prefab when the script needs clips, transforms, an animator, particles, or other objects.
4. Access those references with `GetReferences()`.

Use either approach for one item controller. Avoid running the same action from multiple scripts.

## 5. Build and verify the DLL

Build the mod normally. A scripted package should contain:

```text
windows/bundles/ModContent.dll
```

If the DLL is missing, check that:

- The script is under `Assets/ModContent`.
- Unity has no compilation errors.
- The item references or contains the custom script.

`UnityEngine.Application.OpenURL` is not allowed in Workshop DLLs and causes the build to fail.

## 6. Test the item

Test equip, use, unequip, switching items, repeated uses, and loading a saved game. Check the Unity Console and game log for missing references or script exceptions.

## Next step

Continue with [Multiplayer Items](Multiplayer-Items) when other players must see the item's actions or spawned objects.

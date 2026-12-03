# Creating Items

This guide creates a basic holdable item. Custom behavior and multiplayer scripting are covered separately.

## 1. Create an item folder

Create a folder for the mod under `Assets`:

```text
Assets/MyMod/Items/MyItem/
```

Keep the model, textures, icons, prefab, and item data asset together.

## 2. Import the model

Drag the model and its textures into the item folder.

1. Add the model to a new GameObject in a scene.
2. Assign its materials and textures.
3. Keep the model close to a normal real-world scale.
4. Drag the finished GameObject back into the Project window to create a prefab.

The prefab root's local position and rotation become its hand offsets. Adjust the prefab root if it appears rotated or too far from the player's hand.

## 3. Prepare the icons

Import the normal and inactive inventory icons.

For each image:

1. Select it in the Project window.
2. Set **Texture Type** to **Sprite (2D and UI)**.
3. Click **Apply**.

The inactive image is normally a darker or desaturated version of the normal icon.

## 4. Create the item data

Right-click inside the item folder and select:

**Create → Cumrooms Mod Kit → Item**

Fill in these fields:

| Field | Purpose |
|---|---|
| **Item Name** | Unique internal and display name |
| **Item Description** | Text shown in the shop or inventory |
| **Item Image** | Normal icon |
| **Item Image Inactive** | Locked or inactive icon |
| **Item Price** | Shop price |
| **Fetish Item** | Hides the item when fetish content is disabled |
| **Takes Inventory Space** | Controls whether it occupies an inventory slot |
| **Unlockable Type** | Use `No` for a normal holdable item |
| **Hand Prefab** | Prefab displayed in the player's hand |

Content names must be unique. Do not reuse the name of a built-in item or another item in the same mod.

## 5. Leave optional scripting fields empty

For a visual-only item:

- Leave **Multiplayer Spawnables** empty.
- Leave **Script Class** empty.

Those fields are used when an item performs actions, creates objects, or sends multiplayer events.

## 6. Validate the item

Open **Cumrooms Mod Kit → Mod Builder**.

The item count should include the new asset. Enable **Items**, enter the required mod information, and choose a separate output folder.

Click **Build Mod**. The builder reports missing names, prefabs, invalid network spawnables, and duplicate content before creating the package.

## 7. Check it in the game

Copy the built mod into the game's `Mods/Testing` folder. Start Cumrooms and confirm:

- The mod loads without an error notification.
- The item appears with the correct name, description, price, and icons.
- The item can be equipped.
- Its position, rotation, and scale look correct in both hands.

If the hand placement is wrong, adjust the prefab root transform, rebuild, and test again.

## Next step

The next guide will add item behavior with `ModItemBehaviour`, `ModItemScript`, and the Cumrooms API.

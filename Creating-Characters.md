# Creating Characters

Custom character assets define an enemy character that the game can spawn and configure at runtime.

## 1. Prepare the model

Import the model, materials, textures, rig, and animations into one mod folder.

Before creating the prefab:

1. Confirm the character faces Unity's forward direction.
2. Confirm its scale matches the game world.
3. Configure the rig and animation clips in the model importer.
4. Add an `Animator` with the required animation controller.
5. Add colliders only where gameplay requires them.

## 2. Create the prefab

Place the configured model in a scene and create these child transforms:

- **Detection Point** at eye or contact-ray height, facing forward.
- **Death Camera** at the camera position used during the defeat animation.
- **Head** assigned to the head bone for look-at behavior.

Drag the completed character into the Project window to create a prefab.

## 3. Add Character Config

Add **Cumrooms Mod Kit → Character Config** to the prefab root.

Configure:

- NavMesh speed, acceleration, turning, radius, height, and stopping distance.
- Field-of-view radius and angle.
- Footstep hearing, teleporting, light behavior, and other AI options.
- Detection Point, Death Camera, and Head.
- Footstep and spotted audio.

Use the Scene gizmos to check the navigation cylinder, detection point, and view distance.

## 4. Configure optional skins

Add entries under **Skin Classes** only when the character has selectable variants.

Each skin can enable or disable objects, apply blend shapes, replace materials, and provide an icon and description. Keep at least one complete default appearance when using skins.

Use **Censor Objects** for objects that should be enabled by the game's censor mode.

## 5. Create the character data

Right-click in the character folder and select:

**Create → Cumrooms Mod Kit → Character**

Assign:

- A unique character name.
- Description and portrait images.
- Price and fetish-content setting.
- The configured character prefab.

## 6. Build and test

Enable **Characters** in the Mod Builder and build the package.

Test the character in a level with a valid NavMesh and verify:

- Correct model, materials, scale, and animations.
- Patrol and chase movement.
- Detection direction and range.
- Footsteps and spotted audio.
- Defeat animation and death-camera placement.
- Optional skins and censor objects.

If the game reports that `ModCharacterConfig` is missing, confirm the component is on the prefab root assigned to `ModCharacterData`.

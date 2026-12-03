# Sex Animations

Sex animation mods add new choices for a compatible built-in or custom character.

## 1. Prepare the animation

Import the character models, animation clips, materials, and textures into one mod folder. Confirm the clips use the correct rigs and play correctly in Unity before creating the prefab.

Keep both characters aligned around the prefab origin. The game positions the complete animation prefab at the active sex-scene location.

## 2. Build the prefab hierarchy

The ModKit supports two layouts.

### Single-character animation

Put the `Animator` on the prefab root.

### Paired animation

The root's direct child order is required:

```text
Animation Root
├── 0: Female Animator
├── 1: Male Animator
└── 2: Camera Parent
```

The camera parent must always be child index `2`. Position it where the game camera should attach during the animation.

## 3. Create the animation data

Right-click in the animation folder and select:

**Create → Cumrooms Mod Kit → Sex Animation**

Assign:

| Field | Purpose |
|---|---|
| **Animation Name** | Unique name displayed in the selector |
| **Animation Prefab** | Configured animation hierarchy |
| **Preview Sprite** | Selector thumbnail |
| **Compatible Character** | Character that can use this animation |
| **Required Horny Level** | Minimum level; `0` is always available |

For built-in characters, use the supported name such as `Kar` or `Darling`. For a mod character, use the exact enemy prefab name.

## 4. Check the animation

Preview the prefab in Unity and verify:

- Both characters begin aligned.
- The clips have matching duration and loop settings.
- Feet and body parts do not drift unexpectedly.
- The camera parent does not clip through either model.
- Required materials and textures are project assets.

## 5. Build and test

Enable **Sex Animations** in the Mod Builder. After loading the mod in Cumrooms, spray and select the compatible character and confirm the new animation appears.

Test starting, camera placement, completion, orgasm transition, and returning control to the player. Also test an incompatible character to confirm the animation is not offered.

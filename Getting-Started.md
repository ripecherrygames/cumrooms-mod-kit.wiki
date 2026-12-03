# Getting Started

This guide prepares a clean Cumrooms ModKit installation.

## 1. Install Unity

Install Unity Hub, then install **Unity 2022.3.62f2**.

During installation, add **Windows Build Support (Mono)**. The game currently targets Windows x64, and AssetBundles must be built for the same platform as the game.

Do not use a newer or older Unity version. The game rejects AssetBundles built with a different version.

## 2. Download the ModKit

Clone the repository:

```bash
git clone https://github.com/ripecherrygames/cumrooms-mod-kit.git
```

You can also use GitHub's **Code → Download ZIP** option and extract it.

## 3. Add it to Unity Hub

1. Open Unity Hub.
2. Select **Add → Add project from disk**.
3. Select the `cumrooms-mod-kit` folder.
4. Confirm Unity 2022.3.62f2 is selected.
5. Open the project.

The first import can take several minutes. Wait until Unity finishes importing and compiling before continuing.

## 4. Check the project

In Unity's top menu, confirm these entries exist:

- **Cumrooms Mod Kit → Mod Builder**
- **Cumrooms Mod Kit → Workshop Publisher**

If they are missing, open **Window → General → Console** and fix any compilation or package errors first.

## 5. Keep your content organized

Create a folder under `Assets` for your mod:

```text
Assets/
├── CumroomsModKit/       # Do not modify
├── ModContent/           # Custom C# scripts
└── MyMod/                # Models, textures, prefabs, scenes and data assets
```

Do not place generated builds inside `Assets`. Choose a separate output folder when using the Mod Builder.

## Next step

The next guide will cover creating a holdable item and its `ModItemData` asset.

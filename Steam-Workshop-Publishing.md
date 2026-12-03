# Steam Workshop Publishing

Build and test the complete mod locally before uploading it.

## 1. Prepare Steam

1. Start Steam and sign in to the publishing account.
2. Confirm `steam_appid.txt` exists in the ModKit root.
3. Open **Cumrooms Mod Kit → Workshop Publisher**.

If Steam initialization fails, restart Steam and reopen the publisher window.

## 2. Select the package

Choose the built mod folder containing `manifest.json`. Do not select its `windows` or `bundles` subfolder.

The publisher validates the manifest schema, Mod API version, and stable Mod ID before uploading.

## 3. Fill in Workshop information

- **Title** is required.
- **Description** explains what the mod contains.
- **Visibility** defaults to Private for new uploads.
- **Preview Image** should be a clear square PNG.
- **Change Note** describes this upload.

Scripted mods display a warning because subscribers run `ModContent.dll` with the same operating-system permissions as the game.

## 4. Create a new Workshop item

Leave **Workshop Item ID** empty and click **Publish to Workshop**.

The publisher creates the item, stores its ID for the current stable Mod ID, copies the package to a Steam-readable temporary folder, and uploads it.

Record the Workshop Item ID after a successful upload.

## 5. Accept the legal agreement

Steam may create the item but require the Workshop legal agreement before accepting content.

1. Use the agreement button shown by the publisher.
2. Accept the agreement in the browser.
3. Return to Unity.
4. Click Publish again.

## 6. Update an existing item

Select the newly built package and confirm the existing Workshop Item ID is present. Enter a useful change note, then publish.

Never leave the ID empty for an update or Steam will create a separate Workshop item.

## 7. Use SteamCMD only as fallback

If Steam reports `no workshop depot found` or the normal upload path fails, enter the SteamCMD username and choose **Upload via SteamCMD**.

SteamCMD may request the account password and Steam Guard code in its terminal. Do not store credentials in the Unity project or mod package.

## 8. Verify on Steam

Open the Workshop page and confirm:

- Title, description, preview, visibility, and tags.
- The correct package version was uploaded.
- Required content warnings are set.
- Subscribing downloads the mod.
- A clean game launch loads it without errors.

Keep new items Private or Friends Only until the published build has been tested through an actual Steam subscription.

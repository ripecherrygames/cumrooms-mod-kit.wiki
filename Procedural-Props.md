# Procedural Props

Use the [experimental ModKit](https://github.com/ripecherrygames/cumrooms-mod-kit/tree/experimental) with Cumrooms V1.0.2. Procedural props can appear in the generated layouts for Level 0, the Fun Rooms, and the Poolrooms.

## 1. Make a prefab

Create a small prop prefab with a renderer and a collider that fits its shape. For a first test, use a small crate. Keep the collider and visuals within the same footprint and leave enough space for players to pass.

## 2. Create the prop asset

In the Project window, choose **Create → Cumrooms Mod Kit → Procedural Prop**. Expand **Definition** and set these fields.

| Field | Example |
|---|---|
| ID | `floor-crate` |
| Prefab | Your crate prefab |
| Built In Object Id | Leave empty when using a prefab |
| Spawn Point Tags | `Floor` |
| Weight | `1` |
| Per Run Limit | `4` |

Keep the ID the same when you update the mod. Weight is relative to the other eligible props at that point. The limit is a maximum, and a point may be skipped if there is no clear space.

You can also leave **Prefab** empty and set **Built In Object Id** to `fun-car-toy-blue` or `fun-chair-blue`. Those IDs are available on all three base-game profiles.

## 3. Export and test

1. Switch the ModKit build target to Windows x64.
2. Open **Cumrooms Mod Kit → Mod Builder** and select **Procedural Props**.
3. Build the package and copy it to your [local testing folder](Building-and-Local-Testing).
4. Start a generated level. Use a few runs to check the prop can appear and the layout stays traversable.

Level profiles opt in to Workshop placements. They can provide floor points automatically or use authored **Room Decoration Point** markers. A marker can specify tags such as `Floor` or `Desk`. Its group is used when the tag list is empty, with `Floor` as the default.

In co-op, the host selects and places the props. Players need the matching mod list to join. The layout snapshot carries the host’s placements to clients.

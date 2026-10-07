Local packs let you use your own models without uploading them anywhere. They live exclusively on your machine, and you don't need the Custom Model Hub switched on to utilize this feature.

## What a pack is

A pack is a folder holding:

| File | |
|---|---|
| `bundle.dat` | The models, compiled by `generateAssets`. Required. |
| `pack.json` | Its name, author, description, version, license and tags. Optional: without it, the pack is named after its folder. |

Packs are built from `.glb` files with the plugin's authoring tools. See [[Contributing]] for setting them up, and for how to make and edit models.

## 1. Build the pack

Put your `.glb` files and a `models.json` in a folder. Give the manifest a `pack` block:

```json
{
  "pack": {
    "id": "my-mole",
    "name": "My mole",
    "author": "You",
    "version": "1.0",
    "description": "A Giant Mole in a party hat.",
    "tags": ["moles"]
  },
  "models": [
    {
      "name": "Giant Mole",
      "glb": "giant-mole.glb",
      "meshId": 1005779,
      "rigId": 1005779,
      "npcIds": [5779],
      "scaleXZ": 118,
      "scaleY": 118,
      "animations": { "idle": 3309, "walk": 3313 }
    }
  ]
}
```

The pack `id` may only use lowercase letters, digits and hyphens. Then, from the plugin's source folder, run:

```
./gradlew generateAssets -PassetsDir=<your folder> -PpackOut
```

It ends with `Wrote ...build/packs/my-mole/bundle.dat` and `.../pack.json`. Give `-PpackOut` a directory, as in `-PpackOut=<dir>`, to write somewhere else. Nothing is written if anything is wrong with your models; each problem is listed instead.

## 2. Add it to the plugin

In the side panel, choose **Import pack...** and pick the pack's folder, the one holding `bundle.dat`. The pack is checked first: if it won't load, it isn't copied, and the reason is shown in red. Otherwise it's copied into the plugin's local packs folder and appears straight away as a **Local** pack.

| System | Local packs folder |
|---|---|
| Windows | `%USERPROFILE%\.runelite\plugin-data\custom-npc-models\local\` |
| macOS and Linux | `~/.runelite/plugin-data/custom-npc-models/local/` |

The imported folder is named after the pack's id, or its folder's name if it has no id, in lowercase, with anything but letters, digits, `-` and `_` turned into `-`. An import never overwrites a pack that's already there.

You can also copy a pack folder into `local` yourself, then choose **Refresh** in the panel. Folder names may use letters, digits, spaces, `.`, `-` and `_`, but may not start or end with a dot or a space, or be a name Windows reserves, such as `con` or `aux`.

## 3. Use it

- Switch the pack, or single models in it, on or off in the panel.
- If another pack also has a model for one of your NPCs, move yours above it with the ▲ button.
- To **update** a local pack, choose **Remove** on its card, then import the new build.
- To **remove** one, choose **Remove** on its card. Its folder is deleted. You can also delete the
  folder yourself and choose **Refresh**.

## Things to know

- NPCs from the Inferno, the Fight Caves and the other wave-based minigames are never swapped. See [NPCs that are never swapped](Home#npcs-that-are-never-swapped). A local pack can't change that: the plugin skips those NPCs, and `generateAssets` refuses to build a pack that names them.
- **Models built from `exportGltf` output are Jagex geometry.** Using one in your own local folder is fine, and so is submitting it to the hub (see [[Contributing]]). Don't share it anywhere else.
- A pack larger than 16 MiB won't load.

## For developers: the dev bundle

If you're working from the plugin's source, you don't need a pack at all.
`./gradlew generateAssets -PassetsDir=<dir> -Pdev` writes the development bundle, which
`./gradlew run` loads as the **Dev** pack, above every other pack by default. Restart `./gradlew run` after each rebuild, because the dev bundle is read when the client starts. See [[Contributing]].
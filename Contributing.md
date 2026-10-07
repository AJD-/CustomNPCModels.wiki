Contributions come in two kinds: **models**, published as hub packs, and **code** for the plugin itself.

## The one rule about models

**Anything made from `exportGltf` output is Jagex geometry.** That includes an export recolored in `paintGltf` or edited in Blender. It's fine for your own testing, locally or in the dev bundle, but it can **never** be committed to this repository or shipped in the plugin itself. It **may** be submitted to the Custom Model Hub, because hub packs are opt-in: players have to switch the hub on and install the pack. The same opt-in precedent covers Retro NPC Swapper, which draws the game's own old models.

Two safeguards help with this:

- Exports default to the gitignored `build/gltf/` folder.
- `assets-dev/` and the dev bundle are gitignored.

Never build an export **without `-Pdev`** or `-PpackOut`. Otherwise it's written into the shipped bundle at `src/main/resources/com/customnpcmodels/custom-assets.dat`, which goes into the plugin jar. If that happens, delete that file.

## Setting up

- Java 11 or later and Git. The Gradle wrapper fetches everything else.
- Some tools read the live game cache, for sequence timings and exports. They look in `~/.runelite/jagexcache/oldschool/LIVE`, so run RuneLite once first, or pass `-PcacheDir=<path>`.
- `./gradlew test` runs the tests. Tests that need the live cache are skipped when there isn't one.

## Authoring tools

| Task | What it does |
|---|---|
| `./gradlew dumpNpcDefinitions -Pnpc=<ids or name>` | Prints NPC definitions: model parts, scale, recolors, the standing and walking sequences and their frame counts. |
| `./gradlew exportGltf -Pnpc=<id> [-Pseqs=a,b] [-Pout=dir]` | Exports an NPC as a `.glb` with its rig and animations, plus a `models.json` entry. **Jagex geometry.** Blacklisted NPCs export without a manifest entry. |
| `./gradlew paintGltf [-Pglb=file]` | Paints face colors on a `.glb`, lit as in game. Keeps the original as `<file>.bak`. |
| `./gradlew viewAnimations [-Pglb=file]` | Plays a `.glb`'s animations exactly as the game will draw them. |
| `./gradlew retargetGltf -Pglb=file -Pmap=mapping.json -Pout=file` | Puts a `.glb`'s animations on another NPC's sequences, fitted to each sequence's length by `stretch`, `loop` or `hold`. See the README. |
| `./gradlew compareGltf -Pnpc=<id> -Pglb=file` | Reports how far a `.glb` has moved from the NPC it was exported from. |
| `./gradlew generateAssets -PassetsDir=dir -Pdev` | Builds the dev bundle, which `./gradlew run` loads as the **Dev** pack, above every other pack by default. |
| `./gradlew generateAssets -PassetsDir=dir -PpackOut[=out]` | Builds a pack: `bundle.dat` and `pack.json`. |
| `./gradlew run` | Starts RuneLite with the plugin, in developer mode with debug logging. Log in as described in [Using Jagex Accounts](https://github.com/runelite/runelite/wiki/Using-Jagex-Accounts). |
| `./gradlew writeBlacklistFixture` | Writes a pack of the dev bundle's models that also binds TzKal-Zuk, to check in game that the plugin refuses it. Needs a dev bundle first. |
| `./gradlew serveHubFixture [-Prevision=2]` | Serves a test hub, built from the dev bundle, on `localhost:8765`. Needs a dev bundle first. Pair it with `./gradlew run -PhubUrl=http://localhost:8765/`. |

The README's **Authoring Custom Assets** section walks through a first edit, from export to seeing it in game.

## What a .glb must look like

- **Mesh and rig ids** are synthetic. Keep them at 1,000,000 or above, and stable across rebuilds: the side panel remembers models by their first mesh id.
- **Each model needs its own `rigId`.** Clips are keyed by rig and sequence, so two models can animate the same sequence. A model with no skin has no rig and is drawn in its rest pose.
- **An animation stands in for one live sequence** and is sampled at exactly its frames. One model can't map two animations to the same sequence.
- **The game's animations aren't changed.** An action with no clip holds the movement pose.
- **Colors are per face.** They come from `COLOR_0`, and a face takes the average of its three corners. Alpha is transparency. Textures aren't supported.
- **The file** is a single binary `.glb`, with one skin at most, no sparse accessors, no interleaved buffer views, and no required extensions such as Draco or quantization.
- **Each vertex belongs to one bone.** The heaviest weight wins.
- **Animations** use step or linear interpolation. Bones can translate, rotate and scale, but scale is only exact along the model's own axes.
- **Units** are 1 metre to 1 tile, +Y up. The pipeline converts to the engine's 128 units per tile.

## Blender settings

Tested with Blender 5.2. With any of these wrong, the file still converts, but it comes out wrong without saying so.

- Set **Output > Frame Rate** to **50 fps before importing**. A game tick is 0.02 s, so every key lands on a whole frame.
- **Import:** *Merge Vertices* off, *Disable Bone Shape* on. To see colors in the viewport, use **Material Preview**, or set Solid shading's *Color* to **Attribute**.
- **Editing:** move vertices through their `group_N` vertex groups. Recolor in Vertex Paint with face selection masking, filling whole faces, or use `paintGltf` afterwards. Keep each `part_NN_model_<id>` a separate object.
- **Export** as glTF Binary with:
  - *Data > Mesh > Attributes* on
  - *Data > Mesh > Use Vertex Color* **Active**
  - *Include > Custom Properties* on
  - *Animation > Animation Mode* **Actions**
  - *Animation > Always Sample Animations* off
  - *Draco Mesh Compression* off

Then check the result with `compareGltf` and `viewAnimations` before building it.

## When generateAssets refuses

Nothing is written, and every problem is listed. The common ones:

| Problem | Fix |
|---|---|
| `NPC <id> is in <content> and can never be swapped` | Remove that NPC from `npcIds`. See [NPCs that are never swapped](Home#npcs-that-are-never-swapped). |
| `names no NPCs`, `has mesh id 0`, `... does not exist` | Fill in `npcIds`, set a `meshId` of 1,000,000 or more, and check the `glb` file name. |
| `... is not a frame-based live sequence` | The sequence doesn't exist in the live cache, or is a newer skeletal one, which isn't supported. |
| `has N frames, but live sequence ... has M` | The game updated the sequence. Rebuild against the current cache. |
| `maps two animations to sequence N` | One model can answer for a sequence once. |
| `has N vertices / faces, past the ... ceiling` | The model is too big for the renderer: 6,500 vertices and 8,192 faces at most, including every part merged together. |

Some problems are only warnings, and the bundle is still written:

- a significant bone weight was discarded
- scaling along a rotated axis (shear) was approximated
- `Joint for group N sits ... from the centroid`, which is expected if you moved those vertices on purpose
- a joined mesh dropped per-face render types and priorities
- vertices were welded by position

`compareGltf` shows them before you build, and so does `viewAnimations`, under **Conversion report**.

## Submitting a pack to the hub

The Custom Model Hub is a separate GitHub repository, `AJD-/custom-model-hub`, laid out like the Resource Packs hub. Each pack lives on its own branch, and a manifest is built from them automatically.

### What a pack branch holds

Each pack is on a branch named `pack-<id>`. Its files sit at the branch root:

| File | |
|---|---|
| `pack.json` | `id`, `name`, `author`, `description`, `version`, `license`, `tags`, and the `models` list, all as `generateAssets -PpackOut` writes them |
| `bundle.dat` | Built with `generateAssets -PpackOut`. At most 16 MiB. |
| `icon.png` | Optional. A real PNG, ideally 128 × 128. At most 512 pixels a side and 256 KiB, or it isn't shown. |
| `README.md` | What the pack changes, with screenshots if you like. |
| `LICENSE` | The license your models are published under. |
| `source/models.json` and `source/*.glb` | The source the bundle was built from, so it can be reviewed and rebuilt. Each `source/<name>.retarget.json` beside a `source/<name>.glb` is run through `retargetGltf` first, into `source/<name>-retargeted.glb`. |
| `notes/` | Optional. Anything that explains the pack, such as renders or the scripts behind its choices. It isn't built. |

The pack `id` is lowercase letters, digits and hyphens. It may not start with `dl-` or be a name Windows reserves.

### How to submit

1. Fork the hub repository with all branches, and check out `pack-empty`.
2. Create a branch `pack-<your id>`, add the files above, and push it. Don't change `.github/`.
3. Open a pull request against `pack-empty`.

A maintainer reviews it, and CI checks it. Once accepted, the pack gets its own `pack-<id>` branch and appears in the manifest. To update a pack, open a pull request against its `pack-<id>` branch with the rebuilt files and a new `version`.

### Review rules

- **Your own work, or the game's own.** Packs made from `exportGltf` output (recolored, edited, retargeted) are accepted, and their README must say what they were made from. Nothing from another game, and nothing of someone else's without their permission.
- **Jagex assets stay Jagex's.** A pack's license may cover only its own work. Packs that use game assets carry this notice in their README and LICENSE: "This is not affiliated with, authorized, maintained, or endorsed by Jagex. Old School RuneScape and all associated visual assets, trademarks, and copyrights are the sole property of Jagex."
- **No adult content.**
- **No blacklisted NPCs.**
- CI rebuilds `bundle.dat` from `source/` against the newest Old School live cache in the OpenRS2 archive, and requires it to match once decompressed, with `pack.json` matching as JSON. It also checks the layout, the size and the icon. Files that look like cache exports (`_RS_VERTEX` or `_RS_HSL` attributes, `group_N` joints, `part_NN_model_<id>` meshes, or the exporter's own generator string) are noted in the check's summary so the reviewer can confirm the README says so. They aren't refused.

### The manifest (for maintainers)

The `manifest` branch holds `manifest.json`, which a GitHub Action regenerates from the pack branches. The plugin reads it from `https://raw.githubusercontent.com/AJD-/custom-model-hub/manifest/manifest.json`, and each pack's files from `.../<commit>/bundle.dat` and `.../<commit>/icon.png`. It's an array of entries:

```json
[
  {
    "id": "my-mole",
    "name": "My mole",
    "author": "You",
    "description": "A Giant Mole in a party hat.",
    "version": "1.0",
    "license": "CC-BY-4.0",
    "tags": ["moles"],
    "formatVersion": 3,
    "commit": "<40-character commit hash of the pack branch>",
    "size": 13589,
    "sha256": "<SHA-256 of bundle.dat, lowercase hex>",
    "hasIcon": true,
    "repo": "https://github.com/AJD-/custom-model-hub/tree/pack-my-mole",
    "models": [{ "key": 1005779, "name": "Giant Mole", "npcIds": [5779] }]
  }
]
```

The plugin skips an entry that is empty, whose `id`, `name`, `commit`, `sha256` or `size` is missing or malformed (`size` must be 1 byte to 16 MiB), whose `id` can't be a folder name, or whose `id` repeats an earlier entry's. It lists an entry whose `formatVersion` isn't its own without letting it be installed, and only links a `repo` on `https://github.com/`. `models` is copied from the pack's `pack.json`.

## Contributing code

- Follow the rules in `AGENTS.md`. The plugin is on the RuneLite Plugin Hub, so its rules apply:
  - Java 11.
  - No reflection.
  - Nothing blocking on the client thread.
  - All file access through RuneLite's `Filepath`.
  - The injected `OkHttpClient` and `Gson`.
- Keep the blacklist and the "no network while the hub is off" guarantee intact.
- Add tests with your change, and run `./gradlew test`.
- Nobody but you can check the plugin in game. Say what you tested there in the pull request. Never
  automate game input to test.
- Keep reformatting out of feature commits.
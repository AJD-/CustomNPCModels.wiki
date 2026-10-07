## Nothing changes in game

- **Neither `GPU` nor `117 HD` is on.** One of them has to be rendering. With 117 HD, its **Legacy renderer** option must be off.
- **Another plugin holds the renderer.** A Retro NPC Swapper older than 2.3.0, or another plugin that replaces models, can't share it. This plugin steps aside whenever something it doesn't recognize holds the renderer, whichever started first. Update or turn off the other one.
- **You're on a PvP world or in the Wilderness.** Custom models are off there by default. See **Safety** in the plugin's settings.
- **The pack or model is switched off, or another pack is drawn instead.** Check the side panel. A model another pack takes priority over says **Overridden by** that pack. Move yours up.
- **The NPC has another id.** Many NPCs have several ids, for example when they change form. The model's `npcIds` must include the one you're looking at.

## An NPC is never swapped

If the panel says **Never swapped** or **Some NPCs never swapped** for a model, those NPCs are from the Inferno, the Fight Caves, the TzHaar fight pits, TzHaar-Ket-Rak's challenges, the Fortis Colosseum, or a Deadman copy of one. That's intentional, and there's no way to turn it off. (Sorry!) See [NPCs that are never swapped](Home#npcs-that-are-never-swapped).

## A pack says "Could not be read"

The pack is skipped, its checkbox is shown off, and the rest still load. The message says why:

| Message | What to do |
|---|---|
| `Not in GZIP format` | `bundle.dat` isn't a pack. It may be a different file with the same name. |
| `Unexpected end of ZLIB input stream` or `java.io.EOFException` | `bundle.dat` is cut short, for example by a copy that didn't finish. Copy or build it again. |
| `Custom NPC model bundle is version 2, this build reads version 3 - regenerate it` | It was built by an older version of the tools. Rebuild it with `generateAssets`, including the dev bundle. |
| `The pack has no bundle.dat` | The folder is missing its `bundle.dat`. |
| `bundle.dat is ... MiB, past the 16 MiB limit` | The pack is too large to load. |
| `pack.json could not be read` | `pack.json` isn't valid, or doesn't match the expected layout (for example `tags` must be a list). |
| `Pack folder names may only use ...` | Rename the folder. See [[Using Custom Models Without the Hub]]. |

## Import pack... says the pack is already installed

Imports never overwrite. Choose **Remove** on that pack's card, then import again.

## The hub isn't listed, or won't load

- **The hub is off.** Switch on `Enable Custom Model Hub` in the plugin's settings. Until then the panel only shows a note, and nothing is fetched.
- **GitHub can't be reached.** The panel shows the error with a **Retry** button.
- **A pack says it was built for a different version of the plugin.** It can't be installed. Updating the plugin may fix this. If it doesn't, the pack needs rebuilding for the current plugin.
- **An install fails its checksum.** The download didn't match what the hub listed, so nothing was saved. Try again later.
- **Something looks stuck.** Close RuneLite and delete `.runelite/plugin-data/custom-npc-models/hub/`. That removes every installed hub pack, and you can install them again.

## Retro NPC Swapper

Retro NPC Swapper 2.3.0 and later runs alongside this plugin and leaves every NPC this plugin has a model for alone. When you switch off one of this plugin's models, Retro can take that NPC back. Turn on `Fix Interact Highlight outlines` in only one of the two plugins, never both.

## Interact Highlight outlines look wrong

Turn on `Fix Interact Highlight outlines` under **Compatibility**. While it's on, this plugin draws Interact Highlight's NPC hover and interact outlines around the custom model, using that plugin's own colors. Interact Highlight's own two NPC options are turned off meanwhile, and restored when this plugin stops.

## Reading the log

The plugin explains its decisions in RuneLite's log:

| System | Log file |
|---|---|
| Windows | `%USERPROFILE%\.runelite\logs\client.log` |
| macOS and Linux | `~/.runelite/logs/client.log` |

Most of these lines are debug messages, which RuneLite only writes when started with `--debug`. On Windows, open the **RuneLite (configure)** tool and add `--debug` to the client arguments. `./gradlew run` always has it on. Useful lines:

| Logged | Meaning |
|---|---|
| `Attached custom draw callbacks over ...` | The plugin is drawing. If this is missing, neither GPU nor 117 HD is on. |
| `Draw callbacks held by unsupported renderer <class>` | Another renderer, or an old Retro NPC Swapper, holds the slot. |
| `Custom NPC models loaded: ModelCatalog{npcs=..., conflicts=..., blocked=...}` | How many NPCs have a model, how many models another pack overrode, and how many are never swapped. |
| `Custom NPC model pack '<id>' could not be read: <reason>` | See the table above. |
| `Built custom model '<name>' from pack <id> for NPC id <id>` | That NPC is being drawn with that model. |
| `NPC <id> (<content>) is never swapped; dropping it from '<name>' in pack <id>` | Intentional; see above. |
| `Custom Model Hub list failed: <reason>` | The hub couldn't be reached. |

## Reporting a problem

[Open an issue](https://github.com/AJD-/CustomNPCModels/issues). Please keep to one problem per issue,
and include:

- what you expected and what happened
- the pack and the NPC, with its id
- whether GPU or 117 HD is on, and which other model plugins are
- the relevant lines from `client.log`
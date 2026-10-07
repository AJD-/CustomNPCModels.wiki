**Custom NPC Models** is a RuneLite plugin that replaces NPC models with custom-authored ones: original geometry, rigs and animation clips, modeled in Blender and compiled into **packs**. The game's own animations keep playing, and only the geometry they move is different. Clickboxes are unchanged from vanilla models, so be aware that any custom models you use may not be 1:1 with their clickbox.

## Requirements

- **The `GPU` or `117 HD` plugin must be on.** Models are swapped as the scene is drawn, so nothing changes while neither is rendering. 117 HD's **Legacy renderer** option isn't supported.
- **Retro NPC Swapper** 2.3.0 and later runs alongside this plugin. Any NPC this plugin has a model for is left to it. Older versions of Retro can't share the renderer.

## Where models come from

Open the plugin's button in the RuneLite sidebar to see every pack it found. There are up to three
kinds:

- **Built-in**: models shipped inside the plugin itself, when a release includes any. The current release ships "Toaster Rock Crabs".
- **Hub**: packs from the Custom Model Hub, a collection of reviewed, original packs hosted on GitHub. The hub is **off by default**. See [the Custom Model Hub](#the-custom-model-hub) below.
- **Local**: packs you add yourself, to try your own models. These supplement the reviewed packs above and never leave your machine. See [[Using Custom Models Without the Hub]].

From the panel you can switch a whole pack, or single models in it, on or off, and move packs up or down. Where two packs have a model for the same NPC, the higher one is drawn, and the lower one will state which pack overrides it. What you switch off is remembered per RuneLite profile. Anything new starts switched on.

## The Custom Model Hub

Switch on `Enable Custom Model Hub` in the plugin's settings, under **Custom Model Hub**. It contacts GitHub, which means sending it your IP address, and RuneLite asks you to confirm that first. While it's off, the plugin makes no network requests at all.

With the hub on, its packs are listed in the side panel below your own. You can **Install** one, **Update** it when the hub has a newer build, or **Remove** it. Every download is checked against the size and checksum the hub lists before anything is saved. Installed hub packs are kept in `.runelite/plugin-data/custom-npc-models/hub/`. The plugin manages that folder, so don't edit it by hand.

## NPCs that are never swapped

Jagex's rules for third-party clients forbid anything that adds visual indicators of boss mechanics, and name wave-based minigames explicitly. So these NPCs **always** keep their own models, whatever a pack says:
- the monsters, healers and hazards of **the Inferno** (TzKal-Zuk, JalTok-Jad, the Jal- waves, the Ancestral Glyph and the pillars), **the Fight Caves** and the **TzHaar fight pits**
- **TzHaar-Ket-Rak's challenges** (JalTok-Jad and its healers)
- **the Fortis Colosseum** (every wave, Sol Heredit, the modifiers, totems and pillars)
- the **Deadman** copies of all of the above

The NPCs that start each minigame, spectators and pets aren't included. The list is fixed in the plugin, with no setting to change it. A pack that names one of these NPCs still loads, but that NPC is skipped, and the side panel says so.

## Safety settings

Custom models are switched off on **PvP worlds** and in the **Wilderness** by default. Both can be changed under **Safety** in the plugin's settings.

## More

- [[Using Custom Models Without the Hub]]
- [[Troubleshooting]]
- [[Contributing]]

Found a bug, or want a feature? [Open an issue](https://github.com/AJD-/CustomNPCModels/issues).
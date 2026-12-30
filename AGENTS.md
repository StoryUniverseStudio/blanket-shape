# Blanket shape: notes for AI agents

One geometry nodes effect for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Blanket shape.blend` | The effect, in a node group called `Blanket shape`. **This is the master** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **The roll** lies along X, with its loose edge on the +Y side.
- **Over a horse:** the head is towards +X. The back has the same shape as in [Saddle](https://github.com/StoryUniverseStudio/saddle), so change both together.
- **Tie place and Tie squeeze** only affect the roll. They pull it in where ties would go.
- **Thickness isn't read from the sheet.** If it's too small, the layers cut through each other.

## Change it

Edit the node group in the Blender file. Keep setting and attribute names the same. Then follow the shared guide.

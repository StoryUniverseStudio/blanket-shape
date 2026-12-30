# Blanket shape

A Blender effect that folds or rolls up a flat blanket, or lays it over a horse.

![A rolled blanket, a folded one, and two shaped to lie over a horse](images/preview.jpg)

- **Really folded and rolled:** every layer is there
- **Four shapes:** folded, rolled, and over a horse in one layer or four
- **Never too neat:** uneven layers and edges, different for each seed
- **CC0:** free for anything, with no credit needed

## Quick start

1. Append the node group **Blanket shape** from `Blanket shape.blend`.
2. Make a flat blanket lying on the XY plane, with its middle at 0. [Cloth sheet](https://github.com/StoryUniverseStudio/cloth-sheet) is made for this.
3. Add a Geometry Nodes modifier after it, and choose **Blanket shape**.
4. Choose a **Shape**, and set **Thickness** to match the blanket. Made and tested in Blender 5.3. Older versions haven't been tested.

It doesn't make the ties. [Wool blanket](https://github.com/StoryUniverseStudio/wool-blanket) has a rolled blanket with rope ties and real knots.

## Settings

| Setting | What it does |
|---|---|
| Shape | Folded three times, folded once and rolled up, folded twice and laid over a horse, or one layer over a horse |
| Thickness | The same as the sheet |
| Looseness | Air between the layers |
| Tie place | From the middle of the roll to each tie |
| Tie squeeze | How far the ties pull in the roll |
| Untidy | How uneven the layers and edges are |
| Seed | Different unevenness for each number |

## Textures

None are included. The picture uses [Cloth sheet](https://github.com/StoryUniverseStudio/cloth-sheet) in [Wool](https://github.com/StoryUniverseStudio/wool) and [Striped wool](https://github.com/StoryUniverseStudio/striped-wool), which list their textures.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and settings are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** made the effect with Blender's Python tools, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version. It was part of [Wool blanket](https://github.com/StoryUniverseStudio/wool-blanket) before

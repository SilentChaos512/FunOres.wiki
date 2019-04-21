This page describes the ore generation configs for Minecraft 1.13.2 and up. In previous versions, all ore settings are in the normal config config. Versions for 1.12.2 and earlier did not support custom ore spawns.

# Introduction

Fun Ores can be made to spawn any type of block during world generation. These ore config files are located in `config/funores/ore_generation`. You can add or remove files however you like, but the default files will be regenerated if the folder is empty. The JSON format is described in detail below.

Spawning blocks with tile (block) entities is not tested but should work. However, tile entities tend to cause lag, so this should be done sparingly, if at all. I do not recommend this unless you know what you are doing.

## Block Selection

One notable feature is the ability to spawn multiple block types in a single vein (specified by the `blocks` array). Each block in the vein is selected separately from this list. Each block entry is also assigned a weight, similar to loot tables. Higher weights mean a block is more likely to be selected. You can also include an entry without the `block` property (just `weight`), which will not replace blocks if selected. This could be used to create "sparse" ore veins.

# JSON Format

* `blocks` - Array of blocks to spawn in the vein, along with the weight of each block. Must have at least one element.
    * `block` - The block ID. If omitted, the block is considered "empty" and no changes will be made to the world if selected.
    * `weight` - The weight of the block (defaults to 1 if missing)
* `replaces` - The block(s) the ore will replace.
    * `tag` or `item` - `tag` will match a block tag. `item` will match a specific block. You may not use both.
* frequency - May contain one or both of `chance` and `count`. Both default to 1 if omitted.
    * `chance` - The chance (out of 1) that any given chunk will spawn this ore.
    * `count` - The number of veins spawned if the chance check passes.
* `size` - The "size" of the vein. This does not necessarily equal the number of blocks per vein, but tends to be close.
- `min_height` - The lowest Y-level to spawn at.
- `max_height` - The highest Y-level to spawn at.
- `dimensions` - The dimensions the ore may spawn in. Each element may be an integer or a string. If dimension 0 (overworld) is included, the ore is also allowed to spawn in most modded dimensions.
- `biomes` - Not implemented at time of writing, still considering how to do this.

## An Example

This file will create deposits of cobblestone throughout the world. Some of the blocks in each "vein" will be mossy cobblestone, but most will be plain cobblestone. A few blocks may be left unchanged because of the last element in the `blocks` array. This makes the veins look slightly more random in shape, but its rare with the weights used below.

```json
{
    "blocks": [
        {
            "block": "minecraft:cobblestone",
            "weight": 16
        },
        {
            "block": "minecraft:mossy_cobblestone",
            "weight": 3
        },
        {
            "weight": 1
        }
    ],
    "replaces": {
        "tag": "forge:stone"
    },
    "frequency": {
        "chance": 0.85,
        "count": 20
    },
    "size": 24,
    "min_height": 0,
    "max_height": 128,
    "dimensions": [
        0
    ],
    "biomes": []
}
```

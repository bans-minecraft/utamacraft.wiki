The Insolator block is a machine that takes water and energy to duplicate plant matter. The
Insolator needs to be given a source of energy (FE) along with sufficient water for processing.

# Crafting

The Insolator can be crafted from the following ingredients:

| Ingredient       | Count | ID                          |
| ---------------- | ----: | --------------------------- |
| [Light Bulb]     |     1 | `utamacraft:bulb`           |
| [Tungsten Ingot] |     2 | `utamacraft:tungsten_ingot` |
| [Copper Ingot]   |     2 | `minecraft:copper_ingot`    |
| [PCB]            |     1 | `utamacraft:pcb`            |
| [Stone Slab]     |     2 | `minecraft:stone_slab`      |

<img src="media/insolator-crafting.png">

# Usage

Energy can be provided via any side of the block. Water can either be placed into the interface of
the block or by pushing water from any side of the block. Plants can be added to the inventory of
the block to start the Insolator process.

<img src="media/insolator-interface.png">

The energy required to process a single plant is 16,000 FE. This is spread over a 500 tick process
(approximately 25 seconds). The Insolator is capable of storing 60,000 FE in it's internal battery.

The water required for processing a single plant is recipe dependant (see the [#recipes] section
below). For example, to process a [minecraft:azalea_leaves] would require 500 mB (half a bucket).
The Insolator can store 64,000 mB of water (64 buckets) in it's internal fluid tank.

When the Insolator starts processing, the light on the front of the block turns green, the block
starts to emit a light level of 15, and a humming sound can be heard coming from the block.

When broken with a pickaxe, the Insolator will drop all its inventory. Any energy or water stored in
the internal battery or fluid tank are discarded.

# Recipes

The Insolator will not duplicate arbitrary items: recipes are defined for each supported operation.
For each recipe, the required fluid, and the amount for the full duplication is given. In addition,
the number of ticks required and corresponding total energy used (at a rate of 32 FE per tick).
Finally the total time required is also given.

| Item                                | Water Required (mB) | Energy Required (FE) | Ticks | Total Time (seconds) |
| ----------------------------------- | ------------------: | -------------------: | ----: | -------------------: |
| [minecraft:acacia_leaves]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:acacia_sapling]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:allium]                  |                 500 |               16,000 |   500 |                   25 |
| [minecraft:azalea]                  |                 500 |               16,000 |   500 |                   25 |
| [minecraft:azalea_leaves]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:azure_bluet]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:bamboo]                  |                 500 |               16,000 |   500 |                   25 |
| [minecraft:beetroot_seeds]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:big_dripleaf]            |                 500 |               16,000 |   500 |                   25 |
| [minecraft:birch_leaves]            |                 500 |               16,000 |   500 |                   25 |
| [minecraft:birch_sapling]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:blue_orchid]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:brown_mushroom]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:cactus]                  |                 500 |               16,000 |   500 |                   25 |
| [minecraft:chorus_flower]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:cornflower]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:crimson_fungus]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:crimson_roots]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:dandelion]               |                 500 |               16,000 |   500 |                   25 |
| [minecraft:dark_oak_leaves]         |                 500 |               16,000 |   500 |                   25 |
| [minecraft:dark_oak_sapling]        |                 500 |               16,000 |   500 |                   25 |
| [minecraft:fern]                    |                 500 |               16,000 |   500 |                   25 |
| [minecraft:flowering_azalea]        |                 500 |               16,000 |   500 |                   25 |
| [minecraft:flowering_azalea_leaves] |                 500 |               16,000 |   500 |                   25 |
| [minecraft:glow_lichen]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:grass]                   |                 500 |               16,000 |   500 |                   25 |
| [minecraft:hanging_roots]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:jungle_leaves]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:jungle_sapling]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:large_fern]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:lilac]                   |                 500 |               16,000 |   500 |                   25 |
| [minecraft:lily_of_the_valley]      |                 500 |               16,000 |   500 |                   25 |
| [minecraft:kelp]                    |                 500 |               16,000 |   500 |                   25 |
| [minecraft:mangrove_leaves]         |                 500 |               16,000 |   500 |                   25 |
| [minecraft:melon]                   |                 500 |               16,000 |   500 |                   25 |
| [minecraft:moss_block]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:moss_carpet]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:nether_sprouts]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:nether_wart]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:oak_leaves]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:oak_sapling]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:orange_tulip]            |                 500 |               16,000 |   500 |                   25 |
| [minecraft:oxeye_daisy]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:peony]                   |                 500 |               16,000 |   500 |                   25 |
| [minecraft:pink_tulip]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:poppy]                   |                 500 |               16,000 |   500 |                   25 |
| [minecraft:potato]                  |                 500 |               16,000 |   500 |                   25 |
| [minecraft:pumpkin]                 |                 500 |               16,000 |   500 |                   25 |
| [minecraft:red_mushroom]            |                 500 |               16,000 |   500 |                   25 |
| [minecraft:red_tulip]               |                 500 |               16,000 |   500 |                   25 |
| [minecraft:rose_bush]               |                 500 |               16,000 |   500 |                   25 |
| [minecraft:sea_pickle]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:seagrass]                |                 500 |               16,000 |   500 |                   25 |
| [minecraft:small_dripleaf]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:spore_blossom]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:spruce_leaves]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:spruce_sapling]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:sugar_cane]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:sunflower]               |                 500 |               16,000 |   500 |                   25 |
| [minecraft:tall_grass]              |                 500 |               16,000 |   500 |                   25 |
| [minecraft:twisting_vines]          |                 500 |               16,000 |   500 |                   25 |
| [minecraft:vine]                    |                 500 |               16,000 |   500 |                   25 |
| [minecraft:warped_fungus]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:warped_roots]            |                 500 |               16,000 |   500 |                   25 |
| [minecraft:weeping_vines]           |                 500 |               16,000 |   500 |                   25 |
| [minecraft:wheat_seeds]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:white_tulip]             |                 500 |               16,000 |   500 |                   25 |
| [minecraft:wither_rose]             |                 500 |               16,000 |   500 |                   25 |

## Adding Insolator Recipes

New Insolator recipes can be added by using the `utamcraft:insolator` recipe type. For example, the
recipe for duplicating [minecraft:azalea_leaves] is as follows:

```json
{
  "type": "utamacraft:insolator",
  "input": {
    "item": "minecraft:acacia_leaves"
  },
  "ticks": 500,
  "fluid": {
    "FluidName": "minecraft:water",
    "Amount": 500
  },
  "output": {
    "item": "minecraft:acacia_leaves",
    "count": 2
  }
}
```

Each recipe states the expected `input` item and the generated `output` item (and `count`). If the
`count` is not specified in the `output`, the Insolator will only output a single item (no
duplication). The `fluid` property allows specification of the particular fluid required to
duplicate the given input, and the amount of fluid to be used.

# Block Details

The ID of this block is `utamacraft:insolator`. There is an NBT tag `active` that can be used to
tell if the Insolator is processing.

| Property           | Value                                                       |
| ------------------ | ----------------------------------------------------------- |
| Material           | `METAL`                                                     |
| Occlusion          | No                                                          |
| Tool               | Pickaxe                                                     |
| Light Level        | 0 or 15 when active                                         |
| Block Class        | [net.banutama.utamacraft.block.custom.InsolatorBlock]       |
| Block Entity Class | [net.banutama.utamacraft.block.entity.InsolatorBlockEntity] |
| Crafting Recipe    | [insolator.json]                                            |

<img src="media/insolator-in-situ.png">

[Light Bulb]: /wiki/Light-Bulb
[Tungsten Ingot]: /wiki/Tungsten-Ingot
[Copper Ingot]: https://minecraft.wiki/w/Copper_Ingot
[PCB]: /wiki/PCB
[Stone Slab]: https://minecraft.wiki/w/Stone_Slab
[net.banutama.utamacraft.block.custom.InsolatorBlock]: https://git.blakerain.com/bans-minecraft/utamacraft/src/branch/main/src/main/java/net/banutama/utamacraft/block/custom/InsolatorBlock.java
[net.banutama.utamacraft.block.entity.InsolatorBlockEntity]: https://git.blakerain.com/bans-minecraft/utamacraft/src/branch/main/src/main/java/net/banutama/utamacraft/block/entity/InsolatorBlockEntity.java
[insolator.json]: https://git.blakerain.com/bans-minecraft/utamacraft/src/branch/main/src/main/resources/data/utamacraft/recipes/insolator.json
[minecraft:acacia_leaves]: https://minecraft.wiki/w/Leaves#Acacia
[minecraft:acacia_sapling]: https://minecraft.wiki/w/Sapling#Acacia
[minecraft:allium]: https://minecraft.wiki/w/allium
[minecraft:azalea]: https://minecraft.wiki/w/azalea
[minecraft:azalea_leaves]: https://minecraft.wiki/w/Leaves#Azalea
[minecraft:azure_bluet]: https://minecraft.wiki/w/azure_bluet
[minecraft:bamboo]: https://minecraft.wiki/w/bamboo
[minecraft:beetroot_seeds]: https://minecraft.wiki/w/beetroot_seeds
[minecraft:big_dripleaf]: https://minecraft.wiki/w/big_dripleaf
[minecraft:birch_leaves]: https://minecraft.wiki/w/birch_leaves
[minecraft:birch_sapling]: https://minecraft.wiki/w/birch_sapling
[minecraft:blue_orchid]: https://minecraft.wiki/w/blue_orchid
[minecraft:brown_mushroom]: https://minecraft.wiki/w/brown_mushroom
[minecraft:cactus]: https://minecraft.wiki/w/cactus
[minecraft:chorus_flower]: https://minecraft.wiki/w/chorus_flower
[minecraft:cornflower]: https://minecraft.wiki/w/cornflower
[minecraft:crimson_fungus]: https://minecraft.wiki/w/crimson_fungus
[minecraft:crimson_roots]: https://minecraft.wiki/w/crimson_roots
[minecraft:dandelion]: https://minecraft.wiki/w/dandelion
[minecraft:dark_oak_leaves]: https://minecraft.wiki/w/dark_oak_leaves
[minecraft:dark_oak_sapling]: https://minecraft.wiki/w/dark_oak_sapling
[minecraft:fern]: https://minecraft.wiki/w/fern
[minecraft:flowering_azalea]: https://minecraft.wiki/w/flowering_azalea
[minecraft:flowering_azalea_leaves]: https://minecraft.wiki/w/flowering_azalea_leaves
[minecraft:glow_lichen]: https://minecraft.wiki/w/glow_lichen
[minecraft:grass]: https://minecraft.wiki/w/grass
[minecraft:hanging_roots]: https://minecraft.wiki/w/hanging_roots
[minecraft:jungle_leaves]: https://minecraft.wiki/w/jungle_leaves
[minecraft:jungle_sapling]: https://minecraft.wiki/w/jungle_sapling
[minecraft:large_fern]: https://minecraft.wiki/w/large_fern
[minecraft:lilac]: https://minecraft.wiki/w/lilac
[minecraft:lily_of_the_valley]: https://minecraft.wiki/w/lily_of_the_valley
[minecraft:kelp]: https://minecraft.wiki/w/kelp
[minecraft:mangrove_leaves]: https://minecraft.wiki/w/mangrove_leaves
[minecraft:melon]: https://minecraft.wiki/w/melon
[minecraft:moss_block]: https://minecraft.wiki/w/moss_block
[minecraft:moss_carpet]: https://minecraft.wiki/w/moss_carpet
[minecraft:nether_sprouts]: https://minecraft.wiki/w/nether_sprouts
[minecraft:nether_wart]: https://minecraft.wiki/w/nether_wart
[minecraft:oak_leaves]: https://minecraft.wiki/w/oak_leaves
[minecraft:oak_sapling]: https://minecraft.wiki/w/oak_sapling
[minecraft:orange_tulip]: https://minecraft.wiki/w/orange_tulip
[minecraft:oxeye_daisy]: https://minecraft.wiki/w/oxeye_daisy
[minecraft:peony]: https://minecraft.wiki/w/peony
[minecraft:pink_tulip]: https://minecraft.wiki/w/pink_tulip
[minecraft:poppy]: https://minecraft.wiki/w/poppy
[minecraft:potato]: https://minecraft.wiki/w/potato
[minecraft:pumpkin]: https://minecraft.wiki/w/pumpkin
[minecraft:red_mushroom]: https://minecraft.wiki/w/red_mushroom
[minecraft:red_tulip]: https://minecraft.wiki/w/red_tulip
[minecraft:rose_bush]: https://minecraft.wiki/w/rose_bush
[minecraft:sea_pickle]: https://minecraft.wiki/w/sea_pickle
[minecraft:seagrass]: https://minecraft.wiki/w/seagrass
[minecraft:small_dripleaf]: https://minecraft.wiki/w/small_dripleaf
[minecraft:spore_blossom]: https://minecraft.wiki/w/spore_blossom
[minecraft:spruce_leaves]: https://minecraft.wiki/w/spruce_leaves
[minecraft:spruce_sapling]: https://minecraft.wiki/w/spruce_sapling
[minecraft:sugar_cane]: https://minecraft.wiki/w/sugar_cane
[minecraft:sunflower]: https://minecraft.wiki/w/sunflower
[minecraft:tall_grass]: https://minecraft.wiki/w/tall_grass
[minecraft:twisting_vines]: https://minecraft.wiki/w/twisting_vines
[minecraft:vine]: https://minecraft.wiki/w/vine
[minecraft:warped_fungus]: https://minecraft.wiki/w/warped_fungus
[minecraft:warped_roots]: https://minecraft.wiki/w/warped_roots
[minecraft:weeping_vines]: https://minecraft.wiki/w/weeping_vines
[minecraft:wheat_seeds]: https://minecraft.wiki/w/wheat_seeds
[minecraft:white_tulip]: https://minecraft.wiki/w/white_tulip
[minecraft:wither_rose]: https://minecraft.wiki/w/wither_rose

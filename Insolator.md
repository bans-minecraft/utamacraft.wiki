The Insolator block is a machine that takes water and energy to duplicate plant matter. The
Insolator needs to be given a source of energy (FE) along with sufficient water for processing.
Energy can be provided via any side of the block. Water can either be placed into the interface of
the block or by pushing water from any side of the block. Plants can be added to the inventory of
the block to start the Insolator process.

When the Insolator starts processing, the light on the front of the block turns green, the block
starts to emit a light level of 15, and a humming sound can be heard coming from the block.

When broken with a pickaxe, the Insolator will drop all its inventory.

# Block Details

The ID of this block is `utamacraft:insolator`. There is an NBT tag `active` that can be used to
tell if the Insolator is processing.

| Property    | Value                                                   |
| ----------- | ------------------------------------------------------- |
| Material    | `METAL`                                                 |
| Occlusion   | No                                                      |
| Tool        | Pickaxe                                                 |
| Light Level | 0 or 15 when active                                     |
| Block Class | [`net.banutama.utamacraft.block.custom.InsolatorBlock`] |

<img src="media/insolator-in-situ.png">

[net.banutama.utamacraft.block.custom.InsolatorBlock]: https://git.blakerain.com/bans-minecraft/utamacraft/src/branch/main/src/main/java/net/banutama/utamacraft/block/custom/InsolatorBlock.java

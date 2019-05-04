**BlockBase** is a class that extends block, but implements IModelRegister so the item can be correctly rendered by the mod.
It takes in a string for the registry name, block material, a list for blocks so you can register it into Forge, and a list for items so you can register it to show up in game. Optionally, after these, you can add a sound type to the block.

You can also add a tool tip to the item where you set attributes and stuff to the block.

# Examples
```
public static final List<Item> ITEMS = new ArrayList<Item>();
public static final List<Block> BLOCKS = new ArrayList<Block>();

public static final Block RANDOM_BLOCK = new RandomBlock("random_block", Material.CACTUS, BLOCKS, ITEMS).setToolTip("Random Block").setCreativeTab(CreativeTabs.BUILDING_BLOCKS);
public static final Block PAPER_BLOCK = new BlockBase("paper_block", Material.GROUND, BLOCKS, ITEMS, SoundType.SAND).setCreativeTab(CreativeTabs.BUILDING_BLOCKS);
```

`ITEMS` is a list where you put items into to register with Forge. `BLOCKS` is a list where you put blocks into to register with Forge. The RandomBlock class here is a separate class that extends BlockBase. This whole thing is added by the mod so we don't have to rewrite the rendering stuff for items and blocks in each of our mods, this mod handles that. If we use BlockBase for any blocks we make, this mod will handle the rendering for it, because of the IModelRegister the BlockBase class implements.

The block takes in a string for the registry name, a block material, then first the block list and then the item list. You can also add a sound type to the block after that, as seen for the `PAPER_BLOCK`.

### Registering
To register your blocks into the game, do this in your pre-initialization event in the main mod class file:

`ForgeRegistries.BLOCKS.registerAll(ModBlocks.BLOCKS.toArray(new Block[0]));`

Items are done this way too and you need to have the item list for your blocks so Forge can make an item for of your blocks for inventories and such.

# References
* [BlockBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockBase.java)

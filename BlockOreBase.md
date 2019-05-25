**BlockOreBase** is similar to **BlockBase**, but used for ores and extends the BlockOre class. It also adds a harvest tool and level to the end of the parameter list.

# Examples
```
public static final Block ORE_COPPER = new BlockOreBase("ore_copper", BLOCKS, ITEMS, "pickaxe", 1).setCreativeTab(CreativeTabs.BUILDING_BLOCKS);
```

The string `"pickaxe"` determines you'll need a pick to mine the block. The `1` is the harvest level.

Harvest Levels:
* 0: Wood, Gold
* 1: Stone
* 2: Iron
* 3: Diamond

# Generating Ores
You can generate ores with this mod, all you need to do is add this in your pre initialization method in your main base mod file.

```
OreGenerationHandler.addOre(ObjectHandler.ORE_COPPER.getDefaultState(), 15, 75, 2, 8, 10);
```

The parameters in order are:
* Block
* Min Y level ore will spawn
* Max Y level ore will spawn
* Min ore blocks will spawn in a vein
* Max ore blocks will spawn in a vein
* About how many veins will spawn in a chunk, or rarity

# References
* [BlockOreBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockOreBase.java)
* [OreGenerationHandler Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/handlers/OreGenerationHandler.java)
**BlockEdible** is a block that you can eat, nine times. Usually made of a food, it gives you a set hunger and saturation value for every bite you take. The parameters are the same as **BlockBase**, but it adds a hunger amount and saturation at the end.

# Examples
```
public static final Block PORK_BLOCK = new BlockEdible("pork_block", Material.CLAY, BLOCKS, ModItems.ITEMS, 3, 0.3f).setCreativeTab(LittleUtilities.lu).setHardness(0.8f);
```

The first 3 is an integer and will give you 3 hunger points, which is 1 1/2 hunger added, the same as one raw pork chop. The number after that, 0.3f, is the saturation amount. This is also the same as one raw pork chop.

# References
* [BlockEdible Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockEdible.java)
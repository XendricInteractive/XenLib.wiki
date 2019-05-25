**BlockBoundsBase** is a class that extends **BlockBase** and allows you to set the bounds/model of the block, like how you can do with slabs. It takes in a min xyz and max xyz, which are all double data types. The example below is taken from LittleUtilities and the model of this block is slightly smaller than a normal block, similar to soul sand.

# Examples
```
public static final Block SUGAR_BLOCK = new BlockBoundsBase("sugar_block", Material.SAND, BLOCKS, ModItems.ITEMS, 0d, 0d, 0d, 0d, 0.0625d, 0d).setCreativeTab(LittleUtilities.lu).setHardness(0.5f);
```

Similar to the BlockBase, it takes in the two ArrayLists for blocks and items. Then the parameters after that have to deal with the block bounds, in this order:
* Min X
* Min Y
* Min Z
* Max X
* Max Y
* Max Z

For the max parameters, they are calculated like: `1d - maxZ`. So the number you add in for the max values are subtracted from `1`. Putting them as `1d` will result in it being `0d`.

# References
* [BlockBoundsBase](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockBoundsBase.java)
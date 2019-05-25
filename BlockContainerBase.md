**BlockContainerBase** is similar to **BlockBase** but allows you to add tile entities to the block. The parameters are still the same as BlockBase, however you need to make your own class for your block and add the `createNewTileEntity` method. You'll also need to extend the `BlockContainerBase` class.

# Examples
```
public static final Block CONDENSER = new CondenserBlock("lu_condenser", UTIL_ROCK, BLOCKS, ModItems.ITEMS).setCreativeTab(LittleUtilities.lu).setHardness(1.5f);
```

The condenser block from LittleUtilities uses this class and adds a tile entity to the block. It extends the `BlockContainerBase` class.

```
public class CondenserBlock extends BlockContainerBase {}
```

And has this method within it:
```
@Override
public TileEntity createNewTileEntity(World world, int meta) {
	return new TileEntityCondenser();
}
```

# References
* [BlockContainerBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockContainerBase.java)
* [LittleUtilities CondenserBlock Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/CondenserBlock.java)
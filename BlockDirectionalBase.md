**BlockDirectionalBase** is similar to the **BlockBase** class, however it allows the block to be rotated, like logs or quartz pillar. The parameters are the same as BlockBase class. In order to correctly rotate stuff, you'll need to do so in your model files for the block. You can take a look at LittleUtilities for this, as the spike blocks rotate when placed on walls. As well as doing a bunch of code stuff in the block's class file. This is explained below, or you could take a look at some vanilla minecraft's block classes.

# Examples
First you'll need to extend the `BlockDirectionalBase` for your block's class file.
```
public class SpikeBlock extends BlockDirectionalBase {}
```

Then you'll need six `AxisAlignedBB` values, this is for the model/collision since the spike block isn't a full block.
```
protected static final AxisAlignedBB SPIKES_DOWN = new AxisAlignedBB(0d, 0.5d, 0d, 1d, 1d, 1d);
protected static final AxisAlignedBB SPIKES_UP = new AxisAlignedBB(0d, 0d, 0d, 1d, 0.5d, 1d);
protected static final AxisAlignedBB SPIKES_NORTH = new AxisAlignedBB(0d, 0d, 0.5d, 1d, 1d, 1d);
protected static final AxisAlignedBB SPIKES_SOUTH = new AxisAlignedBB(0d, 0d, 0d, 1d, 1d, 0.5d);
protected static final AxisAlignedBB SPIKES_EAST = new AxisAlignedBB(0d, 0d, 0d, 0.5d, 1d, 1d);
protected static final AxisAlignedBB SPIKES_WEST = new AxisAlignedBB(0.5d, 0d, 0d, 1d, 1d, 1d);
```

This is setting the bounding box correctly for the different positions of the block.

In the constructor of the block, you'll need to add this under the `super()`:
`this.setDefaultState(this.blockState.getBaseState().withProperty(FACING, EnumFacing.UP));`

This is just a default state if anything goes weird, it'll just set it as this.

Then to set the bounding box for the block correctly, if it isn't a full block, you'll need this method:
```
@Override
public AxisAlignedBB getBoundingBox(IBlockState state, IBlockAccess source, BlockPos pos) {
	EnumFacing facing = (EnumFacing) state.getValue(FACING);

	switch (facing) {
	default:
	case DOWN:
		return SPIKES_DOWN;
	case UP:
		return SPIKES_UP;
	case NORTH:
		return SPIKES_NORTH;
	case SOUTH:
		return SPIKES_SOUTH;
	case EAST:
		return SPIKES_EAST;
	case WEST:
		return SPIKES_WEST;
	}
}
```

And do the same for a method called
```
getCollisionBoundingBox(IBlockState state, IBlockAccess world, BlockPos pos)
```
if you want the collision to be the same. However for the spike block from LittleUtilities, I wanted it collision-less like tall grass, so I set the return of that method to be `NULL_AABB` or just `null`.

----

Several more methods need to be added dealing with the facing and metadata stuff and whatnot.
```
@Override
public IBlockState withRotation(IBlockState state, Rotation rot) {
	return state.withProperty(FACING, rot.rotate((EnumFacing) state.getValue(FACING)));
}
```
^ This returns the blockstate with the given rotation from the passed blockstate.

```
@Override
public IBlockState withMirror(IBlockState state, Mirror mirror) {
	return state.withRotation(mirror.toRotation((EnumFacing) state.getValue(FACING)));
}
```
^ This returns the blockstate with the given mirror of the passed blockstate.

```
@Override
protected BlockStateContainer createBlockState() {
	return new BlockStateContainer(this, new IProperty[] { FACING });
}
```
^ Creates container with the facing property.

```
@Override
public IBlockState getStateFromMeta(int meta) {
	EnumFacing facing;

	switch (meta & 7) {
	case 0:
		facing = EnumFacing.DOWN;
		break;
	case 1:
		facing = EnumFacing.EAST;
		break;
	case 2:
		facing = EnumFacing.WEST;
		break;
	case 3:
		facing = EnumFacing.SOUTH;
		break;
	case 4:
		facing = EnumFacing.NORTH;
		break;
	case 5:
	default:
		facing = EnumFacing.UP;
	}

	return this.getDefaultState().withProperty(FACING, facing);
}

@Override
public int getMetaFromState(IBlockState state) {
	int i;

	switch ((EnumFacing) state.getValue(FACING)) {
	case EAST:
		i = 1;
		break;
	case WEST:
		i = 2;
		break;
	case SOUTH:
		i = 3;
		break;
	case NORTH:
		i = 4;
		break;
	case UP:
	default:
		i = 5;
		break;
	case DOWN:
		i = 0;
	}

	return i;
}
```
^ These deal with the metadata stuff and the property value FACING and blockstate stuff.

Yeah there's a lot here.. You can take a look at some vanilla minecraft's blocks that do similar stuff, or you can look at LittleUtilities' spike block class. Just note that the spike block class has more stuff because it has a transparent block, the model isn't a full block and also changes with the rotation.

Additionally, I'll link to the blockstate file for the spike block for doing the model and texturing correctly.

# References
* [BlockDirectionalBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockDirectionalBase.java) 
* [LittleUtilities SpikeBlock Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/SpikeBlock.java)
* [LittleUtilities SpikeBlock Blockstate File](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/resources/assets/littleutilities/blockstates/spike_block.json)
This library comes with several base models that you can use for your blocks. You can set your blocks to use these models in the blockstate files.

Models to you can use:
* bounds_block_0
* crossed_block
* half_block
* normal_block
* usable_block_0
* usable_block_1
* usable_block_2
* usable_block_3
* usable_block_4
* usable_block_5
* usable_block_6
* usable_block_7
* usable_block_8

`bounds_block_0` specifically is 1 pixel smaller at the top of the block. Several blocks from LittleUtilities use this such as gunpowder block, and sugar block to name a few.

`crossed_block` is like tall grass.

`half_block` is like a half slab.

`normal_block` is a normal block, all sides are the same texture.

`usable_block_#` are used by the edible and usable blocks. Each one has the top of the block chopped off, to indicate the level and how much is left of the block.

# Examples
To reduce the amount of files needed to model and texture every single block/item, I found a way to do it more efficiently. This is only for blocks, as they use the `blockstate` file.

```
{
	"forge_marker": 1,
	"variants": {
		"inventory": {"model": "xenlib:normal_block", "textures": {"all": "xenlib:blocks/ore_copper"}},
		"normal": {"model": "xenlib:normal_block", "textures": {"all": "xenlib:blocks/ore_copper"}}
	}
}
```

Here it handles the model, both for the block and the item of the block. As well as the texture for both of them. Here you can use the model from XenLib, however for the texture, you would use your own.

If you do it this way you don't need a item model file for the block.

# References
* [Block Models](https://github.com/XendricInteractive/XenLib/tree/1.12.2/src/main/resources/assets/xenlib/models/block)
* [Blockstate Files](https://github.com/XendricInteractive/XenLib/tree/1.12.2/src/main/resources/assets/xenlib/blockstates)
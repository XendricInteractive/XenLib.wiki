Here's a tutorial on how to make a mod that depends on this library mod.

First do the initial basic mod setup stuff that every mod does if you're starting from scratch/new mod.

So then, download the jar file of this mod, and add it to the project libraries in your IDE.

For Eclipse:

`Project tab -> Properties -> Java Build Path -> Libraries -> Add External JARs button -> XenLib-version.jar`

You can also add the source to help with learning on how methods work.

`XenLib-version.jar (expand it) -> Source Attachment -> (Edit Button) -> External File -> XenLib-version-sources.jar`


I don't know how it's done in other IDEs so google that, I'm sure someone's asked about it somewhere.
This will allow you to use the functions and stuff in this mod.

---
Then in your base mod file, you should have a @Mod annotation. Add this to it.

`dependencies = "required-after:xenlib@[1.12.2-1.0.0.0,);"`

Or whatever XenLib version you need. This will ensure you have XenLib installed and it loads before your mod.

Then still in your base mod file, you should have a pre initialization event method. You'll need to add this stuff:

`Util.setDependants(mod_id)`

This Util class will be from XenLib and the "mod_id" is your mod id for the mod you're making.

## Registering Blocks and Items
I suggest you have a class to put all blocks and items and stuff. You'll need two array lists, one for blocks, one for items.

Take a look at LittleUtilities classes to see what I mean here. Or some wiki pages on here go over this briefly.
* [Blocks](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/ModBlocks.java) | [Items](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/item/ModItems.java)
* [[BlockBase Page|BlockBase]] | [[ItemBase Page|ItemBase]]


Then in the pre initialization event method of the main base class file, add these:

```
ForgeRegistries.BLOCKS.registerAll(ModBlocks.BLOCKS.toArray(new Block[0]));
ForgeRegistries.ITEMS.registerAll(ModItems.ITEMS.toArray(new Item[0]));
```

This will register your blocks and items into the game with those lists you have in the classes where you declared item and block stuff. As long as you use the ItemBase/BlockBase or classes that this mod has, it will register into the game and render correctly and such.

Still confused? Take a look at LittleUtilities's classes.
* [LittleUtilities Base Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/LittleUtilities.java)
* [LittleUtilities References Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/util/References.java)
* [LittleUtilities Items Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/item/ModItems.java)
* [LittleUtilities Blocks Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/ModBlocks.java)
**ItemBase** is a class that extends item, but implements IModelRegister so the item can be correctly rendered by the mod.
It takes in a string for the registry name and a list for items so you can register it into Forge to show up in game.

You can also add a tool tip to the item where you set attributes and stuff to the item.

# Examples
```
public static final List<Item> ITEMS = new ArrayList<Item>();

public static final Item WRENCH = new Wrench("xendric_wrench", ITEMS).setToolTip("Common Wrench").setCreativeTab(CreativeTabs.TOOLS);
public static final Item RANDOM_STICK = new ItemBase("random_stick", ITEMS).setCreativeTab(CreativeTabs.TOOLS);
```

`ITEMS` is a list where you put items into to register with Forge. The wrench class here is a separate class that extends ItemBase. This whole thing is added by the mod so we don't have to rewrite the rendering stuff for items and blocks in each of our mods, this mod handles that. If we use ItemBase for any items we make, this mod will handle the rendering for it, because of the IModelRegister the ItemBase class implements.

### Registering
To register your items into the game, do this in your pre-initialization event in the main mod class file:

`ForgeRegistries.ITEMS.registerAll(ModItems.ITEMS.toArray(new Item[0]));`

Blocks are done this way too, except they have 2 lists to add them to.

# References
* [ItemBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/item/ItemBase.java)

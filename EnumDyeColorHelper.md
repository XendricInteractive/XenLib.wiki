**EnumDyeColorHelper** class is used to get an EnumDyeColor value from the OreDictionary of items with an entry of `dye<Inset color name here>` (dyeCyan, dyeBlue, dyeBlack, dyePurple, etc.)

It takes in an item stack, which should be an item you're holding, and checks to see if it has an OreDictionary registry for the item, and if specifically for a dye, it will return a EnumDyeColor based upon that.

# Examples
This is from [DyeEvent](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/event/DyeEvent.java) class from LittleUtilities. But not word for word, some stuff has been cut out so you get the general gist of this.

```
ItemStack heldItem = e.getEntityPlayer().getHeldItemMainHand();
EnumDyeColor color = EnumDyeColorHelper.byOreDictDyeName(heldItem);

for(int i = 0; i < 16; ++i) {
    for(ItemStack stack : OreDictionary.getOres("dye" + Util.dyes[15 - i])) {
        if(heldItem.getItem() == stack.getItem() {
            ((EntityWolf) e.getTarget()).setCollarColor(color);
        }
    }
}
```

In this example, we loop from 0 to 15 for all the color values Minecraft has. (16 colors in all)

Then we make a new ItemStack instance for every entry that has `"dye" + colorString` in the OreDictionary list. Util.dyes[i] is an array that contains all the dye color names in strings. `{"Black", "Blue", "White", "Orange"}` etc, etc.

Then we check to see if the item you're holding is the same as the OreDictionary one. If so, color the collar of the dog to that EnumDyeColor result. For a more accurate way to do this, look at the class that is linked above as this is just a short version for an example to use this function.

# References
* [EnumDyeColorHelper Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/util/EnumDyeColorHelper.java)
* [Util Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/util/Util.java)
* [DyeEvent Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/event/DyeEvent.java) (From LittleUtilities)
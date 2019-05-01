EnumDyeColorHelper class is used to get a EnumDyeColor value from the OreDictionary of items with an entry of `dye<Inset color name here>` (dyeCyan, dyeBlue, dyeBlack, dyePurple, etc.)

It takes in an item stack, which should be an item you're holding, and checks to see if it has a OreDictionary registry for the item, and if specifically for a dye, it will return a EnumDyeColor based upon that.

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
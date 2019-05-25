**BlockFarmlandBase** is similar to **BlockBase** class, however makes the block act like farmland and can grow crops. The parameters are the same as BlockBase, except you'll need your own class and extend this class.

# Examples
First you'll need to extend `BlockFarmlandBase` for your block's class file.
```
public class FertileFarmland extends BlockFarmlandBase {}
```

You can take a look at LittleUtilities' farmland blocks' classes to see how to handle crop stuff, or look at vanilla minecraft's farmland class.

# References
* [BlockFarmlandBase Class](https://github.com/XendricInteractive/XenLib/blob/1.12.2/src/main/java/net/xendric/xenlib/common/core/block/BlockFarmlandBase.java)
* [LittleUtilities FertileFarmland Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/FertileFarmland.java)
* [LittleUtilities ArableFarmland Class](https://github.com/MCE626/LittleUtilities/blob/1.12.2/src/main/java/mce/lu/common/block/ArableFarmland.java)
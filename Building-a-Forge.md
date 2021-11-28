# Building a Forge
You can currently make an Alloy Forge out of 5 materials: Bricks, Stone Bricks, Blackstone, Deepslate, and End Stone.  
Alloy Forges are dynamically generated. You can add more of these through data, which is explained [on this page.](https://github.com/LordDeatHunter/Alloy-Forgery/wiki/Defining-a-Forge)

The basic shape of a forge looks like this:  
![](https://media.discordapp.net/attachments/857970721166065674/862773652290273280/forge_layer_by_layer.png)  

It has a 3x3 bottom, and is shaped like a chimney. You can put more blocks around it, even covering the top.  
_The glass is there to show the basic shape, it is not part of any default forges._

## Forge Controller  

The Forge controller is crafted from the respective material of the forge tier with a blast furnace in the middle:  

![](https://media.discordapp.net/attachments/857970721166065674/862725502049058816/froge_controller_recipe.png)  

### Tiers and Materials
Tiers are important for making recipes harder to make, or to make them more efficient.
Currently as of 1.3.0 of Alloy Forgery there are 5 different materials for forges:  
Bricks and Stone Bricks, which are used for **Tier 1** Alloy Forge.  
Deepslate and Blackstone, which are used for **Tier 2** Alloy Forge.  
Endstone, which is used for a **Tier 3** Alloy Forge.   

### Fuels

A forge can by default be fueled by vanilla materials. Currently they accept the following list: 
* Coal and Blocks of Coal
* Charcoal 
* Blaze Rods 
* Lava Bucket

For more information on how to add recipes and fuels, [go to this page.](https://github.com/LordDeatHunter/Alloy-Forgery/wiki/Adding-recipes-and-fuels)  

## Automation  
As of Alloy Forgery 2.0.0 automation has been improved. You can now finally use hoppers to automate alloy forging.
![](https://media.discordapp.net/attachments/857970721166065674/862728055248388117/af_hoppers.png)  
**NOTE** *- You can also use a Hopper Minecart instead of a regular hopper. Modded transfer methods might not be supported.*
# Where do I define it?  
WIP  
# Defining the forge 
An example is provided below: 
```JSON
{
  "material": "minecraft:deepslate_bricks",
  "additional_materials": [
    "minecraft:deepslate_tiles",
    "minecraft:polished_deepslate",
    "minecraft:chiseled_deepslate"
  ],
  "tier": 2,
  "speed_multiplier": 1.5,
  "fuel_capacity": 96000
}
```  
* `material` - Defines the block used for crafting the Forge Controller and the block the Forge is built from.
* `additional_materials` - Defines extra materials the Forge structure can be built from.
* `tier` - The tier of the Forge. Determines what recipes it can process. 
* `fuel_capacity` - How much fuel the Forge can hold before needing to be refueled. 
* `speed_multiplier` - A multiplier which decides how fast the Forge processes a recipe. Does not impact fuel consumption.

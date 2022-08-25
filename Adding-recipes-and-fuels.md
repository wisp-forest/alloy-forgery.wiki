# Creating a recipe
When creating an Alloy Forge recipe you want to use the `alloy_forgery:forging` type.  
The recipe can be placed anywhere under `data/namespace/recipes` in your data.  
Here is an example of a recipe:  

```JSON
{
  "type": "alloy_forgery:forging",
  "inputs": [
    {
      "tag": "minecraft:copper_ores"
    }
  ],
  "output": {
    "id": "minecraft:copper_ingot",
    "count": 3
  },
  "overrides": {
    "2": {
      "id": "minecraft:copper_ingot",
      "count": 4
    },
    "3+": {
      "id": "minecraft:copper_ingot",
      "count": 5
    }
  },
  "min_forge_tier": 1,
  "fuel_per_tick": 5
}
```

Here is what each of the objects do:
* `inputs` - Array of the ingredients, shapeless (order does not matter)
  * Accepts item ID or tag.
  * `count` can be added for custom stack counts. [**Version 2.0.16**]
  * Can hold up to 10 items.
* `output` - Output item
  * `id` - The ID of the item.
  * `count` - The amount of the item.
* `overrides` - Overrides allow changing the output item depending on the tier of the Forge. Accepted formatting:
  * "2" - The override applies only to tier 2.
  * "3+" - The override applies to tier 3, and anything above it.
  * "2 to 5" - The override only applies to the specified range of tiers, in this case from tier 2 to tier 5.
* `min_forge_tier` - The minimum Forge tier required to use this recipe.
* `fuel_per_tick` - The fuel consumed by the Forge per tick. One bucket of lava is 24000 fuel.

## Recipe Remainders [Version: 2.0.17 or up]
Due to Vanilla's very Generic Recipe Remainders, Alloy Forges Implementation involves using owo's Recipe Specific Remainders (Version 8.0 or up) and a internal system for defining Remainders only for Alloy Forgery Recipes.

A example for Global Alloy Forgery Remainders is below:
```json
{
  "remainders": {
    "minecraft:iron_ore": {
      "item": "minecraft:iron_ore",
      "count": 4
    },
    "minecraft:copper_ore": "minecraft:sand",
  }
}
```

The Initial Item is what is being checked for and the next item is what will be returned when crafting finishes.
* `count` can be added for custom stack counts.

## Tagged Output
Since Version 2.0.16, tagged output was added to support modded materials without depending on any mod for the material output.

Here is a example recipe below:

```JSON
{
  "fabric:load_conditions": [
    {
      "condition": "fabric:item_tags_populated",
      "values": [
        "c:raw_lead_ores",
        "c:lead_ingots"
      ]
    }
  ],
  "type": "alloy_forgery:forging",
  "inputs": [
    {
      "tag": "c:raw_lead_ores",
      "count": 2
    }
  ],
  "output": {
    "priority": [
      "techreborn:lead_ingot",
      "indrev:lead_ingot",
      "modern_industrialization:lead_ingot"
    ],
    "default": "c:lead_ingots",
    "count": 3
  },
  "overrides": {
    "2+": {
      "count": 4
    }
  },
  "min_forge_tier": 1,
  "fuel_per_tick": 5
}
```
Here is what each of the new objects do:
* `output` - Output item
  * `priority` - Array of the item's 
    * For each item, it will be checked for within the Item Registry and If found it will be used as the output.
    * If no item was found from the list but the tag contains a entry, it will randomly grab a given entry from the tag
  * `default` - Default tag in which to grab from if none of the priority items are found
  * `count` - The amount of the item.
* `overrides` - Will function similarity but the output will automatically be grabbed when the priority output is made

# Adding new fuels  
Alloy Forgery loads fuel from a specific folder in data.   
The path is `data/namespace/alloy_forge_fuels`, and in here you put your fuel definition.  
A fuel file does not require a specific name, and can hold multiple different fuels.  
Currently we only support items for fuels, tags are not accepted.  
An example is provided below:  
```JSON
{
  "fuels": [
    {
      "item": "minecraft:lava_bucket",
      "return_item": "minecraft:bucket",
      "fuel": 24000
    },
    {
      "item": "minecraft:coal",
      "fuel": 1000
    },
    {
      "item": "minecraft:charcoal",
      "fuel": 1000
    },
    {
      "item": "minecraft:blaze_rod",
      "fuel": 2000
    },
    {
      "item": "minecraft:coal_block",
      "fuel": 9000
    }
  ]
}
```  
The special field `return_item` is optional, and is intended for when you want to do something similar to returning an empty bucket after using a lava bucket with the forge.


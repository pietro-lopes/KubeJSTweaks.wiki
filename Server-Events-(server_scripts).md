## noOp

Use this event to disable stuff, example:
```js
KubeJSTweaks.noOp(event => {
    event.recipes("minecraft:anvil") // disables this recipe
    event.lootTables("minecraft:gameplay/fishing/junk") // disables this loot
    event.lootTablesBlock("minecraft:birch_log") // disables this loot
    event.biomeModifiers("mekanism:lead") // disable this biome modifier
    event.json("kubejs:some/random/path", {}) // create/replace that path with an empty json
})
```

## beforeRecipes

This event is meant to be used to edit jsons directly when you need to fix something that modders forgot or did wrong, like a mod check, item check, tag check, fix typos, update legacy codecs, etc...

Real examples: 
- [ATM10](https://github.com/AllTheMods/ATM-10/blob/main/kubejs/server_scripts/Tweaks/recipes_fix.js)
- [ATM10Sky](https://github.com/AllTheMods/All-the-mods-10-Sky/blob/main/kubejs/server_scripts/tweaks/recipes_fix.js)

### Usage

```js
KubeJSTweaks.beforeRecipes(event => {
  event.dumpErroringRecipes() // will dump a markdown at local/kubejstweaks/erroring_recipes.md
  event.getEntry("...").forEach(entry => entry...)
  // see below for more methods
})
```

Those are the accepted arguments

- __Exact id__: `"modid:path"`
- __Mod filter__: `"@modid"` → all recipes in that namespace
- __Regex__: `/.../`
- __List__: list/array of any of the above

---

### Methods of the event

*Note: Use some markdown viewer extension like*

[Markdown Viewer for Firefox](https://addons.mozilla.org/en-US/firefox/addon/markdown-viewer-chrome/)

[Markdown Viewer for Chrome](https://chromewebstore.google.com/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk)
- __dumpErroringRecipes()__
  - Enables dumping of erroring recipes for diagnostics.

```js
  event.dumpErroringRecipes()
```

- __fixCondition(Object obj)__
  - Migrates legacy `conditions` → `neoforge:conditions`
  - Rewrites `type` values from `forge:*` → `neoforge:*` recursively.

```js
  event.fixCondition([
    "irons_spellbooks:patchouli_book",
    "apotheosis:book",
    /^silentgear:woodcutting\//,
    "treetap:id_menril",
    "treetap:id_menril_tfc"
  ])
```
Changes:
```diff
{
  "type": "modid:recipe",
- "conditions": [
+ "neoforge:conditions": [
    {
-     "type": "forge:tag_empty",
+     "type": "neoforge:tag_empty",
      "tag": "c:ingots/copper"
    },
    {
-     "type": "forge:not",
+     "type": "neoforge:not",
      "value": {
-       "type": "forge:item_exists",
+       "type": "neoforge:item_exists",
        "item": "minecraft:stick"
      }
    }
  ]
}
```

- __fixItemAtKey(Object obj, String key)__
  - Within the top-level `key`, recursively replace `{ "item": "…" }` → `{ "id": "…" }`.

```js
  event.fixItemAtKey([
    /^create:crushing\/gloomslate_/,
    /^create:crushing\/sculk_stone_/,
    /^create:cutting\/.*echo_/
  ],
  "results")
```
Changes (at key `results`)
```diff
{
  "type": "create:crushing",
  "ingredients": [
    {
      "item": "deeperdarker:gloomslate_coal_ore"
    }
  ],
  "processingTime": 250,
  "results": [
    {
-     "item": "minecraft:coal",
+     "id": "minecraft:coal",
      "count": 2
    },
    {
      "chance": 0.75,
-     "item": "minecraft:coal"
+     "id": "minecraft:coal"
    },
    {
-     "item": "create:experience_nugget"
+     "id": "create:experience_nugget"
    },
    {
      "chance": 0.125,
-     "item": "deeperdarker:cobbled_gloomslate"
+     "id": "deeperdarker:cobbled_gloomslate"
    }
  ],
  "neoforge:conditions": [
    {
      "type": "neoforge:mod_loaded",
      "modid": "create"
    }
  ]
}
```

- __disable(Object obj)__
  - Disables recipes by creating/appending a false condition to `neoforge:conditions`.
```js
  event.disable(/^farmingforblockheads:market\//)
```
```diff
{
+ "neoforge:conditions": [{"type": "neoforge:false"}],
  "type": "farmingforblockheads:market",
  "category": "farmingforblockheads:seeds",
  "preset": "actuallyadditions:seeds",
  "result": {
    "item": "actuallyadditions:coffee_seeds"
  }
}
```

- __ignoreWarning(Object obj)__
  - Suppresses warnings for selected recipes. Useful for edge cases like Silent Gear ingredients that are evaluated in a later stage, so you can silence them.

---

### RecipeEntry methods

A recipe entry is what is returned from the getEntry for example.
You can call `id()` to get the id of the recipe or `json()` to get the json object.

Also there are many methods that also exists on the top class, for example:
- __ignoreWarning()__
- __disable()__
- __fixItemAtKey(String key)__
- __fixCondition()__

Examples:
```js
event.getEntry("modid:path").forEach(entry => entry.ignoreWarning())
event.getEntry("modid:path2").forEach(entry => entry.disable())
event.getEntry("modid:path3").forEach(entry => entry.fixItemAtKey("results"))
event.getEntry("modid:path3").forEach(entry => entry.fixCondition())

```


- __fromPath(String path)__ and __fromPath(String path, String expectedValue)__
  - Navigate by dotted path with optional array indices, returns an optional pair (first is the parent json, second is the value itself); with optional terminal value check.

Example: You want to walk `key` -> `/` -> `categories`
```json
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "group": "silentgear:blueprints/necklace",
  "key": {
    "#": {
      "tag": "silentgear:blueprint_paper"
    },
    "/": {
      "type": "silentgear:material",
      "categories": [
        "metal"
      ],
      "gear_type": "silentgear:curio",
      "part_type": "silentgear:main"
    }
  },
  "pattern": [
    "/#/",
    "# #",
    "###"
  ],
  "result": {
    "count": 1,
    "id": "silentgear:necklace_blueprint"
  }
}
```
```js
event.getEntry("modid:path").forEach(entry => {
  entry.fromPath("key./.categories").ifPresent(result => result.second.add("my_new_category_item"))
  // result.first is the parent ("/", json object)
  // result.second is value of categories (a json array)

  // You can also add a value to be checked and only returns the value if it checks true
  entry.fromPath("key./.gear_type", "silentgear:curio").ifPresent(result => // so something with it)

})
```

- __replaceValueAtKey(String root, String key, String oldValue, String newValue)__
  - Under top-level `root`, find `key` occurrences and replace exact matches of `oldValue` with `newValue`.
  - `newValue` is parsed leniently: valid JSON inserts as JSON, otherwise as a string.

```js
// This will start at root "key", looking for "tag" that contains value "c:glass/colorless" and replace with "c:glass_blocks/colorless"
event.getEntry("modid:path").forEach(entry => entry.replaceValueAtKey("key", "tag", "c:glass/colorless", "c:glass_blocks/colorless"))
```
```diff
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "key": {
    "#": {
      "item": "productivetrees:time_traveller_planks"
    },
    "I": {
-     "tag": "c:glass/colorless"
+     "tag": "c:glass_blocks/colorless"
    },
    "S": {
      "tag": "c:strings"
    }
  },
  "pattern": [
    "###",
    "SIS",
    "###"
  ],
  "result": {
    "id": "productivetrees:time_traveller_display"
  }
}
```

- __renameKey(String oldKey, String newKey, boolean toArray)__
  - If `oldKey` exists, adds `newKey` with the same value; wraps into an array if `toArray` and not already an array. Removes `oldKey`.

```js
event.getEntry("modid:path").forEach(entry => {
  entry.renameKey("result", "results", true)
  entry.renameKey("ingredient", "ingredients", true)
})
```

```diff
{
  "type": "createaddition:charging",
- "ingredient": {
+ "ingredients": [{
    "item": "ae2:certus_quartz_crystal"
- },
+ }],
- "result": {
+ "results": [{
    "count": 1,
    "id": "ae2:charged_certus_quartz_crystal"
- },
+ }],
  "energy": 10000,
  "max_charge_rate": 200,
  "neoforge:conditions": [
    {
      "type": "neoforge:mod_loaded",
      "modid": "ae2"
    }
  ]
}
```

- __addItemTagCondition(String tag)__
  - Adds `neoforge:not` of `neoforge:tag_empty` for the given tag under `neoforge:conditions`.

```js
event.getEntry("modid:path").forEach(entry => entry.addItemTagCondition("c:ingots/copper"))
```
```diff
{
  "type": "modid:recipe",
+ "neoforge:conditions": [
+   { "type": "neoforge:not", "value": { "type": "neoforge:tag_empty", "tag": "c:ingots/copper" } }
+ ]
}
```

- __addConditionsFromKey(String key)__
  - Scans under `key` and adds conditions:
    - `item` (ingredients) or `id` (itemstacks) → `neoforge:item_exists`
    - `tag` → `neoforge:not` of `neoforge:tag_empty`

```js
event.getEntry("modid:path").forEach(entry => entry.addConditionsFromKey("ingredients")})
```
```diff
{
+ "neoforge:conditions": [
+   { "type": "neoforge:not", "value": { "type": "neoforge:tag_empty", "tag": "minecraft:small_flowers" } },
+   { "type": "neoforge:not", "value": { "type": "neoforge:tag_empty", "tag": "create:upgrade_aquatic/coral" } },
+   { "type": "neoforge:item_exists", "item": "minecraft:bone_meal" }
+ ],
  "type": "minecraft:crafting_shapeless",
  "category": "misc",
  "ingredients": [
    {
      "tag": "minecraft:small_flowers"
    },
    {
      "tag": "minecraft:small_flowers"
    },
    {
      "tag": "create:upgrade_aquatic/coral"
    },
    {
      "item": "minecraft:bone_meal"
    }
  ],
  "result": {
    "count": 2,
    "id": "create:tree_fertilizer"
  }
}
```

- __addModConditionFromType()__
  - Adds `neoforge:mod_loaded` with the namespace as `modid`.

```js
event.getEntry("modid:path").forEach(entry => entry.addModConditionFromType())
```
```diff
{
+ "neoforge:conditions": [
+   { "type": "neoforge:mod_loaded", "modid": "elementalcraft" },
+ ],
  "type": "elementalcraft:pureinfusion",
  "element_amount": 60000,
  "ingredients": {
    "air": {
      "type": "productivebees:component",
      "components": {
        "minecraft:entity_data": {
          "type": "productivebees:air_crystal",
          "id": "productivebees:configurable_bee"
        }
      },
      "items": "productivebees:spawn_egg_configurable_bee"
    },
    "earth": {
      "type": "productivebees:component",
      "components": {
        "minecraft:entity_data": {
          "type": "productivebees:earth_crystal",
          "id": "productivebees:configurable_bee"
        }
      },
      "items": "productivebees:spawn_egg_configurable_bee"
    },
    "fire": {
      "type": "productivebees:component",
      "components": {
        "minecraft:entity_data": {
          "type": "productivebees:fire_crystal",
          "id": "productivebees:configurable_bee"
        }
      },
      "items": "productivebees:spawn_egg_configurable_bee"
    },
    "pure_infuser": {
      "item": "elementalcraft:pure_element_holder_core"
    },
    "water": {
      "type": "productivebees:component",
      "components": {
        "minecraft:entity_data": {
          "type": "productivebees:water_crystal",
          "id": "productivebees:configurable_bee"
        }
      },
      "items": "productivebees:spawn_egg_configurable_bee"
    }
  },
  "output": {
    "components": {
      "minecraft:entity_data": {
        "type": "productivebees:pure_crystal",
        "id": "productivebees:configurable_bee"
      }
    },
    "count": 1,
    "id": "productivebees:spawn_egg_configurable_bee"
  }
}
```

- __addItemCondition(String item)__
  - Adds `neoforge:item_exists` for the given `item`.

```js
event.getEntry("modid:path").forEach(entry => entry.addItemCondition("alltheores:aluminum_rod"))
```
```diff
{
  "type": "modid:recipe",
+ "neoforge:conditions": [ { "type": "neoforge:item_exists", "item": "alltheores:aluminum_rod" } ]
}
```




## noOp

WIP

## beforeRecipes

This event is meant to be used to edit jsons directly when you need to fix something that modders forgot or did wrong, like a mod check, item check, tag check, fix typos, update legacy codecs, etc...

### Usage

```js
ServerEvents.beforeRecipes(event => {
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

Record components: `id()` (ResourceLocation), `json()` (JsonObject)

- __fromPath(String path)__ and __fromPath(String path, String expectedValue)__
  - Navigate by dotted path with optional array indices, returning parent/current pair; with optional terminal value check. No JSON changes.

- __ignoreWarning()__
  - Suppress warnings for this specific recipe. No JSON changes.

- __disable()__
  - Same effect as class-level disable: merges `{ "neoforge:conditions": [ { "type": "neoforge:false" } ] }`.

- __fixItemAtKey(String key)__
  - Same transformation as class-level `fixItemAtKey`.

- __replaceValueAtKey(String root, String key, String oldValue, String newValue)__
  - Under top-level `root`, find `key` occurrences and replace exact matches of `oldValue` with `newValue`.
  - `newValue` is parsed leniently: valid JSON inserts as JSON, otherwise as a string.
  - Example (root = `ingredients`, key = `key`):
```json
{
  "ingredients": [
    { "key": "minecraft:stick" },
    { "key": "minecraft:planks" }
  ],
  "key": "minecraft:planks"
}
```
```json
{
  "ingredients": [
    { "key": "minecraft:stick" },
    { "key": "minecraft:oak_planks" }
  ],
  "key": "minecraft:planks"
}
```

- __fixCondition()__
  - Same migration as class-level `fixCondition`.

- __renameKey(String oldKey, String newKey, boolean toArray)__
  - If `oldKey` exists, adds `newKey` with the same value; wraps into an array if `toArray` and not already an array. Does not remove `oldKey`.
  - Before → After:
```json
{ "ingredient": { "item": "minecraft:stick" } }
```
```json
{
  "ingredient": { "item": "minecraft:stick" },
  "ingredients": [ { "item": "minecraft:stick" } ]
}
```

- __addItemTagCondition(String tag)__
  - Adds `neoforge:not` of `neoforge:tag_empty` for the given tag under `neoforge:conditions`.
  - Before → After:
```json
{ "type": "modid:recipe" }
```
```json
{
  "type": "modid:recipe",
  "neoforge:conditions": [
    { "type": "neoforge:not", "value": { "type": "neoforge:tag_empty", "tag": "c:ingots/copper" } }
  ]
}
```

- __addConditionsFromKey(String key)__
  - Scans under `key` and adds conditions:
    - `item` or `id` → `neoforge:item_exists`
    - `tag` → `neoforge:not` of `neoforge:tag_empty`
  - Before → After:
```json
{
  "ingredients": [
    { "item": "minecraft:stick" },
    { "tag": "c:ingots/iron" }
  ]
}
```
```json
{
  "ingredients": [
    { "item": "minecraft:stick" },
    { "tag": "c:ingots/iron" }
  ],
  "neoforge:conditions": [
    { "type": "neoforge:item_exists", "item": "minecraft:stick" },
    { "type": "neoforge:not", "value": { "type": "neoforge:tag_empty", "tag": "c:ingots/iron" } }
  ]
}
```

- __addModConditionFromType()__
  - If top-level `type` is a namespaced id, adds `neoforge:mod_loaded` with the namespace as `modid`.
  - Before → After:
```json
{ "type": "modid:recipe_kind" }
```
```json
{
  "type": "modid:recipe_kind",
  "neoforge:conditions": [ { "type": "neoforge:mod_loaded", "modid": "modid" } ]
}
```

- __addItemCondition(String item)__
  - Adds `neoforge:item_exists` for the given `item`.
  - Before → After:
```json
{ "type": "modid:recipe" }
```
```json
{
  "type": "modid:recipe",
  "neoforge:conditions": [ { "type": "neoforge:item_exists", "item": "minecraft:stick" } ]
}
```

---

### Quick usage patterns

- __Disable all recipes from a mod__: `disable("@modid")`
- __Convert legacy conditions across matches__: `fixCondition(/modid:.*_recipe/)`
- __Fix item/id under key__: `fixItemAtKey("@modid", "ingredients")`
- __Add mod condition from recipe type__:
  - `getEntry("@modid").forEach(RecipeEntry::addModConditionFromType)`


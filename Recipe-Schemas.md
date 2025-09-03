You should prefer to use Addons when available, as they adds more support to the mod and can customize recipe arguments for easier usage.

Addons available:

[KubeJS Actually Additions - by Relentless](https://www.curseforge.com/minecraft/mc-mods/kubejs-actually-additions)

If you apply the addon, you need to check their doc on how they work on the recipes, as those will probably NOT be the same as here.

# Actually Additions (actuallyadditions)
Supports filtering/replace by input/output: **Yes**

```js
ServerEvents.recipes(event => {
  const aa = event.recipes.actuallyadditions
  // your recipes here 
}
```

### coffee_ingredient 
<img width="615" height="538" alt="image" src="https://github.com/user-attachments/assets/706b50d1-1b6b-4db9-bd40-322980bf30cb" />

```js
  // required: ingredient, max_amplifier (number)
  // optional: .effects([{effect: mod:effect_here, amplifier: number, duration: ticks},{...}])
  // optional: .extra_text("Some text description")
  aa.coffee_ingredient("silentgear:axe", 3)
  aa.coffee_ingredient("#enderio:fused_quartz_ea", 3)
    .effects([{"effect":"apothic_attributes:bleeding","amplifier":2,"duration":107},{"effect":"apothic_attributes:detonation","amplifier":1,"duration":125},{"effect":"irons_spellbooks:vex_timer","amplifier":4,"duration":177},{"effect":"irons_spellbooks:airborne","amplifier":1,"duration":84},{"effect":"apothic_attributes:detonation","amplifier":5,"duration":180}])
  aa.coffee_ingredient("#silentgear:blueprints/trident", 1)
    .effects([{"effect":"ars_nouveau:immolate","amplifier":1,"duration":133}])
    .extra_text("Some Extra Text here?")
```
### color_change
Atomic Reconstructor with Lens of Color

<img width="541" height="623" alt="image" src="https://github.com/user-attachments/assets/275c56d3-978a-4146-bf47-5becd21944c3" />

```js
  // required: result (itemstack), ingredient
  aa.color_change("minecraft:yellow_shulker_box", "minecraft:orange_shulker_box")
```

### copy_nbt
Works like a smithing table but on crafting table that preserves NBT/Components of a target item

```js
  // Same as any shaped recipe, but the target to be copied the NBT from needs to be:
  // {type: "actuallyadditions:target_nbt", base: JsonIO.toObject(Ingredient.of("mod_id:item_id"))}
  aa.copy_nbt("minecraft:netherite_chestplate",["NNN","NDN","NNN"],{N:"minecraft:netherite_ingot", D: {type: "actuallyadditions:target_nbt", base: JsonIO.toObject(Ingredient.of("minecraft:diamond_chestplate"))}})
```
### copy_nbt_shapeless
Same as above but with shapeless recipe.
### crushing

```js
  // required: results, ingredient
  // result without secondary should be with {stack:"empty",chance:0} as secondary:
  // [{"stack":"2x minecraft:apple"},{stack:"empty",chance:0}]
  // with secondary should be like this:
  // [{"stack":"4x minecraft:dirt"},{"stack":"8x minecraft::pumpkin_seeds","chance":0.25}]
  aa.crushing([{"stack":"62x enderio:clear_glass_ep_purple"},{"stack":"3x everycomp:c/twilightforest/mining_window_pane","chance":0.442056}], "#c:ingots/redstone_alloy")
  aa.crushing([{"stack":"33x actuallyadditions:phantom_liquiface"},{"stack":"empty","chance":0}], "allthecompressed:glass_7x")
  aa.crushing([{"stack":"33x enderio:extraction_speed_upgrade_3"},{"stack":"empty","chance":0}], "irons_spellbooks:scroll")
```
### empowering

### fermenting

### laser

### liquid_fuel

### mining_lens

### pressing
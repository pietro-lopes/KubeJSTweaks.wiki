You should prefer to use Addons when available, as they add more support to the mod and can customize recipe arguments for easier usage.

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

```js
  // required: result (itemstack 1 qty only), base (ingredient on empowering), modifiers (4 ingredients, one on each display stand)
  // optional: .color(hex) like .color(0xFFEEBB), default is 0xFFFFFF
  // optional: .energy(number), default is 5000
  // optional: .duration(ticks_number), default is 50
  // for reference: AA uses 50 ticks and 5000 energy for non-block items
  // for reference: AA uses 500 ticks and 50000 energy for block items

  aa.empowering("immersiveengineering:siren", "create:propeller", ["#sereneseasons:winter_crops","#minecraft:fences","#c:coal","immersiveengineering:toolupgrade_railgun_scope"])
  aa.empowering("everycomp:c/twilightforest/mangrove_window_pane", "#c:obsidians/normal", ["ae2:light_gray_smart_dense_cable","minecraft:blackstone_slab","minecraft:stripped_mangrove_log","#enderio:fused_quartz"])
    .color(0xA3DA49)
  aa.empowering("create:raw_zinc_block", "#enderio:clear_glass_da", ["#create:sandpaper","#c:sheetmetals/lead","#ars_nouveau:magic_boots","immersiveengineering:stick_iron"])
    .color(0xE2AEB4)
    .energy(25694)
  aa.empowering("minecraft:acacia_stairs", "#c:buckets/hydrogen_chloride", ["farmersdelight:melon_popsicle","#c:plastics","#c:storage_blocks/tomato","minecraft:bamboo_slab"])
    .color(0xBC4E48)
    .energy(49442)
    .duration(381)

```

### fermenting
```js
  // required: result (fluid_stack), ingredient (fluid_stack)
  // optional: .duration(ticks_number), default is 100
  // for reference: AA uses 80mb per 100 ticks

  aa.fermenting("80x justdirethings:refined_t4_fluid_source", "80x immersiveengineering:high_power_biodiesel")
  aa.fermenting("80x enderio:fluid_dew_of_the_void_still", "80x irons_spellbooks:rare_ink").duration(100)

```
### laser
```js
  // required: result (itemstack, 1x), ingredient, energy cost

  aa.laser("ars_nouveau:sourcestone", "#c:raw_materials/replica", 4598)
  aa.laser("industrialforegoing:conveyor_blinking_upgrade", "silentgear:hammer", 14681)

```
### liquid_fuel

### mining_lens

### pressing
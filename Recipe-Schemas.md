# Actually Additions (actuallyadditions)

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

  aa.coffee_ingredient("minecraft:vine", 5)
  aa.coffee_ingredient("#c:dyed/purple", 5)
    .effects([{"effect":"apothic_attributes:bleeding","amplifier":2,"duration":194},{"effect":"ars_nouveau:gravity","amplifier":3,"duration":92},{"effect":"minecraft:infested","amplifier":1,"duration":104}])
  aa.coffee_ingredient("#c:storage_blocks/insanite", 5)
    .effects([{"effect":"immersiveengineering:conductive","amplifier":0,"duration":34},{"effect":"minecraft:dolphins_grace","amplifier":1,"duration":37},{"effect":"irons_spellbooks:ascension","amplifier":4,"duration":107},{"effect":"irons_spellbooks:chilled","amplifier":0,"duration":149},{"effect":"immersiveengineering:flammable","amplifier":5,"duration":126},{"effect":"minecraft:health_boost","amplifier":5,"duration":103}])
   .extra_text("Some Extra Text here?")

  aa.coffee_ingredient("minecraft:sunflower", 5)
  aa.coffee_ingredient("#c:foods/raw_salmon", 4)
    .effects([{"effect":"apothic_attributes:detonation","amplifier":3,"duration":84},{"effect":"minecraft:unluck","amplifier":0,"duration":163},{"effect":"ars_nouveau:mana_regen","amplifier":3,"duration":41}])
  aa.coffee_ingredient("justdirethings:celestigem", 1)
    .effects([{"effect":"minecraft:absorption","amplifier":0,"duration":195},{"effect":"ars_nouveau:shocked","amplifier":5,"duration":40}])
    .extra_text("Some Extra Text here?")

  aa.coffee_ingredient("allthecompressed:honey_block_8x", 2)
  aa.coffee_ingredient("#silentgear:grader_catalysts/tier1", 5)
    .effects([{"effect":"irons_spellbooks:angel_wings","amplifier":0,"duration":134},{"effect":"apothic_attributes:knowledge","amplifier":2,"duration":121},{"effect":"irons_spellbooks:thunderstorm","amplifier":3,"duration":66},{"effect":"immersiveengineering:slippery","amplifier":1,"duration":30}])
  aa.coffee_ingredient("#c:sands/colorless", 4)
    .effects([{"effect":"minecraft:infested","amplifier":5,"duration":177},{"effect":"minecraft:levitation","amplifier":5,"duration":173}])
    .extra_text("Some Extra Text here?")

  aa.coffee_ingredient("industrialforegoing:sewage_composter", 2)
  aa.coffee_ingredient("#c:gems/black_quartz", 1)
    .effects([{"effect":"immersiveengineering:flammable","amplifier":0,"duration":169},{"effect":"ars_nouveau:shielding","amplifier":5,"duration":89},{"effect":"minecraft:mining_fatigue","amplifier":4,"duration":91},{"effect":"irons_spellbooks:heartstop","amplifier":2,"duration":152},{"effect":"ars_nouveau:snared","amplifier":0,"duration":35},{"effect":"ars_nouveau:magic_find","amplifier":4,"duration":88},{"effect":"ars_nouveau:magic_find","amplifier":3,"duration":165},{"effect":"immersiveengineering:stunned","amplifier":4,"duration":147}])
  aa.coffee_ingredient("ae2:name_press", 1)
    .effects([{"effect":"irons_spellbooks:blight","amplifier":3,"duration":44},{"effect":"minecraft:unluck","amplifier":0,"duration":93}])
    .extra_text("Some Extra Text here?")
```
### color_change
Atomic Reconstructor with Lens of Color

<img width="541" height="623" alt="image" src="https://github.com/user-attachments/assets/275c56d3-978a-4146-bf47-5becd21944c3" />

```js
  // required: result (itemstack), ingredient
  aa.color_change("immersiveengineering:treated_wood_vertical", "mekanism:creative_chemical_tank")
  aa.color_change("minecraft:potion", "#minecraft:wooden_slabs")
  aa.color_change("minecraft:enchanted_book", "#c:storage_blocks/raw_zinc")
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

### empowering

### fermenting

### laser

### liquid_fuel

### mining_lens

### pressing
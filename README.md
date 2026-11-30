# Gunter MongoDB seed data

The seed files use MongoDB Extended JSON v2. Catalogs are arrays of documents, and the two `main.json` files each hold a single document. Every top-level document has a stable `_id`. Russian display names and game text are stored as values under English field names. Render `rich_description`, `prerequisites_markdown`, and `content_markdown` as Markdown.

| File | Collection |
| --- | --- |
| `main.json` | `configurations` |
| `Class.json` | `classes` |
| `Race.json` | `races` |
| `Effects.json` | `effects` |
| `TypesDamage.json` | `damage_types` |
| `casts.json` | `spells` |
| `traits.json` | `traits` |
| `bonus.json` | `bonuses` |
| `levels.json` | `levels` |
| `buffs.json` | `buffs` |
| `item-categories.json` | `item_categories` |
| `armor-types.json` | `armor_types` |
| `weapons.json` | `weapons` |
| `armor.json` | `armor` |
| `shields.json` | `shields` |
| `catalysts.json` | `catalysts` |
| `auxiliary-equipment.json` | `auxiliary_equipment` |
| `alchemy-abilities.json` | `alchemy_abilities` |
| `potions.json` | `potions` |
| `ointments.json` | `ointments` |
| `crystals.json` | `crystals` |
| `urls.json` | `rules_links` |
| `../rpg-tools/character/main.json` | `characters` |

From this directory, set `RPG_MONGODB_URI` to the target connection string, including the database name. See the [MongoDB Database Tools documentation](https://www.mongodb.com/docs/database-tools/mongoimport/) for authentication and connection options.

```sh
(
  set -eu
  : "${RPG_MONGODB_URI:?Set a MongoDB URI with the target database}"
  mongoimport --uri "$RPG_MONGODB_URI" --collection configurations --file main.json --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection classes --file Class.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection races --file Race.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection effects --file Effects.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection damage_types --file TypesDamage.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection spells --file casts.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection traits --file traits.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection bonuses --file bonus.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection levels --file levels.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection buffs --file buffs.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection item_categories --file item-categories.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection armor_types --file armor-types.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection weapons --file weapons.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection armor --file armor.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection shields --file shields.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection catalysts --file catalysts.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection auxiliary_equipment --file auxiliary-equipment.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection alchemy_abilities --file alchemy-abilities.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection potions --file potions.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection ointments --file ointments.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection crystals --file crystals.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection rules_links --file urls.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection characters --file ../rpg-tools/character/main.json --stopOnError
)
```

`mongoimport` inserts by default. For collections managed exclusively as seed data, `--mode upsert` replaces matching documents by `_id` on subsequent imports.

## Schema notes

- Each equipment record, ammunition profile, and character inventory item has one `item_category` matching `item_categories.tag`. The Other category has an empty tag (`""`). A weapon’s `category` still identifies its weapon group. An armor item’s `armor_type_id` identifies its armor class, while `item_category` distinguishes armor from helmets.
- Shield roll modifiers use shared buff tags. `successful_block_previous_action` means that the attack bonus applies to the action immediately after a successful block. [Shield rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/снаряжение/щиты)
- Catalyst `efficiency_multiplier` uses 1 as the baseline. A magical class can use one active catalyst at a time across all catalyst types. Jewelry uses `weight_range` because the weight varies by piece. [Catalyst rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/снаряжение/катализаторы)
- Equipped backpacks and belts use a single shared quality rank. Backpack `weight` modifiers change carrying capacity. Apply the carried-item `weight_reduction` divisor once, respecting its armor scope. With two or more backpacks, the belt count is capped at one. Each belt slot takes a tiny item weighing up to 20 units. The first two item uses from a belt can be bonus actions. [Auxiliary equipment rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/снаряжение/вспомогательное)
- Damage-triggered statuses use `status_effect.effect_id` to reference `effects._id`. `per_damage` awards levels for complete damage increments, and `damage_thresholds` picks the highest threshold reached. `damage_scope` identifies rules that use one hit or the action total. `application_check`, `accumulation_check`, and `escalation_check` distinguish initial application from stacking or worsening an active effect. `effect_level` in a threshold formula is the status level used for that check. [Damage and status rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/виды-урона)
- `additional_status_effect_ids` points to shared `effects` entries with their own triggers. Evaluate a shared trigger once per qualifying event even if several damage types point to it. Pain shock uses this route. Madness, fatigue, poisoning, fear, and stagger have their own application conditions in `Effects.json`. [Status effects](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/виды-урона/статус-эффекты)
- A bleeding level’s `hp_loss_per_turn` is subtracted directly from HP while that level is active, starting at `first_hp_loss_timing`. Hunger uses the selected rank’s roll and attribute modifiers. Satiety lasts `duration_minutes`, and severe and extreme hunger multiply movement by `movement_multiplier`.
- Potion and ointment `ability_ids` resolve to `alchemy_abilities._id`. Ability effects reference shared buff tags, damage types, and cataloged statuses where applicable. `quality_multipliers[N - 1]` gives the multiplier for quality rank `N`. A crystal with `unlimited_capacity: true` has a null numeric capacity. [Alchemy rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/крафтинг/алхимия-и-ковка/зелья-смазки-и-кристаллы)
- Equipment and armor-type `modifiers[].tag` resolve to `buffs.slug`. A signed `add` value represents a bonus or penalty. A `stat` targets one named attribute or skill, and `stat_choices` allows the player to select one. All modifier `conditions` must match. `distance_sticks` measures attack distance, `blocked_last_turn` records a successful block on the preceding turn, and `visor_raised` records the current visor position. A `set` modifier forces the final value of its target roll.
- Armor `armor_type_id` refers to `armor_types._id`. For layered armor, use the highest equipped type rank for class modifiers. A null `armor_type_id` marks unclassified equipment. `kd_type` gives the protection grade of the item. Apply the slashing conversion once, using the matching rule in either the armor-type or damage-type catalog. [Armor rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/снаряжение/броня)
- Weapon attack modes carry typed damage components. Ranged weapons carry ammunition profiles with damage, weight, and range. Ammunition range represents the distance before a range penalty. Other weapon conditions can still affect the roll. [Weapon rules](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/снаряжение/оружие)
- Each level grants the listed rewards when reached. Spend `class_points` to increase class rank. Each `trait_choices` entry grants its `count` from any of its allowed `categories`. Common traits use the catalog key `general`. Level 19 permits a `legendary` choice, and the current catalog contains entries through `epic`. The `unlocks_development_level` field records any new development tier.
- `rounding_rules.default_mode` selects an integer code from `modes`. `normal` (0) rounds to nearest with ties away from zero, `round_down` (1) rounds toward negative infinity, and `round_up` (2) rounds toward positive infinity.
- Trait categories are `origin`, `general`, `rare`, and `epic`. `sort_order` follows the source page within each category. Each trait links to its original entry. Origin traits describe starting equipment and familiarity at level 1. The GM may set exceptions or restrictions. [Origin traits](https://sites.google.com/view/dnd-by-g0tcha/главная-страница/создание-персонажа/черты/черты-происхождения?authuser=0)
- Trait `tags` list numeric attribute and skill prerequisites. Each tag has a `stat` matching a character field, an inclusive `operator` (`gte` or `lte`), and a numeric `value`. All tags must pass. An empty array means there is no numeric stat threshold. `prerequisites_markdown` lists the full eligibility rules.
- Each bonus rule applies when all its `tags` match. An empty list applies unconditionally. `in` and `not_in` compare the character’s `class_id` with a list of class ObjectIds. Matching milestone effects accumulate. `effects` declare an `add`, `multiply`, or `set` operation with a literal value or arithmetic formula. Formulas use character fields, the class’s `health_multiplier`, and the calculated `perception_modifier`. Qualitative outcomes appear in `rich_description`.
- Spell `type` values are `standard`, `forbidden`, `secret`, and `cursed`. `is_nature` records the former `(@)` marker. `school_code` preserves the numeric school code, while `school` and `components` use English identifiers. Class-specific spell definitions live in the class document or a branch tier’s `spells` array.
- The catalog preserves the legacy school codes for Клетка душ (`necromancy`) and Терраформирование (`evocation`). The site lists them under enchantment and transmutation, respectively. [Magic rules](https://sites.google.com/view/rulesdndgunter/%D0%BC%D0%B0%D0%B3%D0%B8%D1%8F)
- `stat_modifiers` preserves the legacy pair as `{ "value": ..., "roll": ... }`. Class branches have English `slug` values and numeric `tiers[].rank`. The original class and race list positions are available as `sort_order`.
- A class's `spell_slots` sets its starting preparation capacity. Each purchased branch tier adds its own `spell_slots` to that total. An omitted tier value counts as zero. [Class rules](https://sites.google.com/view/rulesdndgunter/%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D1%8B?authuser=0)
- The character embeds spells, abilities, inventory, and journal entries. Its class, race, and active status effects carry ObjectId references. The embedded Elemental Projectile uses the catalog spell’s `_id`. `spells_in_use` and `spells_in_deck` refer to entries in the character’s embedded `spells` array.
- Damage types record armor multipliers, damage modifiers, and status-effect triggers. `mental_armor_flag` preserves the original `МентальноеКД` flag. The published rules supply physical damage, the head-hit condition for bludgeoning, and the divine, necrotic, and sonic rules. [General rules](https://sites.google.com/view/rulesdndgunter/%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0)
- The published effect rules supply the strict roll thresholds, hunger levels from −1 through 5, encumbrance, and the four burning thresholds. Rage and the no-debuff damage option come from the legacy config. [Status effects](https://sites.google.com/view/rulesdndgunter/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D1%8D%D1%84%D1%84%D0%B5%D0%BA%D1%82%D1%8B)
- The WPF `dnd-helper` loader expects the legacy pipe-delimited `Casts` and the previous JSON schemas. It needs a migration before it can consume these files.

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
  mongoimport --uri "$RPG_MONGODB_URI" --collection rules_links --file urls.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection characters --file ../rpg-tools/character/main.json --stopOnError
)
```

`mongoimport` inserts by default. For collections managed exclusively as seed data, `--mode upsert` replaces matching documents by `_id` on subsequent imports.

## Schema notes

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

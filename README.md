# Gunter MongoDB seed data

The JSON files in this directory are MongoDB Extended JSON v2 arrays. Each element is a collection document with a stable `_id`. Russian display names and game text are stored as values under English field names. Render `rich_description` and `content_markdown` as Markdown.

| File | Collection |
| --- | --- |
| `Class.json` | `classes` |
| `Race.json` | `races` |
| `Effects.json` | `effects` |
| `TypesDamage.json` | `damage_types` |
| `casts.json` | `spells` |
| `urls.json` | `rules_links` |
| `../rpg-tools/character/main.json` | `characters` |

From this directory, set `RPG_MONGODB_URI` to the target connection string, including the database name. The character file contains a single document. See the [MongoDB Database Tools documentation](https://www.mongodb.com/docs/database-tools/mongoimport/) for authentication and connection options.

```sh
(
  set -eu
  : "${RPG_MONGODB_URI:?Set a MongoDB URI with the target database}"
  mongoimport --uri "$RPG_MONGODB_URI" --collection classes --file Class.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection races --file Race.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection effects --file Effects.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection damage_types --file TypesDamage.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection spells --file casts.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection rules_links --file urls.json --jsonArray --stopOnError
  mongoimport --uri "$RPG_MONGODB_URI" --collection characters --file ../rpg-tools/character/main.json --stopOnError
)
```

`mongoimport` inserts by default. For collections managed exclusively as seed data, `--mode upsert` replaces matching documents by `_id` on subsequent imports.

## Schema notes

- Spell `type` values are `standard`, `forbidden`, `secret`, and `cursed`. `is_nature` records the former `(@)` marker. `school_code` preserves the numeric school code, while `school` and `components` use English identifiers. Class-specific spell definitions live in the class document or a branch tier’s `spells` array.
- The catalog preserves the legacy school codes for Клетка душ (`necromancy`) and Терраформирование (`evocation`). The site lists them under enchantment and transmutation, respectively. [Magic rules](https://sites.google.com/view/rulesdndgunter/%D0%BC%D0%B0%D0%B3%D0%B8%D1%8F)
- `stat_modifiers` preserves the legacy pair as `{ "value": ..., "roll": ... }`. Class branches have English `slug` values and numeric `tiers[].rank`. The original class and race list positions are available as `sort_order`.
- A class's `spell_slots` sets its starting preparation capacity. Each purchased branch tier adds its own `spell_slots` to that total. An omitted tier value counts as zero. [Class rules](https://sites.google.com/view/rulesdndgunter/%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D1%8B?authuser=0)
- The character embeds spells, abilities, inventory, and journal entries. Its class, race, and active status effects carry ObjectId references. The embedded Elemental Projectile uses the catalog spell’s `_id`. `spells_in_use` and `spells_in_deck` refer to entries in the character’s embedded `spells` array.
- Damage types record armor multipliers, damage modifiers, and status-effect triggers. `mental_armor_flag` preserves the original `МентальноеКД` flag. The published rules supply physical damage, the head-hit condition for bludgeoning, and the divine, necrotic, and sonic rules. [General rules](https://sites.google.com/view/rulesdndgunter/%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0)
- The published effect rules supply the strict roll thresholds, hunger levels from −1 through 5, encumbrance, and the four burning thresholds. Rage and the no-debuff damage option come from the legacy config. [Status effects](https://sites.google.com/view/rulesdndgunter/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D1%8D%D1%84%D1%84%D0%B5%D0%BA%D1%82%D1%8B)
- The WPF `dnd-helper` loader expects the legacy pipe-delimited `Casts` and the previous JSON schemas. It needs a migration before it can consume these files.

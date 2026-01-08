## Create shiny sprites for your cards
In Pokémon, a shiny is just a rare Pokémon with a different color that the rest of its species. So in Pokermon, one of the effects of the "Shiny" edition is to change a card's sprite to a shiny one. This requires 2 things : an image containing shiny sprites, and loading an atlas for it. (Note: if you don't define shiny sprites, the game won't crash or anything. The sprite won't change but the particles will still show and other effects will apply.)

Sprites for a specific card in the shiny image should be in the same position as in the non-shiny image. You can get an example of how Pokermon does it by checking `assets > 1x > Basic Series > AtlasJokersBasicGen01` and `AtlasJokersBasicGen01Shiny`.

The atlas' key should have the same name as the non-shiny atlas, ending with "Shiny" (ex: if your atlas for jokers has `joker` as its key, then your atlas for shiny jokers should have `jokerShiny` as its key).

## Create Pokermon content
### Create a Joker
##### Pokermon specific values
- `aux_poke`: If set to `true`, prevents Transformation from evolving a Pokémon into this Joker and `get_random_poke_key` from returning this Joker's key. Usually used on forms except Mega, such as the Rotom forms
- `item_req`: a `string` or table of `string` containing the name(s) of item(s) that can evolve this Pokémon
  - `evo_list`: a table of `itemname = joker_key`, for Pokémon that have multiple `item_req` (ex: `{waterstone = "j_poke_vaporeon", thunderstone = "j_poke_jolteon", firestone = "j_poke_flareon"}`)
- in `loc_vars(self, info_queue, card)`, include a call to `type_tooltip(self, info_queue, card)`
- `name`: The card's name, which will be used to define its key and can be used to automatically select its sprite (see the "Loading the Joker" section)
- `ptype`: Among `Grass`, `Fire`, `Water`, `Lightning`, `Psychic`, `Fighting`, `Colorless`, `Dark`, `Metal`, `Fairy`, `Dragon` and `Earth`. Leave this field empty if the `stage` is `Other`
- `rarity`: Pokermon introduces 2 new rarities:
  - `"poke_safari"` which can't appear in the shop or packs
  - `"poke_mega"` which is used for Mega Evolutions specifically
- `stage`: Among `"Baby"`, `"Basic"`, `"One"`, `"Two"`, `"Mega"` and `"Other"` for jokers that aren't Pokémon, such as Rival. Defines this Pokémon's evolutionary stage.
- `volatile`: `true` if this Joker has a Volatile effect. 

##### Loading the Joker
To load a Pokémon joker, there are some useful functions you'll want to use:
* `poke_load_atlas(joker)` and `poke_load_sprites(joker)`. The first one selects the correct atlas according to the joker's `name` field, and the second sets the `pos` and `soul_pos`. That means you don't have to manually set these fields when creating your joker. Call these functions before the next one if you want to use them.
* `pokermon.Pokermon(joker, prefix, atlas)` will load your Joker as if it was a Pokermon joker.
  - `joker`: the Joker item, the one that you'd pass to SMODS.Joker if you were loading a regular joker
  - `prefix`: your mod's prefix
  - `atlas`: true or false, whether you use an atlas of your own or a Pokermon atlas
* `pokermon.add_family(table)` will add the family in the table to the list of all Pokémon families. This is important for, among other things, Pokédex and Transformation. If a Pokémon is alone in its family, there's no need to define this table.
  - `table`: a table containing each name of the pokémon's family (ex: `{"charmander", "charmeleon", "charizard", "mega_charizard_x", "mega_charizard_y"}`).
  - If a Pokémon has different that are all defined in a single joker, you can replace the name by a table formatted as `{key = name, form = form_key}` (ex: `{"dunsparce", {key = "dudunsparce", form = 0}, {key = "dudunsparce", form = 1}}`)
  - You can also manually add entries to the `extended_family` table. This table is used by the Pokédex feature (right-clicking on a Pokémon to see its family) to show additionnal Pokémon that aren't directly part of this Pokémon's family but still have something to do with it (ex: `extended_family["tauros"] = {"miltank"}`).

### Create a Berry Juice
Shuckle destroys a consumable and creates a Berry Juice based on the set of the destroyed consumable (Tarot, Planet, Spectral, Item). If your mod creates a new kind of consumable and you want it to be compatible with Shuckle, create a consumable but instead of passing it to `SMODS.Consumable`, pass it to `pokermon.Juice(item, custom_prefix, set)`
* `item`: the consumable
* `custom_prefix`: your mod's prefix
* `set`: the consumable's set

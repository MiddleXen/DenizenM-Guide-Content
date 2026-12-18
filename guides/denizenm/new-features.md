New Commands And Tags
---------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

These are the things regular Denizen doesn't have that come in handy most often. The full list of changes is in [the DenizenM repository](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).

### Screen Effects: `posteffect`

This command puts a shader on a player's screen. It works on Minecraft **26.3 and newer**.

```dscript_green
- posteffect add effects:minecraft:blur
- wait 3s
- posteffect clear
```

![](images/posteffect_blur.png)

`add` adds an effect, `remove` takes one away, `set` replaces them all, and `clear` removes everything. `targets:` says who sees it; without it, that's the linked player. Effects from a resource pack are written the same way: `effects:my_pack:scary`.

`<player.post_effects>` returns the effects that are on right now. Note that an effect stays on even after the player rejoins, so don't forget `clear`.

### Biome Skies And Sounds

The `attribute` mechanism changes a biome's properties: the color of its sky and fog, music, particles, whether you can sleep there.

```dscript_green
biome_setup:
    type: world
    events:
        on server start:
        - adjust <biome[plains]> attribute:<map[sky_color=#ff4d6d;cloud_height=600]>
```

![](images/biome_sky.png)

The biome changes across the whole server at once. The changes are lost on restart, which is why they're applied in the `server start` event. Players who were already online see the new sky after rejoining.

All the property names are listed in [the documentation](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/biometag.attribute).

A couple more examples. No sleeping in the desert, and the player is told why:

```dscript_green
- adjust <biome[desert]> attribute:<map[bed_rule=<map[can_sleep=NEVER;error_message=<&c>It is far too hot to sleep here.]>]>
```

White ash drifting over the plains:

```dscript_green
- adjust <biome[plains]> attribute:<map[ambient_particles=<map[WHITE_ASH=0.12]>]>
```

The tag with the same name returns the current value: `<biome[desert].attribute[bed_rule]>`. It gives back a map in the same shape the mechanism takes, so you can save what you read and later put it back with `adjust`. Sounds read back with dots, though: write `AMBIENT_CAVE` and you'll read `AMBIENT.CAVE`. The mechanism accepts both.

On 26.3 and newer, `bed_rule` has two keys instead of `explodes`: `destroy_on_use` and `destroy_on_leave`. The old `explodes` still works and sets both.

### Teleporting Without A Stutter: `teleport ... async`

When you teleport a player far away, the server has to load the chunks there first, and everyone on it feels a stutter. With `async` the chunks load in the background, and the player moves once they're ready:

```dscript_green
- ~teleport <player> <[destination]> async
- narrate "You have arrived!"
```

The `~` makes the script wait for the arrival. Without it, the next line runs while the player is still in the old place.

### Sounds And Particles

**A sound that moves.** `playsound` normally plays at a point. With `source:` it comes from an entity and moves along with it:

```dscript_green
- playsound sound:entity_ender_dragon_growl source:<[boss]>
```

Don't give a location here: a sound comes either from a point or from an entity.

A sound from an entity stops by itself when the entity dies.

**A sound for certain players.** `- playsound <[location]> sound:block_note_block_bell targets:<player>` is only heard by the player you name.

**Particles from afar.** The client doesn't show particles beyond 32 blocks, even with a large visibility. The `forced` argument gets around that:

```dscript_green
- playeffect effect:end_rod at:<[location]> quantity:100 visibility:100 forced
```

**The snowball on 26.4.** Minecraft 26.4 removed the `item_snowball` particle, so `playeffect effect:item_snowball` gives an error there. It's now the item particle with a snowball:

```dscript_green
- playeffect effect:item special_data:[item=snowball] at:<[location]> quantity:10
```

### Moving The Vehicle Too

By default `look` and `teleport` only affect the entity you name. If it's riding something and everything should move together, add `with_vehicle`:

```dscript_green
- teleport <player> <[destination]> with_vehicle
```

### Several Block Properties At Once

`adjustblock` takes a map, so all the properties change in one line:

```dscript_green
- adjustblock <[location]> <map[direction=north;half=top]>
```

### Item Models

`custom_model_data` takes not just a number but the full set used by newer models: `floats`, `strings`, `flags` and `colors`.

```dscript_green
magic_wand:
    type: item
    material: stick
    display name: Magic Wand
    mechanisms:
        custom_model_data: <map[strings=<list[magic_wand]>]>
```

The old form with a number, `custom_model_data: 1000`, works too.

### The Equipment Event

`on <entity> equips|unequips ...` works for any entity and knows the `body` slot, which is horse and wolf armor. Instead of an item you can name a slot: `on player equips helmet`, `on wolf unequips body`. `<context.is_swap>` tells you whether one item was swapped for another rather than put into an empty slot.

### A Sign Without A Sign

The usual `on player changes sign` only fires when there really is a sign at that spot. Paper's `on player changes unchecked sign` fires before that check, for any sign edit. So it also catches fake signs shown with `showfake`, which makes them handy as a text input box.

The text the player wrote is in `<context.new>` as a list of lines, and the side of the sign in `<context.side>`. `<context.old>` may return nothing here, since there may be no real sign at all, so check it with `.exists` first.

### Useful Tags

| Tag | What it returns |
|---|---|
| `<player.item_in_hand.rarity_color>` | The item's rarity color |
| `<[location].find_entities.within[50].unsorted>` | Nearby entities, not sorted by distance. Faster when the order doesn't matter |
| `<util.is_main_thread>` | Whether the script is running on the main thread |
| `<util.current_time_nanos>` | Precise time, handy for measuring speed |
| `<util.current_thread>` | The name of the thread reading the tag |
| `<[a].dot_product[<[b]>]>` | Dot product of two lists of numbers |
| `<[values].activation[sigmoid]>` | Applies `relu`, `sigmoid` or `tanh` to each number, or `softmax` to the whole list |
| `<[rows].matrix_mul[<[vector]>]>` | Multiplies a matrix, a list of rows, by a vector |
| `<material[oak_shelf].chain_part>` | How a shelf joins its neighbours: `LEFT`, `CENTER`, `RIGHT` or `UNCONNECTED` |

Build the matrix for `matrix_mul` with `include_single`. Writing `<list[<list[1|0]>|<list[0|2]>]>` merges everything into one flat list, and there are no rows left:

```dscript_green
- define matrix <list_single[<list[1|0]>].include_single[<list[0|2]>]>
- narrate <[matrix].matrix_mul[3|4]>
```

This one narrates 3 and 8.

### Related Technical Docs

- [Posteffect command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/posteffect)
- [BiomeTag.attribute mechanism doc](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/biometag.attribute)
- [Teleport command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/teleport)
- [Playsound command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
- [Playeffect command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/playeffect)

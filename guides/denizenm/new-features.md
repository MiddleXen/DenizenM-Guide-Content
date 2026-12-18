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

**A sound for certain players.** `- playsound <[location]> sound:block_note_block_bell targets:<player>` is only heard by the player you name.

**Particles from afar.** The client doesn't show particles beyond 32 blocks, even with a large visibility. The `forced` argument gets around that:

```dscript_green
- playeffect effect:end_rod at:<[location]> quantity:100 visibility:100 forced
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

### Useful Tags

| Tag | What it returns |
|---|---|
| `<player.item_in_hand.rarity_color>` | The item's rarity color |
| `<[location].find_entities.within[50].unsorted>` | Nearby entities, not sorted by distance. Faster when the order doesn't matter |
| `<util.is_main_thread>` | Whether the script is running on the main thread |
| `<util.current_time_nanos>` | Precise time, handy for measuring speed |

### Related Technical Docs

- [Posteffect command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/posteffect)
- [BiomeTag.attribute mechanism doc](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/biometag.attribute)
- [Teleport command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/teleport)
- [Playsound command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
- [Playeffect command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/playeffect)

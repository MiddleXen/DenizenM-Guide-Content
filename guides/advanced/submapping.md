We Must Go Deeper: Submapping
-----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What Is A Map

A list stores values in order: first, second, third. A **map** (`MapTag`) stores them by name. The name is called a *key*, and you use it to get the value out.

Maps are useful when one thing has several properties. Compare:

```dscript_yellow
- define sword_name Excalibur
- define sword_damage 12
- define sword_price 500
```

```dscript_green
- definemap sword name:Excalibur damage:12 price:500
- narrate "<[sword.name]> costs <[sword.price]> coins"
```

In the second version everything about the sword is in one definition. You can pass it whole to another script, save it in a flag, or put it in a list next to other swords.

### Making A Map: `definemap`

A short map goes on one line, as above. With more data, it's easier to lay it out:

```dscript_green
- definemap kit:
    title: Starter Kit
    cost:
        coins: 50
        gems: 2
    items:
    - stone_sword
    - bread
```

A map can hold anything, including a list <span class="parens">(`items`)</span> and another map <span class="parens">(`cost`)</span>. A map inside a map is called a *submap*.

### Reading: A Dot Or `get`

A dot in a definition's name means "go inside":

```dscript_green
# 2
- narrate <[kit.cost.gems]>
# bread
- narrate <[kit.items].get[2]>
# The whole cost map: map@[coins=50;gems=2]
- narrate <[kit.cost]>
```

The `.get[]` tag does the same: `<[kit].get[title]>` and `<[kit.title]>` return the same thing. The dot is shorter, and it's what people normally use. You need `get` when the map didn't come from a definition, as in `<context.some_map.get[title]>`.

If the key's name is in another definition, insert it with a tag. Both forms work:

```dscript_green
- define key title
- narrate <[kit.<[key]>]>
- narrate <[kit].get[<[key]>]>
```

If the key doesn't exist, the tag errors. When that's a normal situation, add a fallback: `<[kit.discount].if_null[0]>`.

### Changing A Single Key

Plain `define` works with dots too. You don't have to create the map first, it appears on its own:

```dscript_green
- define stats.kills 10
- define stats.deaths 3
- define stats.kills:++
# map@[kills=11;deaths=3]
- narrate <[stats]>
# Remove one key
- define stats.deaths:!
```

[Data actions](/guides/basics/definitions) work on keys just as they do on regular definitions: `:++`, `:+:`, `:->:` and the rest.

There's also the `.with[key].as[value]` tag. It doesn't change the map, it returns a *copy* with the change. That's handy for passing on a changed version without touching the original:

```dscript_green
- define cheap_sword <[sword].with[price].as[100]>
```

### The Same In Flags

[Flags](/guides/basics/flags) understand dots in exactly the same way. Here are player homes, where each player can have as many as they like:

```dscript_green
home_task:
    type: task
    definitions: action|name
    script:
    - choose <[action]>:
        - case set:
            - flag <player> homes.<[name].escaped>:<player.location>
            - narrate "<&[base]>Home <&[emphasis]><[name]> <&[base]>saved."
        - case go:
            - if !<player.has_flag[homes.<[name].escaped>]>:
                - narrate "<&[error]>You have no home with that name."
                - stop
            - teleport <player> <player.flag[homes.<[name].escaped>]>
        - case list:
            - define names <player.flag[homes].keys.parse[unescaped].if_null[<list>]>
            - if <[names].is_empty>:
                - narrate "<&[error]>You have no homes yet."
                - stop
            - narrate "<&[base]>Your homes: <&[emphasis]><[names].formatted>"
```

Each home is a separate key inside one `homes` flag. So you get the list of homes for free: it's the map's keys, `<player.flag[homes].keys>`.

If the homes were in separate flags like `home_base`, `home_farm` and so on, getting a list of them would be much harder.

The reason for `.escaped` is explained on [the player commands page](/guides/basics/player-commands): without it, a dot in a home's name would turn into another level.

### Looping Over A Map

`foreach` can give you both the key and the value:

```dscript_green
- definemap prices apple:5 sword:120 bread:8
- foreach <[prices]> key:item as:price:
    - narrate "<[item]> costs <[price]>"
```

A few more useful tags:

| Tag | What it returns |
|---|---|
| `<[kit].keys>` | A list of the top-level keys |
| `<[sword].values>` | A list of the values |
| `<[kit].deep_keys>` | Every key, submaps included: `title`, `cost.coins`, `cost.gems`, `items` |
| `<[kit].contains[title]>` | Whether the key exists |
| `<[kit].size>` | How many keys there are |
| `<[a].include[<[b]>]>` | Two maps combined; where keys match, the second one wins |

### A List Of Maps

A list where every entry is a map suits almost any data: shop goods, quests, arena players.

```dscript_green
- definemap item name:sword price:120
- define shop:->:<[item]>
- definemap item name:bread price:8
- define shop:->:<[item]>
- define sorted <[shop].sort_by_number[get[price]]>
- foreach <[sorted]> as:item:
    - narrate "<[item.name]> - <[item.price]> coins"
```

Sorting and filtering lists like this is covered on [the list filters page](/guides/advanced/list-filters).

### Where It's Easy To Trip

#### Writing To The Root Wipes Everything Inside

```dscript_red
- define data.name Steve
- define data.level 5
- define data hello
# Error: the name key is gone, data is just text now
- narrate <[data.name]>
```

The whole `data` map got replaced by the word `hello`. Flags do the same: `- flag <player> homes:x` wipes every home. Sometimes that's exactly what you want: `- flag <player> homes:!` removes everything, including what's inside, in one command.

#### An Empty Map Stays Behind

If you remove the last key from a flag, the flag itself doesn't go away. It still holds an empty map, and `<player.has_flag[homes]>` still returns `true`. So to find out whether a player has any homes, check the number of keys rather than the flag, as the example above does.

#### Writing Inside Drops The Expiration

```dscript_red
- flag <player> quest:<map[target=zombie;amount=0]> expire:1d
# After this line the quest flag never expires
- flag <player> quest.amount:++
```

Any write to a key inside removes [the expiration](/guides/basics/flags) from the outer flag. If the expiration matters, keep it in a separate flag, such as `quest_active`, and don't write inside that one.

#### A Dot In A Key Is A New Level

`- define scores.1.5 x` doesn't create the key `1.5`. It creates the key `1` with the key `5` inside. If a key's name comes from a player or may contain a dot, run it through `.escaped`.

### Dots Or Tags: Which Is Faster

Both take a fraction of a microsecond, so there's no need to choose between them by speed. Write whichever is clearer: a dot to read and change single keys, `definemap` to create a whole map, and `.with` when you need a changed copy.

> **In DenizenM:** if the values for a map take a long time to work out, put `~` before the command: `- ~definemap stats:`. The map is worked out in another thread without lagging the server, and the script waits for it. There's an example on the [Async Scripts](/guides/denizenm/async) page.

### Related Technical Docs

- [MapTag object type](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/maptag)
- [MapTag tag list](https://denizenm-meta.middlexen.dev/Docs/Tags/maptag)
- [Definemap command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/definemap)

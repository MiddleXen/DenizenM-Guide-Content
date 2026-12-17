Loop Optimization: List Filters
-------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why You Need This

Say you want to pick the numbers above four out of a list. With [a loop](/guides/basics/loops) it looks like this:

```dscript_yellow
- define numbers <list[5|2|8|1|9]>
- define big <list>
- foreach <[numbers]> as:number:
    - if <[number]> > 4:
        - define big:->:<[number]>
- narrate <[big].formatted>
```

And with a filter:

```dscript_green
- define numbers <list[5|2|8|1|9]>
- define big <[numbers].filter_tag[<[filter_value].is_more_than[4]>]>
- narrate <[big].formatted>
```

Both show `5, 8, and 9`. The second is shorter, and you can see right away what it does: "keep the ones above four".

It's also faster, and the longer the list, the more it shows. On a list of 50,000 numbers, a similar example <span class="parens">(filter, then multiply by two)</span> took around 300 ms with `foreach` on a test server, and around 8 ms with tags. With ten entries you won't notice any difference, so pick whichever is easier to read.

### Picking Entries: `filter_tag`

`filter_tag` goes through the list and runs the tag in its brackets for each entry. If it returns `true`, the entry stays; otherwise it's dropped. The current entry is in the `<[filter_value]>` definition.

```dscript_green
- define low <server.online_players.filter_tag[<[filter_value].health.is_less_than[10]>]>
- narrate "Players in danger: <[low].parse_tag[<[parse_value].name>].formatted>"
```

The script's other definitions work inside the brackets too:

```dscript_green
- define min 4
- define big <[numbers].filter_tag[<[filter_value].is_more_than[<[min]>]>]>
```

The original list doesn't change. `filter_tag` returns a new one, which you need to save in a definition or use right away.

### Transforming Entries: `parse_tag`

`parse_tag` drops nothing. It replaces each entry with whatever the tag returned. Here the entry is called `<[parse_value]>`.

```dscript_green
- define names <server.online_players.parse_tag[<[parse_value].name>]>
- narrate "Online: <[names].formatted>"
```

A list of players became a list of names. The brackets can hold text around the tag, not just the tag:

```dscript_green
- define lines <server.online_players.parse_tag[<[parse_value].name>: <[parse_value].health.round> HP]>
- narrate <[lines].separated_by[<n>]>
```

### The Short Form: `filter` and `parse`

Both tags have short versions. Instead of the whole tag, you only write the rest of it, without `<[parse_value]>` and the angle brackets:

| Full form | Short form |
|---|---|
| `.parse_tag[<[parse_value].name>]` | `.parse[name]` |
| `.filter_tag[<[filter_value].is_more_than[4]>]` | `.filter[is_more_than[4]]` |

The short form is handy for simple cases like `.parse[name]`. But the entry can only be at the start: you can't add text around it or pass it into another tag. So as soon as the condition gets a little more complex, use the full form.

### Sorting

```dscript_green
- define numbers <list[5|10|8|1|9]>
# 1, 5, 8, 9, and 10
- narrate <[numbers].numerical.formatted>
# 10, 9, 8, 5, and 1
- narrate <[numbers].numerical.reverse.formatted>
```

`numerical` sorts the numbers themselves. If the list holds players or items, you have to say *which* number to compare them by. That's `sort_by_number`, and its brackets take the short form, like `parse`:

```dscript_green
- define by_level <server.online_players.sort_by_number[xp_level]>
```

The order is always smallest to largest; add `.reverse` for the opposite. To sort by text, there's `sort_by_value`.

If you only need the single largest or smallest entry rather than the whole order, use `highest` and `lowest`: `<server.online_players.highest[xp_level]>`.

### All Together: A Leaderboard

Coins are stored in the `coins` flag, and we want the ten richest players, including those who aren't online right now:

```dscript_green
top_command:
    type: command
    name: top
    description: Shows the richest players.
    usage: /top
    permission: dscript.top
    script:
    - define top <server.players_flagged[coins].sort_by_number[flag[coins]].reverse.first[10]>
    - if <[top].is_empty>:
        - narrate "<&[error]>Nobody has any coins yet."
        - stop
    - narrate "<&[base]>Richest players:"
    - foreach <[top]> as:target:
        - narrate "<&[base]><[loop_index]>. <&[emphasis]><[target].name><&[base]> - <[target].flag[coins]>"
```

Read the long tag left to right, as a list of steps: take every player with a `coins` flag, sort by it, reverse so the richest come first, and keep ten.

Notice that the output still uses `foreach`. Tags prepare the data, the loop runs the commands, and they work best together.

### Maps Work The Same Way

[Maps](/guides/advanced/submapping) have a `filter_tag` of their own. It gives you both the key and the value: `<[filter_key]>` and `<[filter_value]>`. Instead of `parse_tag` there's `parse_value_tag`, which changes the values and keeps the keys.

```dscript_green
- define prices <map[apple=5;sword=120;bread=8]>
# apple and bread
- define cheap <[prices].filter_tag[<[filter_value].is_less_than[10]>]>
# Everything costs twice as much
- define doubled <[prices].parse_value_tag[<[parse_value].mul[2]>]>
```

### When `foreach` Is Better

- You need to **run commands** for each entry: give an item, teleport, wait. Tags can't do that.
- You need to **stop halfway** with `foreach stop`.
- The tag gets so long that you have to read it twice yourself. In a month it'll be even harder to make out. Split it into several `define`s or go back to a loop.

### Common Mistakes

- **An error inside `filter_tag` looks like an empty list.** If the tag in the brackets fails, it didn't return `true`, so the entry is dropped. If you get an empty list where you didn't expect one, check the debug: there'll be a message about the tag.
- **`filter_value` in place of `parse_value`.** Each tag has its own name for the entry, and they're very easy to mix up when copying.
- **`sort_by_number` without brackets.** For a plain list of numbers you want `numerical`.

> **In DenizenM:** if the list is really large, you can move the processing off the server's main thread: `- ~define result <[huge].filter_tag[...]>`. More about `~define`, and when it isn't worth it, on the [Definitions](/guides/basics/definitions) page.

### Related Technical Docs

- [ListTag.filter_tag tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.filter_tag)
- [ListTag.parse_tag tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.parse_tag)
- [ListTag.numerical tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.numerical)
- [ListTag.sort_by_number tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.sort_by_number)
- [ListTag.sort_by_value tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.sort_by_value)
- [ListTag.highest tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.highest)
- [ListTag.lowest tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.lowest)

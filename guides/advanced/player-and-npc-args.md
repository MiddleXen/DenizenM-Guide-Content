Somebody Else Did That: The Player and NPC Arguments
----------------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why You Need This

When a player breaks a block or runs a command, the script knows who did it: `<player>` returns that player, `narrate` talks to them, `give` hands them the item. That player is called the *linked* player. It's stored in the [queue](/guides/basics/queues) and available to every command in it.

But the player you need isn't always the linked one:

- a player died, and you want to reward the killer;
- one player types the command, and another should get the item;
- the script ran on a timer, and there's no player in it at all.

That's what the `player:` argument is for. Every command accepts it, and it replaces the linked player for a single line.

### The `player:` Argument

A reward for killing another player:

```dscript_green
kill_reward:
    type: world
    events:
        after player dies by:player:
        - narrate "<&[base]>You were killed by <&[emphasis]><context.damager.name><&[base]>."
        - give gold_nugget player:<context.damager>
        - narrate "<&[base]>You got a nugget for the kill." player:<context.damager>
```

In a death event the linked player is the one who died, so the first `narrate` talks to them. The next two lines have `player:`, so they work with the killer instead.

Three things to remember:

- **It only affects one line.** On the next line, `<player>` is the player who died again.
- **It affects tags too.** On a line with `player:<context.damager>`, the tag `<player.name>` returns the killer's name, whether the tag comes before or after the argument.
- **Not every command needs it.** `player:` makes sense where a command picks up the linked player by itself: `give`, `narrate`, `title`, `actionbar`. If the player is written directly in the command, as in `- teleport <player> ...` or `- flag <player> ...`, just put the right player there instead. For `player:` on `define` and `flag`, Denizen will even show an error telling you so.

#### Both Players On One Line

Since `player:` replaces tags too, the original player isn't available on that line. If you need both, save the first one in a definition:

```dscript_red
gift_bad:
    type: task
    definitions: target
    script:
    - give diamond player:<[target]>
    # The receiver will see their own name here
    - narrate "<player.name> sent you a diamond!" player:<[target]>
```

```dscript_green
gift_good:
    type: task
    definitions: target
    script:
    - define sender <player>
    - give diamond player:<[target]>
    - narrate "<[sender].name> sent you a diamond!" player:<[target]>
```

### Running A Script For Another Player

The most common use of `player:` is with `run`. The new queue gets the player you name, and inside it `<player>` is that player:

```dscript_green
heal_task:
    type: task
    script:
    - heal
    - narrate "<&[base]>You have been healed, <player.name>!"

heal_everyone:
    type: task
    script:
    - foreach <server.online_players> as:target:
        - run heal_task player:<[target]>
```

`heal_task` knows nothing about who started it and works for any player. Without `player:`, a script started with `run` gets the same player as the script that started it.

It's also handy for testing scripts from the server console. There's no linked player there, so you name one: `ex run heal_task player:<server.match_player[Steve]>`.

### Changing The Player For Longer: `__player`

If you need a whole block for another player rather than one line, writing `player:` on every line gets tedious. There's a special definition for that: `__player`, with two underscores. Put a player in it, and the linked player changes for the whole queue.

It's most useful in a `foreach`:

```dscript_green
daily_bonus:
    type: world
    events:
        on system time 12:00:
        - foreach <server.online_players> as:__player:
            - flag <player> coins:+:50
            - give bread
            - narrate "<&[base]>Daily bonus! You have <&[emphasis]><player.flag[coins]> <&[base]>coins."
```

The time event has no player, but inside the loop `<player>` is the current player from the list, and every command works with them.

A plain `define` does the same: `- define __player <[target]>`. Just remember that nothing switches back on its own: the player stays replaced until the script ends. If you'll need the original one, save it first.

### One Message To Many Players

You don't need a loop to send a message to a group, because `narrate` has a `targets:` argument. But it doesn't change the linked player, and that catches people out:

```dscript_red
- narrate "Hello, <player.name>!" targets:<server.online_players>
```

*Everyone* sees that message with the same name in it: the linked player's. For each player to see their own, add `per_player`:

```dscript_green
- narrate "Hello, <player.name>!" targets:<server.online_players> per_player
```

### The `npc:` Argument

NPCs from [Citizens](/guides/background/denizen-citizens) work exactly the same way: there's a linked NPC, an `<npc>` tag, an `npc:` argument and an `__npc` definition. Some commands, like `sit` or `walk`, control the linked NPC by default, and the argument lets you pick another one:

```dscript_blue
- sit npc:<[some_npc]>
```

### When Something Goes Wrong

- **`... is an invalid player!`**: something other than a player ended up in `player:`, such as a name, a typo, or an empty definition. A name has to be turned into a player first with `<server.match_player[name]>`. Note that `run` still starts the script in this case, just without a player.
- **`Missing player for player tag.`**: the script uses `<player>`, but the queue has no player. This usually happens in server events, in `delta time`, and when running from the console.

### Related Technical Docs

- [The player and npc arguments language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/the%20player%20and%20npc%20arguments)
- [Narrate command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/narrate)
- [Run command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/run)

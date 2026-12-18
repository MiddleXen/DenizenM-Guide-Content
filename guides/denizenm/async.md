Async Scripts
-------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### The Problem It Solves

A Minecraft server does almost everything in one *main thread*: moving mobs, handling players, running scripts. It has 50 milliseconds for each tick. If a script spends 130 ms calculating something, the server stands still all that time. For players that's lag: mobs freeze, blocks break late, and everything hangs for a moment.

DenizenM can run scripts in another thread. The calculation takes just as long, but the server doesn't notice.

For example, processing a list of 200,000 numbers took 90–140 ms on a test server. In a regular script that's a two or three tick freeze. In an async one, the script itself waits just as long, and players don't lose a single tick.

### The `async` Block

The simplest way is to wrap the heavy part in a block:

```dscript_green
show_top:
    type: task
    script:
    - async:
        - define sorted <server.flag[scores].sort_by_value>
        - define best <[sorted].keys.last>
    - narrate "Best player: <[best]>"
```

The script waits for the block to finish and carries on. Definitions made inside stay available after it, and the server keeps running the whole time.

### A Whole Script

If the whole script should be async, add `async` to `run`:

```dscript_green
# Start it and don't wait
- run my_task async
# Start it and wait for the result
- ~run my_task async save:result
- narrate <entry[result].created_queue.determination.first>
```

The same works for a delayed run: `- runlater nightly_report delay:1h async`.

### One Line: `~define`

When only one line is heavy, you don't need a block:

```dscript_green
- ~define result <[huge_list].parse_tag[<[parse_value].to_uppercase>]>
```

### Start It And Move On: `async detached`

A script waits for a regular `async` block: the next line only runs once the block is done. Sometimes there's nothing to wait for, like when you just want to write something to a log. Add `detached` then: the block works on its own, and the script moves on right away.

```dscript_green
- define name <player.name>
- async detached copy_defs:name:
    - wait 1s
    - log "<[name]> opened the shop" file:plugins/Denizen/logs/shop.log
- narrate "Welcome to the shop!"
```

The player sees the welcome message at once, and the line shows up in the log a second later.

The block gets a copy of all the script's definitions. If there are big lists among them, copying them every time is expensive, so in `copy_defs:` you can list only the ones you need, separated by `|`.

Whatever the block calculates isn't ready on the next line yet. If you need the result right away, use a regular `async`.

### What You Can Do Inside

Some commands and tags aren't safe to run in another thread: they change the world, or read something the server may be changing at that very moment. If a command like that, such as `give` or `teleport`, comes up inside `async`, DenizenM sends it to the main thread, waits for it to finish, and only then comes back to your script.

There won't be an error, but **your script gets a delay**: it stands and waits for its turn on the main thread. So it's better not to do that. Calculate inside the block, and give items and teleport after it.

- **Runs in the other thread, no waiting:** math, text, lists, maps, definitions, player and server flags, `if`, loops, files, `webget`, `narrate` and `actionbar` messages, `playsound` sounds.
- **No waiting either:** many simple player and entity tags, like `<player.name>`, `<player.location>`, `<player.health>`, `<player.gamemode>`.
- **Goes to the main thread:** commands that change the world and players: `give`, `teleport`, `modifyblock`. And some tags: `<player.item_in_hand>`, `<player.inventory>`, `<player.money>`, `<player.has_permission[...]>`.

There's no need to guess: whether a tag is safe is listed in [the documentation](https://denizenm-meta.middlexen.dev) under "Async Safety".

### The One Rule

**Every call to the main thread is a trip there and back, and the script waits for it.** One trip can take up to a full tick, which is up to 50 ms. When they come one after another, the later ones are usually faster, but don't count on it.

So read anything unsafe *before* the block, and only calculate inside it.

```dscript_red
# 20 repeats - 20 trips to the main thread and back
- async:
    - repeat 20:
        - narrate "In hand: <player.item_in_hand.material.name>"
```

```dscript_green
# The item is read once before the block, no trips at all
- define item <player.item_in_hand.material.name>
- async:
    - repeat 20:
        - narrate "In hand: <[item]>"
```

On a test server, 20 calls like these in a row cost the script anywhere from 50 ms to almost a full second of waiting.

### When You Don't Need It

Async doesn't make a script faster, it moves it off the main thread. On small jobs it even loses: getting back to the main thread costs up to a tick by itself. You don't need it when:

- the script already takes less than a millisecond, and most do;
- the script mostly gives items, teleports and places blocks: there's nothing to calculate;
- you need the result in the same tick, such as in an `on` event you want to cancel. By the time the script has waited for another thread, the event is over.

The easiest approach is to start with a regular script and switch to async once a profiler like spark shows that the script really is loading the server.

### Did It Help

The `<queue.async_stats>` tag shows how many times the script went to the main thread <span class="parens">(`handoffs`)</span> and how long it waited <span class="parens">(`wait_time`)</span>:

```dscript_green
- async:
    - define total <[numbers].sum>
    - narrate "<queue.async_stats>"
```

If the waiting takes longer than the work itself, the block is better off removed.

### The Fine Print

**Which thread is running.** `<queue.is_async>` tells you whether the queue is async, and `<util.current_thread>` which thread the tag itself is read in. They don't always agree: on a `~define` line the queue is a normal one, but the tag is read in another thread.

```dscript_green
- narrate "<util.current_thread> <queue.is_async>"
- async:
    - narrate "<util.current_thread> <queue.is_async>"
```

The first line shows `Server thread false`, the second something like `Denizen Async #1 true`.

**Don't bounce back and forth.** If you're already in an async queue and start another task, write `run ... async`. A plain `run` brings the work back to the main thread, and an `async:` block inside that task takes it away again: two crossings for nothing.

**How many at once.** Each async queue holds a thread for as long as it lives, `wait` included. So there can be at most 256 of them at a time (`Max queue count` in the config), and any extra ones run on the main thread instead. At 128 the console prints a warning. If you see it, a script is probably starting async queues in a loop, or one per player with a long `wait` inside.

**Waiting has a limit.** If an async script waits for the main thread longer than 15 seconds (`Main thread wait timeout`), it gives up with an error. That only happens when the server really was frozen all that time.

**Placeholders too.** PlaceholderAPI's `%denizen_<...>%` placeholders are parsed on whatever thread asked for them. A placeholder that shows a flag or a name never waits; one that reads the live world costs a single crossing. You can turn this off in the config with `Scripts.Placeholders.Async parsing`.

### When Something Breaks

While the block is working, the world doesn't stand still. The player may have left, or a block may be gone. After a heavy calculation, check whatever you're about to use: `- if !<player.is_online>: - stop`.

To quickly find out whether async is to blame, turn it off entirely with `Scripts.Async.Allow: false` in [the config](/guides/background/config). Scripts keep working, just on the main thread.

### Related Technical Docs

- [Async queues language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/async%20queues)
- [Async tag safety language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/async%20tag%20safety)
- [Async command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/async)
- [Run command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/run)

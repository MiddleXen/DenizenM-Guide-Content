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

### One Command: `~define` And `~definemap`

When only one line is heavy, you don't need a block. Put `~` before `define`, and the value is worked out in another thread while the script waits for it:

```dscript_green
- ~define result <[huge_list].parse_tag[<[parse_value].to_uppercase>]>
```

It works with [`definemap`](/guides/advanced/submapping) too. That's handy for working out several values at once and putting them in one map:

```dscript_green
- define scores <server.flag[scores]>
- ~definemap stats:
    total: <[scores].values.sum>
    average: <[scores].values.average>
    best: <[scores].sort_by_value.keys.last>
- narrate "Best player: <[stats.best]>, average score: <[stats.average]>"
```

The whole map is worked out in one go. Three separate `~define` lines would take the script to another thread and back three times, with a wait each time.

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

### What A Trip To The Main Thread Is

Inside `async`, a script runs in another thread, apart from the server. But some commands and tags aren't safe there: they change the world, or read something the server may be changing at the same moment. You can't put an item in an inventory, for example, while the server itself is moving things around in it.

When a script gets to a line like that, this is what happens:

1. The script stops and asks the main thread to run the command or read the tag.
2. The main thread does it when its turn comes.
3. The result goes back to the other thread, and the script carries on from the same place.

This way to the main thread and back is called a **trip** from here on. DenizenM makes it by itself, and there's no error. But until the trip is over, **the script stands and waits**. That usually takes up to one tick, which is up to 50 ms. When there are several trips in a row, the later ones are usually faster, but don't count on it.

### What You Can Do Inside

These work **without a trip**:

- math, text, lists, maps and definitions;
- `if`, loops and `wait`;
- player and server flags;
- files and `webget`;
- `narrate` and `actionbar` messages, `playsound` sounds;
- many simple tags, like `<player.name>`, `<player.location>`, `<player.gamemode>`.

These need **a trip to the main thread and back**:

- commands that change the world and players: `give`, `teleport`, `modifyblock`;
- some tags: `<player.item_in_hand>`, `<player.inventory>`, `<player.money>`, `<player.has_permission[...]>`.

There's no need to guess: whether a tag is safe is listed in [the documentation](https://denizenm-meta.middlexen.dev) under "Async Safety".

### How To Avoid Trips

Read anything unsafe *before* the block, only calculate inside it, and give items and teleport *after* it.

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

On a test server, 20 trips in a row cost the script anywhere from 50 ms to almost a full second of waiting.

### How To Call A Procedure Asynchronously

A [procedure](/guides/basics/procedures) runs in whatever thread its `proc` tag is read in. So a heavy procedure on a normal line stops the whole server until it's done:

```dscript_red
- narrate "The millionth digit is <proc[digit_of_pi].context[1000000]>."
```

To avoid that, call it with `~define` and use the result on the next line:

```dscript_green
- ~define digit <proc[digit_of_pi].context[1000000]>
- narrate "The millionth digit is <[digit]>."
```

Or inside an `async` block, if there's more to calculate along with it:

```dscript_green
- async:
    - define digit <proc[digit_of_pi].context[1000000]>
    - define text "The millionth digit is <[digit]>."
- narrate <[text]>
```

The most common mistake is putting `async` inside the procedure itself:

```dscript_red
digit_of_pi:
    type: procedure
    definitions: number
    script:
    # Error: Command ASYNC is not accepted within a procedure
    - async:
        - define digit <[number].proc[heavy_math]>
    - determine <[digit]>
```

A procedure has to answer right away, and it can't wait for another thread. A `~define` or `~definemap` inside a procedure gives no error, but no benefit either: the value is worked out on the spot, like with a plain `define`. So it's the whole call that goes to another thread, not a part of the procedure.

The same rules apply inside a procedure: if it reads `<player.inventory>`, for example, every read is a trip to the main thread and back.

### When You Don't Need It

Async doesn't make a script faster, it moves it off the main thread. On small jobs it even loses: once the block is done, the script has to get back to the main thread, and that means waiting up to one tick. You don't need it when:

- the script already takes less than a millisecond, and most do;
- the script mostly gives items, teleports and places blocks: there's nothing to calculate;
- you need the result in the same tick, such as in an `on` event you want to cancel. By the time the script has waited for another thread, the event is over.

The easiest approach is to start with a regular script and switch to async once a profiler like spark shows that the script really is loading the server.

### Did It Help

The `<queue.async_stats>` tag shows how many trips to the main thread and back the script made <span class="parens">(`handoffs`)</span> and how long it waited for them <span class="parens">(`wait_time`)</span>:

```dscript_green
- async:
    - define total <[numbers].sum>
    - narrate <queue.async_stats>
```

If the waiting takes longer than the work itself, the block is better off removed.

### How To Tell Which Thread A Script Runs In

`<util.current_thread>` returns the name of the thread the tag is read in, and `<queue.is_async>` tells you whether the queue is async:

```dscript_green
- narrate "<util.current_thread> <queue.is_async>"
- async:
    - narrate "<util.current_thread> <queue.is_async>"
```

The first line shows `Server thread false`: that's the main thread. The second shows something like `Denizen Async #1 true`.

On a `~define` or `~definemap` line the two disagree: the queue itself is a normal one, so `<queue.is_async>` returns `false`, but the value is worked out in another thread.

### How To Run Another Script From An Async One

If a script is already running async and starts one more, write `run ... async`. A plain `run` starts the new script on the main thread, and if it does heavy calculations, they'll slow the server down again.

### Events On The Network Thread: `thread:network`

The game and the server talk in *packets*: a player presses a button, and their client sends a packet; the server needs to show a message, and it sends a packet to the client. Packets are received and sent by a separate *network thread*, not the main one.

Events about packets start on that network thread, but by default the script for them runs on the main one. So the script loads the main thread, and there can be hundreds of packets a second. It may also be too late: by the time its turn comes, the packet has already been handled and can't be cancelled.

The `thread:network` switch runs the script right away, on the network thread itself. It doesn't touch the main thread, and `determine cancelled` is in time to stop the packet.

Five events have it:

- `player sends packet`: a player sent a packet to the server;
- `player receives packet`: the server is sending a packet to a player;
- `player receives message`: a chat message is coming to a player;
- `player receives actionbar`: an actionbar is coming to a player;
- `player hears sound`: a sound is being sent to a player.

For example, this hides someone else's ads in chat:

```dscript_green
hide_discord_ads:
    type: world
    debug: false
    events:
        on player receives message thread:network:
        - if <context.message.contains_text[Join our Discord]>:
            - determine cancelled
```

And this counts how many times a player used an item:

```dscript_green
item_use_counter:
    type: world
    debug: false
    events:
        on player sends packet class:ServerboundUseItemPacket thread:network:
        - flag <player> item_uses:++
```

The packet names for `class:` are Minecraft class names. They sometimes change between game versions, so check scripts like this after updating your server.

#### What Not To Do In `thread:network`

One network thread serves several players at once. While your script is working there, or waiting for something, the packets of all those players stand still and their ping goes up. So the script has to be short and make no trips to the main thread: only safe commands and tags.

`run` is an especially easy mistake. A plain `run` happens on the main thread, and the network thread waits until the whole script it started is done:

```dscript_red
# The network thread stands still until check_item_use is done
on player sends packet class:ServerboundUseItemPacket thread:network:
- run check_item_use
```

With `async` the script starts in a thread of its own, and nobody waits for anybody:

```dscript_green
on player sends packet class:ServerboundUseItemPacket thread:network:
- run check_item_use async
```

#### When `thread:network` Changes Nothing

- Messages, sounds and packets *to* a player are often sent by the main thread itself. Then the script runs there too, with the switch or without it. It only matters when another thread sends them.
- Events with `after` don't need the switch: they run later on the main thread anyway.
- For `player receives message`, `player receives actionbar` and `player hears sound`, every handler without `thread:network` makes the sender wait for the main thread. If you have several of these events, put the switch on all of them.

### How Many Async Scripts Can Run At Once

At most 256 async queues can run at the same time. Start more, and the extra ones run on the main thread like regular scripts. The console already prints a warning at 128.

Queues that are just standing on a `wait` count too. So if you see the warning, look for a script that starts `async` in a loop, or keeps a queue with a long `wait` for every player.

Both numbers can be changed in [the config](/guides/background/config): `Warn at queue count` and `Max queue count`.

### If The Main Thread Doesn't Answer

An async script waits for the main thread's answer for 15 seconds at most, then stops with an error. If you see it, this script is almost certainly not to blame: the server itself was frozen all that time. The limit is `Main thread wait timeout` in the config.

### PlaceholderAPI Placeholders

Other plugins may ask for `%denizen_<...>%` placeholders from outside the main thread. DenizenM answers right in the thread the request came from. If the tag in the placeholder is safe, like a flag or a player's name, the answer is ready at once. If it isn't, like `<player.money>`, DenizenM makes a trip: it reads the tag on the main thread and brings the value back to the plugin, which waits in the meantime.

You can turn this off in the config: `Async parsing` in the `Scripts.Placeholders` section.

### When Something Breaks

While the block is working, the world doesn't stand still. The player may have left, or a block may be gone. After a heavy calculation, check whatever you're about to use: `- if !<player.is_online>: - stop`.

To quickly find out whether async is to blame, turn it off entirely with `Scripts.Async.Allow: false` in [the config](/guides/background/config). Scripts keep working, just on the main thread.

### Related Technical Docs

- [Async queues language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/async%20queues)
- [Async tag safety language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/async%20tag%20safety)
- [Network thread events language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/network%20thread%20events)
- [Async command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/async)
- [Definemap command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/definemap)
- [Run command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/run)

Run It Your Way: Run/Inject Options
-----------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why You Need This

Scripts grow fast. First you have one event for a player joining, then a second one for a shop purchase, then a third for winning a minigame, and all three need to do the same thing: give a reward, play a sound, send a message. Copying the same lines into three places is a bad idea. The day you want a different sound, you'll be hunting down every copy.

The better way is to move the shared part into its own `task` script and call it from wherever you need it. Denizen has two commands for that:

- `run` starts the script as **a separate queue**, with its own definitions.
- `inject` puts the script's commands **into the current queue**, as if you had written them right there.

If you haven't read the [queues](/guides/basics/queues) page yet, read that first. The whole difference between `run` and `inject` comes down to how many queues you end up with.

### The Simplest `run`

```dscript_green
welcome_message:
    type: task
    script:
    - narrate "<&a>Welcome, <player.name>!"
    - playsound <player> sound:entity.player.levelup

welcome_world:
    type: world
    events:
        after player joins:
        - run welcome_message
```

When a player joins, the event runs `welcome_message`. You can also run the same script by hand to test it without rejoining the server:

`/ex run welcome_message`

![](images/run_welcome_message.png)

The orange and grey lines around the greeting are debug output from the `/ex` command itself: it tells you it started a queue and executed `run`. Our script only wrote the green line.

Notice that `<player>` works inside `welcome_message` even though we never passed it in. The linked player <span class="parens">(and NPC, if there is one)</span> carries over into the script you run automatically. If you need a different player, you can set one explicitly: `- run welcome_message player:<[other_player]>`. There's more on this on the [player and npc arguments](/guides/advanced/player-and-npc-args) page.

### Passing Data: Definitions

The new queue has its own definitions, and it **can't see** the definitions of the script that called it. Anything it needs has to be passed in explicitly.

First, the script declares what it accepts. That's what the `definitions:` key is for, with the names separated by `|`:

```dscript_green
give_reward:
    type: task
    definitions: amount|reason
    script:
    - give diamond quantity:<[amount]>
    - narrate "<&b>+<[amount]> diamonds: <[reason]>"
```

From there you have three ways to pass the values in. Pick whichever you like, the result is the same.

#### In Order: `def:`

```dscript_blue
- run give_reward "def:3|first join"
```

The values separated by `|` are matched to the names from `definitions:` left to right: `amount` gets `3`, `reason` gets `first join`. The quotes are there because of the space in "first join". Without them Denizen would split the argument at the space.

It's short, but it's easy to mix up the order, and six months later you won't remember what the third number meant.

#### By Name: `def.name:`

```dscript_green
- run give_reward def.amount:3 "def.reason:first join"
```

Every value is labelled, and the order doesn't matter. The quotes are needed again because of the space, and note that they go around the whole argument, **including** `def.reason:`.

This is the best one to use by default. It makes the script the easiest to read, and it saves you from the list trap described below.

#### As a Map: `defmap:`

```dscript_blue
- define reward "<map[amount=3;reason=first join]>"
- run give_reward defmap:<[reward]>
```

The map's keys become the definition names. Handy when your data is already in a map, for example one you pulled out of a flag.

#### What If You Don't Declare `definitions:`?

Then the values from `def:` get numbers instead of names: `<[1]>`, `<[2]>`, and so on. It works, but nobody enjoys reading `<[2]>` in the middle of a script. Declare your `definitions:`.

### The Trap: A List in a Definition

Here's a script that takes a list:

```dscript_green
show_list:
    type: task
    definitions: items
    script:
    - narrate "Received:"
    - foreach <[items]> as:item:
        - narrate "- <[item]>"
```

And here's how it gets called wrong:

```dscript_red
list_trap:
    type: task
    script:
    - define fruits <list[apple|pear|plum]>
    - run show_list def:<[fruits]>
```

The script will only show `apple`. That's because `def:` itself takes a list of values separated by `|`. It read the list `apple|pear|plum` as three separate values: `items` got the first one, while `pear` and `plum` went into `<[2]>` and `<[3]>`.

The right way is to pass the list by name:

```dscript_green
list_ok:
    type: task
    script:
    - define fruits <list[apple|pear|plum]>
    - run show_list def.items:<[fruits]>
```

Now `items` gets the whole list. <span class="parens">(If you really want to use `def:`, you can wrap the list in another list: `def:<list.include_single[<[fruits]>]>`. But `def.items:` is simpler.)</span>

### The Script Doesn't Wait: `~run`

This is the part that surprises new users the most. Take a look:

```dscript_red
countdown:
    type: task
    script:
    - narrate 3
    - wait 1s
    - narrate 2
    - wait 1s
    - narrate 1
    - wait 1s

start_game:
    type: task
    script:
    - run countdown
    - narrate "<&a>Go!"
```

Run `/ex run start_game` and watch the chat: you'll see `3`, then `Go!` right after it, and `2` and `1` only arrive later.

![](images/run_no_wait.png)

That happens because `run` starts a new queue and **doesn't wait for it to finish**. `countdown` runs until it reaches its first `wait`. At that point control goes back to `start_game`, which happily carries on.

To wait for it, put a `~` in front of the command:

```dscript_green
start_game:
    type: task
    script:
    - ~run countdown
    - narrate "<&a>Go!"
```

Now `Go!` shows up after `1`. The tilde means "wait until this command has completely finished". The server doesn't freeze while it waits: only your queue waits, while the game and other scripts keep going.

You also need to wait when the script you run hands back a result with `determine`. How to get that result is shown on the [procedures](/guides/basics/procedures) page. For calculations, a procedure is usually the more convenient choice.

### Sub-Scripts: `path:`

A single `task` script can hold several lists of commands, not just `script:`:

```dscript_green
shop_sounds:
    type: task
    script:
    - playsound <player> sound:ui.button.click
    success:
    - playsound <player> sound:entity.experience_orb.pickup
    fail:
    - playsound <player> sound:entity.villager.no
```

You choose which part to run with `path:`:

```dscript_blue
- run shop_sounds path:success
- run shop_sounds path:fail
```

You can also write this shorter, with a dot: `- run shop_sounds.success`. Denizen understands that everything after the dot is the path.

Without `path:`, `script:` runs. This is a nice way to keep small related things in one script. In the example that's all the shop sounds, instead of three separate one-line scripts.

### Running Later: `delay:`

```dscript_blue
- run welcome_message delay:5s
```

The script starts in 5 seconds, while the current queue keeps going right away. It's the same as a `wait` before the command, except it's the new queue doing the waiting, not yours.

Keep in mind that a delayed queue like this only lives until the server restarts. If you need "in an hour, even if the server restarts in between", use the [`runlater` command](https://denizenm-meta.middlexen.dev/Docs/Commands/runlater).

### `inject`: Insert Into the Current Queue

`inject` doesn't create any new queue. It takes the commands from another script and runs them **inside the current one**, as if you had copied them in. Everything else follows from that:

- the injected part sees all of your definitions, nothing needs to be passed in;
- definitions it creates or changes are still there for you after it's done;
- a `wait` inside the injected part pauses your queue;
- a `stop` inside the injected part stops **your** queue.

That last point is especially useful for checks. Say you need to check the player's level before several different purchases:

```dscript_green
require_level:
    type: task
    script:
    - if <player.xp_level> < <[need_level]>:
        - narrate "<&c>You need level <[need_level]>, you have <player.xp_level>."
        - stop

buy_sword:
    type: task
    script:
    - define need_level 10
    - inject require_level
    - give diamond_sword
    - narrate "<&a>Here's your sword!"
```

If the level is too low, the `stop` in `require_level` stops the whole purchase, and no sword is given. And `require_level` reads `<[need_level]>` just fine, even though it was `buy_sword` that defined it.

Now here's the same thing with `run`:

```dscript_red
buy_sword:
    type: task
    script:
    - define need_level 10
    - run require_level
    - give diamond_sword
    - narrate "<&a>Here's your sword!"
```

This is broken twice over. The new queue can't see `need_level`, so the console shows the error `Invalid definition name 'need_level'`. And `stop` would only stop that new queue, so the sword gets given anyway.

`inject` supports `path:` just like `run` does: `- inject shop_checks path:level`, or the short form `- inject shop_checks.level`. It has no `def:` though, since the definitions are already shared.

### Which One to Use

| | `run` | `inject` |
|---|---|---|
| Queue | new | current |
| Definitions | its own, passed via `def:` / `def.name:` / `defmap:` | shared with the caller |
| `stop` inside | stops only itself | stops the calling script |
| `wait` inside | caller keeps going (unless `~`) | caller waits |
| Typical use | a standalone action: give a reward, start a timer, start a minigame | a shared block of checks or setup that should "become part of" the script |

When in doubt, use `run`. A separate queue with its own definitions is safer: nothing gets overwritten or stopped by accident. `inject` is for when you really do want the inserted part to behave as part of your script.

### Common Mistakes

- **You passed a list through `def:`, and only the first element arrived.** Pass it with `def.name:<[your_list]>`, see the trap above.
- **You wrote `run my_task success` and forgot `path:`.** Denizen will figure out what you meant, but it prints the error `Run command path is missing required 'path:' prefix`. Write `path:success`.
- **You expected `run` to wait until it's done.** It doesn't, you need `~run`.
- **You used `run` on the wrong kind of script.** `run` and `inject` work with `task` scripts. For calculating a value there are [procedures](/guides/basics/procedures), and a `world` script isn't run by hand at all, it reacts to events.
- **The injected script uses a definition the caller never set.** A script like that silently relies on someone else's definitions, and if they're missing, the tag fails. It helps to write a comment at the top of such a script listing the definitions it expects.

> **In DenizenM:** `run` has one more option, `async`: `- ~run heavy_task async` runs the script on a separate thread, so long calculations put no load on the server's main thread at all. This is a DenizenM-only feature, and it's worth using for scripts that mostly process data. More on this in [Async Scripts](/guides/denizenm/async).

### Related Technical Docs

If you want to read a lot more about the run command and its options, here are a few technical guides you might consider...

Note: most users, especially those learning from the Denizen for the first time, should just continue on to the next guides page. These references might be of interest to later come back to after you've learned Denizen as far as this guide teaches.

- [Run command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/run)
- [Inject command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/inject)
- [Waitable commands (`~`)](https://denizenm-meta.middlexen.dev/Docs/Languages/waitable)
- [RunLater command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/runlater)

Blurring The Line Between Commands And Tags: Procedure Scripts
--------------------------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why Do They Exist?

Picture a shop on your server. An item's price depends on the player's discount: new players get none, VIPs get 20%. You need to show that price in the shop menu, work it out again when the player buys, and print it in chat after the purchase. Without procedures, the same formula ends up in three places:

```dscript_red
- narrate "Price: <[base_price].mul[<element[1].sub[<player.flag[discount].if_null[0]>]>].round_to[2]>"
# ... and again when buying, and again in the message after it
```

While it all works, it's just messy. But a month later you decide a discount can't be more than 50%. Now you have to find every place the formula is written and fix each one. Miss one, and the menu shows one price while the purchase charges another.

You already know how to package up repeated *actions* into a [task script](/guides/first-steps/task-script) and call them with a single `run` line. But here you don't need an action, you need a *value* - a number that goes inside another line. That's what **procedures** are for.

A procedure is your own custom tag. You describe once how to get the value, and from then on you write `<[base_price].proc[shop_price]>` wherever you need it, just like you write `<player.name>`.

### How A Procedure Works

A procedure has two parts: the script, where you describe how to work out the value, and the `proc` tag that calls that script.

#### The Procedure Script

```dscript_green
shop_price:
    type: procedure
    definitions: base_price
    script:
    - define discount <player.flag[discount].if_null[0].min[0.5]>
    - determine <[base_price].mul[<element[1].sub[<[discount]>]>].round_to[2]>
```

- `type: procedure` - this is a procedure.
- `definitions` - the input values, same as for a task script. Here there's one: `base_price`. If there are several, list them with `|`: `definitions: a|b|c`. There can also be none at all.
- `script` - how to work it out. You can use definitions, `if` checks, loops, and any tags here.
- `determine` - the procedure's **answer**. Whatever you pass to `determine` is what the tag gets replaced with.

A procedure must `determine` something. If the script never reaches a `determine`, the tag fails like any other broken tag.

Note that `<player>` is available in the procedure - it's the same player as in the script that called it.

#### The Proc Tag

Now the price is one tag away, anywhere:

```dscript_blue
- narrate "Price: <[base_price].proc[shop_price]>"
```

And if you decide to change the discount rules, you only fix the `shop_price` script. Every place that calls the procedure picks up the new rules right away.

Here's another example - a procedure that returns the 9 blocks around a point, a 3x3 square:

```dscript_green
surrounding_blocks:
    type: procedure
    definitions: center
    script:
    - repeat 3 as:x from:-1:
        - repeat 3 as:z from:-1:
            - define blocks:->:<[center].add[<[x]>,0,<[z]>]>
    - determine <[blocks]>

fake_platform:
    type: task
    script:
    # Get a 3x3 square under the player's feet
    - define locations <player.location.below.proc[surrounding_blocks]>
    # and show stone there for 2 seconds, visible only to this player
    - showfake stone <[locations]> d:2s
```

The `fake_platform` script reads almost like a sentence: "take the blocks around the spot under the player and show stone there". How exactly those blocks are gathered is tucked away in the procedure. When you write the main script, you don't have to think about it anymore.

#### Testing A Procedure

A procedure is a tag, so you can check it with the [ex command](/guides/first-steps/ex-command) without running the whole script:

```text
/ex narrate <element[100].proc[shop_price]>
```

This makes it easy to debug the calculation separately from everything else.

### Three Ways To Call A Procedure

With no inputs:

```dscript_blue
# 'my_procedure_script' has no definitions key
- define my_value <proc[my_procedure_script]>
```

With several inputs through `.context[...]`:

```dscript_blue
# 'my_procedure_script' has 3 definitions
- define my_value <proc[my_procedure_script].context[apple|orange|lasagna]>
```

The values are handed out in order: `apple` goes into the first definition from `definitions`, `orange` into the second, `lasagna` into the third.

If there's just one input, the short form is handier - whatever `.proc` is attached to becomes the first definition:

```dscript_blue
# 'my_procedure_script' has 1 definition
- define fruit apple
- define my_value <[fruit].proc[my_procedure_script]>
```

You can combine the short form with `.context`: the first definition then comes from the left of `.proc`, and the rest from `.context`.

#### Careful With Lists

`.context[...]` reads its input as a `|`-separated list. So if you put a list in there, it falls apart into separate entries. Say `colors` is the list `red|brown|green`, and the procedure has three definitions `a|b|c`:

```dscript_red
# a=red, b=brown, c=green - the list fell apart, and 'apple' and '14' got lost
- define my_value <proc[my_procedure_script].context[<[colors]>|apple|14]>
```

```dscript_blue
# a is the whole colors list, b=apple, c=14
- define my_value <[colors].proc[my_procedure_script].context[apple|14]>
```

If the list shouldn't go into the first definition, build the `.context` input with the `list` tag and add the list with `include_single` - it adds the list as one entry without breaking it apart:

```dscript_blue
# a=apple, b is the whole colors list, c=14
- define my_value <proc[my_procedure_script].context[<list[apple].include_single[<[colors]>].include[14]>]>
```

Another option is to give the procedure a single definition and pass it a map with all the values at once.

The general rule behind all this: build lists with tags (`list`, `include`, `include_single`), don't glue them together as text with `|`. Glued text gets re-read by Denizen and may come out quite differently from what you meant. For more on this, see the [common mistakes section on Object Hacking](/guides/troubleshooting/common-mistakes#object-hacking-is-a-bad-idea).

### What A Procedure Can't Do

#### Change The World

A procedure can only *read* and *calculate*. Placing blocks, spawning mobs, giving items, setting flags - not allowed. If you try, you'll see an error in the console:

```text
Command FLAG is not accepted within a procedure. Procedures may not produce a change in the world, they may only process logic.
```

The command just doesn't run. Getting around it with `run` doesn't work either: a task started from a procedure gets the same restrictions.

Why so strict? Because a procedure is a tag, and a tag can be worked out at any time and any number of times: in an `if` check, on every step of a loop, twice in one line, or not at all if the line never gets that far. If a tag could change things, nobody could tell how many times or at what moment it would happen. So the rule is simple: tags answer questions, commands do things.

Inside a procedure you can use:
- `define` and `definemap`;
- `if`, `else`, `choose`, `foreach`, `repeat`, `while`;
- `determine`;
- `narrate`, `announce` and `debug` - to print messages while debugging.

#### Wait

A procedure has to answer immediately, at the moment the tag is read. `wait` gives the same error as `flag`. And if the calculation takes a long time, the whole server stands still until it's done. So heavy calculations don't belong in a procedure.

Compare. Here the server keeps running while the task works:

```dscript_blue
smooth_example:
    type: task
    script:
    - narrate "What's the millionth digit of pi? Hmm..."
    # ~ waits for the task to finish, but the server keeps running meanwhile
    - ~run digit_of_pi def:1000000 save:digit
    - narrate "Ya, the millionth digit is <entry[digit].created_queue.determination.first>."
```

And here the server freezes until the procedure is done:

```dscript_red
laggy_example:
    type: task
    script:
    - narrate "What's the millionth digit of pi? Hmm..."
    # The server stands still while the procedure works
    - narrate "Ya, the millionth digit is <proc[digit_of_pi].context[1000000]>."
```

### Procedure Or Task?

A task can return a value with `determine` too. But getting it back out is awkward. Here's the same "find the fruits in a chat message" logic, first as a task:

```dscript_yellow
get_fruits:
    type: task
    definitions: message
    script:
    - determine <[message].split.filter[is_in[orange|apple|banana]]>

task_example:
    type: world
    events:
        on player chats:
        # Run the task, wait for it to finish (~), and save the result
        - ~run get_fruits def:<context.message> save:fruit_list
        # Pull out what the saved queue returned, and pick a random fruit
        - narrate "No way, I like <entry[fruit_list].created_queue.determination.first.random.if_null[nothing]> too!"
```

And now as a procedure:

```dscript_green
get_fruits:
    type: procedure
    definitions: message
    script:
    - determine <[message].split.filter[is_in[orange|apple|banana]]>

proc_example:
    type: world
    events:
        on player chats:
        - narrate "No way, I like <context.message.proc[get_fruits].random.if_null[nothing]> too!"
```

`get_fruits` itself barely changed, but the event got much simpler.

An easy way to remember the difference: a task is a *chore* - "mow the lawn". Once it's done, you're free, no report required. A procedure is a *question* - "what's 2 + 2?". You can't leave a question unanswered, and nobody runs off to mow the lawn while answering it.

### Pros And Cons

**What a procedure gives you:**

- **One place to fix things.** A formula, rule or check is written once. Change the procedure, and it changes everywhere.
- **Readable scripts.** `<[price].proc[shop_price]>` is clearer than a long chain of tags, and doesn't distract from what the script is doing.
- **Works inside other tags.** You can put a procedure into a `narrate`, an `if` check, or any command argument - places where `run` can't go.
- **Safety.** A procedure is guaranteed not to break anything in the world, even if it has a bug. You can call it as many times as you like.
- **Easy to test.** One `/ex narrate <proc[...]>` line shows what it returns.

**What it costs you:**

- **A call costs more than a plain tag.** Every procedure call starts a small script. On a test server, 3000 calls of a simple procedure that multiplies a number by 2 took 6-8 ms, while the same `.mul[2]` written inline took under a millisecond. For a single call that's nothing. But if a procedure runs in a loop of thousands of steps, every tick, it starts to show. Very short expressions aren't worth moving into a procedure.
- **Noisy debug.** Every call prints its whole script to the console. With debug on, the same 3000 calls took about 200 ms and flooded the console. Once a procedure is finished and tested, give it `debug: false`.
- **Can't change anything.** If you need to both calculate and do something, calculate in the procedure, and do it in the script that called it.
- **Can't wait.** Anything that needs `wait` or a long calculation is a job for a task script.
- **The list trap in `.context`**, described above.

### When To Use Which

| You need to | Use |
|---|---|
| *Do* something: give an item, teleport, set a flag | a task |
| Get a value and put it into a line | a procedure |
| The same formula or check in several places | a procedure |
| A long calculation or `wait` pauses | a task with `~run` |
| A short expression used only once | just the tag, inline |

> **In DenizenM:** you can write `~define` and `~definemap` inside a procedure without an error. But the procedure still works it out on the spot: it can't wait, so the `~` doesn't speed anything up here. To keep a heavy procedure from lagging the server, send the whole call to another thread: `- ~define digit <proc[digit_of_pi].context[1000000]>`. More on the [Async Scripts](/guides/denizenm/async) page.

### Related Technical Docs

If you want to read a lot more about procedure scripts, the procedure tag, and its options, here are a few technical guides you might consider...

Note: most users, especially those learning from the Denizen for the first time, should just continue on to the next guides page. These references might be of interest to later come back to after you've learned Denizen as far as this guide teaches.

- [Procedure script doc](https://denizenm-meta.middlexen.dev/Docs/Languages/procedure%20script%20containers)
- [Proc tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/proc)
- [Proc.context tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/proc.context)
- [ObjectTag.proc tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/objecttag.proc)
- [Determine command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/determine)

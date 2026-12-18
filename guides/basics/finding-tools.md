Finding The Right Tool For The Script
-------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### You Can't Memorize It All

Denizen has nearly two hundred commands, over two and a half thousand tags, four hundred events and around seven hundred mechanisms. There's no way to memorize all that, and you don't need to. Experienced scripters look things up all the time too. The only difference is that they know **where** to look and how to read what they find.

That's what this page is about. If you have an idea for a script and don't know where to start, start here.

### First, Break the Task Into Parts

Almost any idea breaks down into three questions:

1. **When** should it happen? That's an event. For example, "when a player breaks a block".
2. **What** should be done? That's a command. For example, "send the player a chat message".
3. **What data** do you need for it? Those are tags. For example, "how high up the block was".

Put each part into a few plain words, the way you'd describe the game itself: `player breaks block`, `narrate`, `location`. Names in Denizen almost always match ordinary words.

### The Meta Documentation

The main reference is the [DenizenM meta documentation](https://denizenm-meta.middlexen.dev). It documents everything in Denizen: every command, tag, event and mechanism, plus the DenizenM features.

![](images/meta_home.png)

The sections at the top match what you already know from the guide:

- **Commands** — commands, the things written after a `-`.
- **Tags** — tags in `<angle brackets>`.
- **Events** — events for `world` scripts.
- **Mechanisms** — mechanisms for the `adjust` command.
- **Object Types** — object types: `PlayerTag`, `LocationTag`, `ItemTag` and others.
- **Languages** — explanation articles on specific topics, like how command syntax works.

### Searching

The easiest way is to type a word into the search on the front page. It searches all sections at once:

![](images/meta_search.png)

Searching for `health` found 41 matches: the `health` command, health tags, mechanisms, events. At the top there are filter buttons. **Core**, **Depenizen** and **Citizens** show where an entry comes from. Depenizen and Citizens are separate plugins, and if your server doesn't have them, you won't have those commands and tags either.

If there are too many results, search inside the section you need: on the **Tags** page the search only looks at tags, on the **Events** page only at events.

### Reading a Command Page

Here's the top of the `give` command page:

![](images/meta_command.png)

The most important part is the **Syntax** line. It shows everything you can write after the command. The brackets in it mean this:

| Written as | Meaning |
|---|---|
| `[...]` | required, the command won't work without it |
| `(...)` | optional, only write it if you need it |
| `{...}` | the default value, used if you don't write anything |
| `<...>` | replace with your own value |
| no `<>` | written exactly as it is |
| `<#>` | a whole number |

A `|...` at the end means you can pass a whole list. You never type the brackets themselves into a script. Let's take apart the `give` syntax:

```text
give [<item>|...] (quantity:<#>) (unlimit_stack_size) (to:<inventory>) ...
```

- `[<item>|...]` — required: which item to give, you can give several at once as a list.
- `(quantity:<#>)` — optional: how many. `quantity:` is written as is, and you replace `<#>` with a number.
- `(unlimit_stack_size)` — an optional flag, written as the whole word.

So you get, for example, `- give diamond quantity:5`.

Further down the page there's the full description, related tags (**Related Tags**, which is also where the keys for `save:` are) and examples (**Usage**). The examples are especially useful: you can copy them and adjust them to your needs.

### Reading a Tag Page

Let's find the player's health tag. Search for `playertag.health`:

![](images/meta_tag.png)

Notice that it didn't find `PlayerTag.health`, it found `EntityTag.health`. In Denizen a player is also an entity, so every `EntityTag` tag works for players too. If you can't find a tag on `PlayerTag`, look on `EntityTag`.

A tag name reads like this: `EntityTag.health` means "an object of type `EntityTag` has a `.health` tag". In a script you replace `EntityTag` with anything that gives you an entity: `<player.health>`, `<npc.health>`, `<[wolf].health>`.

Two more useful lines:

- **Returns** — what the tag gives back. Here it's `ElementTag(Decimal)`, a decimal number. So you can chain number tags onto it, like `<player.health.round>`.
- **Mechanism** — which mechanism can **change** this value. Here it's `EntityTag.health`, meaning `- adjust <player> health:20`. There's more on mechanisms on [their own page](/guides/basics/mechanisms).

### Reading an Event Page

The block breaking event:

![](images/meta_event.png)

- **Event Lines** — how to write the event. `player breaks block` catches any block, `player breaks <material>` a specific one, like `player breaks diamond_ore`.
- **Switches** — extra conditions written with a colon. `with:<item>` only fires when the player breaks the block with a certain item: `on player breaks block with:diamond_pickaxe:`.
- **Contexts** — what data the event gives your script. These are the `<context...>` tags: here the block's location, its material, how much XP will drop.
- **Determine** — what you can change with `determine`. For example, `determine NOTHING` makes the block drop no items.
- **Cancellable** — whether the event can be cancelled with `determine cancelled`.

### A Full Example

The task: when a player finds diamond ore, tell them how high up it was. Breaking it down:

1. When? A player breaks diamond ore. Search the events for `breaks` and you find `player breaks <material>`.
2. What to do? Tell the player. That's the `narrate` command, which you already know.
3. What data? The event already has the block's location: `<context.location>`. All that's left is the height. Search the tags for `locationtag.y` and you find `LocationTag.y`.

Put it together:

```dscript_green
diamond_finder:
    type: world
    events:
        after player breaks diamond_ore:
        - narrate "<&b>You found diamonds at Y=<context.location.y>!"
```

You didn't need to know any of these in advance. You only needed to know what to look for.

### Test Tags With `/ex`

Before putting a tag you found into a script, test it right in the game with `/ex` <span class="parens">(it has [its own page](/guides/first-steps/ex-command))</span>:

```text
/ex narrate "Health: <player.health> of <player.health_max>"
```

![](images/ex_tag_test.png)

The debug shows what each tag turned into (`Filled tag <player.health> with '8.5'`), and the last line is the result itself.

And here's what happens if you misspell the name:

```text
/ex narrate "Health: <player.helth>"
```

![](images/ex_tag_typo.png)

Denizen tells you straight away that the tag `<player.helth>` is invalid, and points out which part it didn't understand: `helth`. Notice that the command still ran, and the text `player.helth` ended up in chat instead of a value. If you see a tag's name in chat where a number should be, a tag is broken somewhere.

### Hints in the Editor

If you write scripts in VS Code with the refined DenizenScript extension <span class="parens">(see [the editor page](/guides/first-steps/script-editor))</span>, you often don't need to open the meta at all. The extension suggests commands, tags and events as you type, shows the same description as the website when you hover over them, and underlines a misspelled tag before you even run the script. For questions like "what was that tag called again" it's the fastest option.

### Ask People

If neither the search nor the meta helped, ask in the [community Discord](https://discord.gg/F2nftfP3nq). Don't be shy: "which command does X" gets asked all the time, and people are happy to answer.

To get an answer faster:

- Describe **what you want to end up with**, not only how you're trying to do it. There's often a simpler way than the one you picked.
- If you already have a script that doesn't work, include the script and the debug. How to do that is on the [problem solving](/guides/first-steps/problem-solving) page.

> **In DenizenM:** every command and tag in the DenizenM meta has an **Async Status** line <span class="parens">(**Async Safety** for tags)</span>. It shows how the thing behaves in an async queue. **Main Thread Hand-Off**, as with `give` and `health` in the screenshots above, means that when called from an async queue it moves itself over to the server's main thread, and the script waits while it runs there. The **Async-Safe**, **Main Thread** and other buttons above the search results filter entries by this. Until you use `async`, you can ignore this line.

### Related Technical Docs

If you want to read some more about finding the right tools, here are a few technical guides you might consider...

Note: most users, especially those learning from the Denizen for the first time, should just continue on to the next guides page. These references might be of interest to later come back to after you've learned Denizen as far as this guide teaches.

- [Command syntax lang doc](https://denizenm-meta.middlexen.dev/Docs/Languages/command%20syntax)
- [All commands](https://denizenm-meta.middlexen.dev/Docs/Commands)
- [All tags](https://denizenm-meta.middlexen.dev/Docs/Tags)
- [All events](https://denizenm-meta.middlexen.dev/Docs/Events)

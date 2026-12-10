Output From Commands: The Save Argument
---------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why You Need This

Most commands just do something: `narrate` writes to chat, `heal` heals. But some commands **create** something new. `spawn` creates an entity, `run` creates a queue, `drop` creates an item on the ground.

Which raises a question: how do you get at the thing the command just created? Say you spawned a wolf and want to give it a name. Regular tags know nothing about that wolf: there might be hundreds of other wolves on the server, and `<player>` doesn't point at it either.

That's what the `save:` argument is for. It saves the command's result under a name you choose, and the `<entry[...]>` tag gets it back out later.

### How It Works

```dscript_green
pet_wolf:
    type: task
    script:
    - spawn wolf <player.location.forward_flat[3]> save:pet
    - define wolf <entry[pet].spawned_entity>
    - adjust <[wolf]> "custom_name:<player.name>'s pet"
    - adjust <[wolf]> custom_name_visible:true
    - narrate "<&a>Meet your new pet!"
```

Line by line:

1. `spawn wolf ... save:pet` creates a wolf three blocks in front of the player and remembers the result under the name `pet`. The name can be anything, just like a definition name.
2. `<entry[pet].spawned_entity>` takes the spawned entity out of the saved result. `pet` is your name, `spawned_entity` is a key the `spawn` command knows about.
3. From there it's a regular `EntityTag` object, and you can do anything with it. Here we give the wolf a name and make it show above its head.

Run `/ex run pet_wolf`:

![](images/save_pet_wolf.png)

Notice the second line: the result goes straight into the `wolf` definition. You don't have to do that, you could write `<entry[pet].spawned_entity>` on every line. But the definition is shorter, and it's obvious what object you're working with. It's a good habit to get into.

### Finding Out What a Command Saves

Every command has its own keys, and most commands have none at all: `narrate` or `heal` have nothing to save. The list of keys is on the command's page in the [meta documentation](https://denizenm-meta.middlexen.dev/Docs/Commands/spawn), under **Tags**. The lines you want look like this:

```text
<entry[saveName].spawned_entities> returns a list of entities that were spawned.
<entry[saveName].spawned_entity> returns the entity that was spawned (if you only spawned one).
```

Replace `saveName` with your own name from `save:`, and write the rest as it is.

The most useful ones to start with:

| Command | Key | What's inside |
|---|---|---|
| `spawn` | `spawned_entity` / `spawned_entities` | the spawned entity / list of entities |
| `drop` | `dropped_entity` / `dropped_entities` | the dropped item on the ground / list |
| `give` | `leftover_items` | items that didn't fit in the inventory |
| `run` | `created_queue` | the queue that was started |
| `shoot` | `shot_entity` | the projectile that was fired |
| `create` | `created_npc` | the NPC that was created <span class="parens">(needs Citizens)</span> |
| `webget` | `result`, `failed`, `status` | the site's response, whether it failed, the HTTP code |

### Example: Didn't Fit in the Inventory

We give the player a lot of diamonds and tell them whether everything fit:

```dscript_green
big_gift:
    type: task
    script:
    - give diamond quantity:3000 save:gift
    - if <entry[gift].leftover_items.is_empty>:
        - narrate "<&a>Everything fit in your inventory!"
    - else:
        - narrate "<&e>Your inventory is full, the rest is on the ground."
```

Here `leftover_items` is the list of items `give` couldn't fit. If it's empty, everything fit.

You don't need to drop the rest yourself: `give` already does that, by default anything that doesn't fit falls at the player's feet. If you don't want that, add `ignore_leftovers` to the command. Then nothing is dropped, and it's up to you what happens to the rest, for example saving it in a flag to hand out later. `leftover_items` holds the list either way.

![](images/save_big_gift.png)

### The Result of a Script You Ran

With `run`, the `created_queue` key gives you the queue that was started. The most common thing to take out of it is the value the script handed back with `determine`:

```dscript_green
roll_dice:
    type: task
    script:
    - determine <util.random.int[1].to[6]>

dice_game:
    type: task
    script:
    - ~run roll_dice save:roll
    - narrate "<&a>You rolled <entry[roll].created_queue.determination.first>!"
```

`determination` is a list of everything the queue determined, which is why we take `.first`.

Don't forget the `~` in front of `run`. Here `roll_dice` finishes instantly, but add a `wait` to it and without `~` you'd read the result before the script has returned it. There's more on this on the [Run/Inject options](/guides/basics/run-options) page.

![](images/save_dice_roll.png)

<span class="parens">(For calculations like this a [procedure](/guides/basics/procedures) is usually more convenient: its result is read straight from a tag, no `save:` or `~` needed. But if the script also has to do things in the world, `run` is the way.)</span>

### How Long a Saved Result Lives

A saved result belongs to the **queue** the command ran in. That gives you three rules.

**A `wait` doesn't erase it.** The script can wait as long as it likes: until it has finished running, the saved result stays put. Here the wolf is spawned, and 5 seconds later we find it through the same `<entry[pet]>` and remove it:

```dscript_green
temp_pet:
    type: task
    script:
    - spawn wolf <player.location.forward_flat[3]> save:pet
    - narrate "<&e>This wolf will disappear in 5 seconds..."
    - wait 5s
    - remove <entry[pet].spawned_entity>
    - narrate "<&e>Gone!"
```

**Other queues can't see it.** If you save in one script and then `run` another, `<entry[pet]>` won't work in the second one. The console will show the error `Invalid saved entry ID 'pet.spawned_entity'`. Pass what you need as a definition (`def.pet:<entry[pet].spawned_entity>`), or use `inject`, which runs in the same queue.

**Saving again under the same name overwrites the old one.** In a loop that's fine, as long as you grab the result right away:

```dscript_green
three_pets:
    type: task
    script:
    - define pets <list>
    - repeat 3:
        - spawn wolf <player.location.forward_flat[3]> save:pet
        - define pets:->:<entry[pet].spawned_entity>
    - narrate "<&a>Spawned <[pets].size> wolves."
```

On every pass `pet` points at the new wolf, and we add it to the `pets` list right away. After the loop, all three wolves are in the list.

The `define pets <list>` line isn't required here. If there's no `pets` definition yet, `define pets:->:...` creates the list itself and puts the first item in it. Starting with an empty list just makes the script clearer: you can see right away that `pets` is going to be a list.

### Don't Make the Name Dynamic

A common mistake is building the save name from a tag, so that "each one gets its own":

```dscript_red
three_pets:
    type: task
    script:
    - repeat 3:
        - spawn wolf <player.location.forward_flat[3]> save:pet_<[value]>
    - narrate "First wolf: <entry[pet_1].spawned_entity>"
```

Technically this works, but a script like this is hard to read and hard to fix. A save name should be just as fixed as a definition name. If you have several results, collect them in a list, like in the example above.

### When You Need `~`

Some commands don't have their result right away, only once they've finished their work. The main one is `webget`: the answer from a website doesn't arrive instantly. Commands like that have to be waited for with `~`, or the saved result won't exist yet:

```dscript_blue
- ~webget https://example.com save:page
- if <entry[page].failed>:
    - narrate "<&c>The site didn't answer."
- else:
    - narrate "Got <entry[page].result.length> characters back."
```

If a key's description in the meta says something like "Only works when you ~wait for the command", this is that case.

### Common Mistakes

- **A typo in the key.** `<entry[pet].spawned_entitys>` simply won't work. Check the Tags section in the meta.
- **Reading the saved result in a different queue.** After `run` it stays behind in the old queue, see above.
- **Forgetting `~`** on `run`, `webget` and other commands that don't finish right away.
- **`save:` on a command that has nothing to save.** `- narrate "hi" save:x` won't give an error, but there'll be nothing to read from `<entry[x]>` either.
- **Dynamic names** like `save:pet_<[value]>`. Use a fixed name and a list.

> **In DenizenM:** `save:` also works with async runs. After `- ~run heavy_task async save:result` you read the result the same way: `<entry[result].created_queue.determination.first>`. The script meanwhile ran on a separate thread and put no load on the server. This is a DenizenM-only feature.

### Related Technical Docs

If you want to read some more about the save argument, here are a few technical guides you might consider...

Note: most users, especially those learning from the Denizen for the first time, should just continue on to the next guides page. These references might be of interest to later come back to after you've learned Denizen as far as this guide teaches.

- [Save argument lang doc](https://denizenm-meta.middlexen.dev/Docs/Languages/the%20save%20argument)
- [Spawn command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/spawn)
- [Give command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/give)
- [Webget command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/webget)

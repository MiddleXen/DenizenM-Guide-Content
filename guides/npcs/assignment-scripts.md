Who Am I: Assignment Scripts
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What You'll Need

NPCs themselves come from the [Citizens](https://ci.citizensnpcs.co/job/Citizens2/) plugin, and Denizen brings them to life. So for this section you need both on your server. Citizens is updated for each Minecraft version, so pick a build that supports yours.

Create your first NPC in-game:

```
/npc create Greeter
```

It appears where you're standing and becomes *selected* right away. All `/npc` commands work on the selected NPC. To select another one, look at it and type `/npc select`.

For now it's just a statue. Let's give it some character.

### Your First Script

An NPC's behavior is described by a script of type `assignment`: you write the script, then assign it to an NPC.

```dscript_green
greeter_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        on click:
        - chat "Hello, <player.name>!"
```

Load the script with `/ex reload` and assign it to the selected NPC:

```
/npc assignment --set greeter_assignment
```

Now right-click the NPC:

![](images/greeter_click.png)

You can also assign it with a Denizen command: `/ex assignment set script:greeter_assignment`. That's useful when a script creates the NPC.

### How It Works

The `actions` key lists *actions*: things that happen in the life of this NPC. They look like the events in [world scripts](/guides/first-steps/world-script), with one important difference. A world script listens to the whole server, and you'd have to check which NPC was clicked. Actions only fire for the NPCs this script is assigned to.

**`on assignment`** runs once, at the moment of assignment. This is where you set the NPC up: enable triggers, change its looks, put an item in its hand.

**`on click`** runs on every right-click. At that moment both the player and the NPC are linked, so both `<player>` and `<npc>` work.

The `chat` command speaks as the NPC. Unlike `narrate`, the message carries the NPC's name, and players nearby may overhear it.

#### The `trigger` Command

A *trigger* is a way for a player to interact with an NPC. There are four:

| Trigger | When it fires | By default |
|---|---|---|
| `click` | The NPC is right-clicked | On |
| `chat` | A player chats near the NPC | On |
| `damage` | The NPC is left-clicked | Off |
| `proximity` | A player comes near or leaves | Off |

The last column is set in [the config](/guides/background/config) and may be different on another server. So always enable the triggers you need in `on assignment` yourself, even `click`.

To see what's enabled on the selected NPC, use `/npc trigger`.

Triggers have a short pause between firings; for `click` it's two seconds. If you click faster, the extra clicks are ignored. You can change the pause: `- trigger name:click state:true cooldown:5s`.

### Other Actions

There are many actions. A few useful ones:

- `on spawn`: the NPC appeared in the world;
- `on damaged`: the NPC took damage, from a player or a mob;
- `on death`: the NPC was killed;
- `on enter proximity` and `on exit proximity`: a player came near or left. These need the `proximity` trigger enabled.

The full list is [in the documentation](https://denizenm-meta.middlexen.dev/Docs/Actions).

### One Script For Many NPCs

If your server has ten shopkeepers, you don't need ten scripts. Assign the same one to all of them, and keep the differences in [flags](/guides/basics/flags) on the NPCs themselves:

```dscript_green
shopkeeper_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        on click:
        - chat "Welcome to the <npc.flag[shop_name].if_null[shop]>!"
```

Select an NPC and flag it: `/ex flag <npc> shop_name:bakery`. That shopkeeper says "Welcome to the bakery!", and those without the flag say "Welcome to the shop!".

### After You Change The Script

Regular edits take effect after `/ex reload`, and you don't need to assign the script again. The exception is `on assignment`. It already ran once and won't repeat on its own. If you added, say, a new trigger to it, assign the script once more with the same `/npc assignment --set` command.

### When That's Not Enough

The `on click` action does the same thing every time. That's fine for a greeting, but not for a conversation: the NPC has to remember what you've already talked about. That's what [interact scripts](/guides/npcs/interact-scripts) are for, on the next page.

### Related Technical Docs

- [Assignment script containers doc](https://denizenm-meta.middlexen.dev/Docs/Languages/assignment%20script%20containers)
- [List of all assignment script actions](https://denizenm-meta.middlexen.dev/Docs/Actions)
- [Trigger command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)
- [Assignment command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/assignment)

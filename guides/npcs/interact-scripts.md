What Do I Do: Interact Scripts
------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why Another Type

An [assignment script](/guides/npcs/assignment-scripts) always answers a click the same way. Conversations don't work like that. An innkeeper offers a room first, and only takes the money once the player agrees.

An interact script splits the conversation into *steps*. The NPC reacts differently on each step, and each player has their own: the innkeeper may have only just greeted one of them while another is already paying.

### The Innkeeper

```dscript_green
innkeeper_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - innkeeper_interact

innkeeper_interact:
    type: interact
    steps:
        start*:
            click trigger:
                script:
                - chat "Welcome! A bed is 5 coins. Click me again if you want one."
                - zap confirm 30s
        confirm:
            click trigger:
                script:
                - if <player.flag[coins].if_null[0]> < 5:
                    - chat "Come back when you have 5 coins."
                    - zap *
                    - stop
                - flag <player> coins:-:5
                - heal
                - chat "Sleep well, <player.name>."
                - zap *
```

You still assign the assignment script to the NPC: `/npc assignment --set innkeeper_assignment`. The interact script is attached to it in the `interact scripts` key.

Give yourself some coins with `/ex flag <player> coins:12` and click the NPC twice:

![](images/innkeeper_steps.png)

### Steps

You make up the step names yourself. There are two here: `start` and `confirm`.

The asterisk in `start*` marks the default step, where every new player begins. Instead of the asterisk you can name a step `1` or `default`. But if there's more than one step, one of them has to be the starting one. Otherwise the script fails to load with the error `Must specify a default step`.

Inside a step are the triggers the NPC responds to on it. If the current step doesn't have the trigger in question, the NPC stays silent.

#### Moving On: The `zap` Command

`zap` moves the player to another step:

- `- zap confirm`: go to the `confirm` step;
- `- zap *`: go back to the default step;
- `- zap confirm 30s`: go there for 30 seconds, then return to the default step.

It's best to always give a time when the NPC is waiting for an answer. A player may get distracted and leave, then come back a day later, click the innkeeper just to say hello, and unexpectedly pay for a room.

Without a time, the step is remembered for good, even across server restarts. For a quest that takes a player several days, that's exactly what you want.

#### Checking Or Changing The Step From Outside

Sometimes another script needs to change the step. For example, the player killed the last zombie and it's time to hand the quest in. In that case, name the interact script:

```dscript_green
- zap innkeeper_interact confirm
```

To check which step a player is on, use `<script[innkeeper_interact].step[<player>]>`.

### Click Triggers And The Held Item

You've already seen the simplest trigger, `click trigger`. It can also respond differently depending on the item in the player's hand:

```dscript_green
collector_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - collector_interact

collector_interact:
    type: interact
    steps:
        1:
            click trigger:
                1:
                    trigger: emerald
                    script:
                    - take iteminhand
                    - chat "An emerald! Thank you, <player.name>."
                2:
                    script:
                    - chat "I only care about emeralds."
```

The `trigger` key takes an item, including the name of your own [item script](/guides/basics/custom-items). The option without a `trigger` fires if none of the others matched.

### The Other Triggers

- [`chat trigger`](/guides/npcs/chat-trigger): the NPC answers what the player says.
- [`proximity trigger`](/guides/npcs/proximity-trigger): the NPC notices a player coming near.
- `damage trigger`: a left-click. It's written just like `click trigger`, and fires even if the NPC is invulnerable.

### Common Mistakes

- **The NPC is silent.** Check in order: whether the trigger is enabled <span class="parens">(`/npc trigger`)</span>, whether the assignment script is assigned, whether the interact script is attached to it, and whether the console shows errors after `/ex reload`.
- **The NPC is stuck on a step.** Most likely there's a forgotten `zap *` somewhere. Send yourself back to the start with `/ex zap innkeeper_interact *`.
- **All the lines come out at once.** Put `- wait 2s` between them. But keep in mind that the player has time to click again while it waits. How to guard against that is shown in [the quest example](/guides/put-it-together/kill-quest).

### Related Technical Docs

- [Interact script containers doc](https://denizenm-meta.middlexen.dev/Docs/Languages/interact%20script%20containers)
- [Interact script triggers language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/Interact%20Script%20Triggers)
- [Click triggers language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/click%20triggers)
- [Zap command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)

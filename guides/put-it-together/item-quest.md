Item Quest
----------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What You'll Build

A thief has stolen the village elder's family heirloom. The player agrees to help, finds the thief, takes the heirloom back and returns it. The reward is five emeralds, and the quest can be repeated three days later.

What sets this apart from the [kill quest](/guides/put-it-together/kill-quest) is that there are two NPCs, and one changes how the other behaves. It also adds a custom item and the proximity trigger. If any of that is new to you, look at these first:

- [Custom items](/guides/basics/custom-items);
- [Interact scripts](/guides/npcs/interact-scripts), [chat trigger](/guides/npcs/chat-trigger) and [proximity trigger](/guides/npcs/proximity-trigger).

The whole script is at the end of the page.

### The Plan

For each player, the elder has four steps:

1. **`offer`**: offers the quest. The default step.
2. **`answer`**: waits for an answer.
3. **`waiting`**: the quest is taken, and the elder waits for the heirloom.
4. **`done`**: the quest is complete, and a break is on.

The thief has three steps:

1. **`idle`**: sends everyone away. The default step.
2. **`has_quest`**: the player comes from the elder, and the thief hands over the heirloom.
3. **`gave_item`**: the heirloom has been handed over.

No flags are needed here: the steps show where the player is in the quest. The main trick is that the elder switches the thief's step when the player agrees.

### Step 1. The Heirloom

First, describe the item the player will go after:

```dscript_green
heirloom:
    type: item
    material: golden_hoe
    display name: <aqua><bold>Family Heirloom
    lore:
    - <gray>The village elder's family heirloom.
    - <gold>Bring it back to the elder.
    enchantments:
    - lure:1
    mechanisms:
        hides: all
```

A golden hoe is used because nobody will want to keep it. The `lure` enchantment is useless on a hoe, but it makes the item glow. The `hides: all` mechanism hides the enchantment line, so only the glow is left.

### Step 2. The Elder: The Offer

```dscript_green
elder_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:6
    interact scripts:
    - elder_interact
```

Besides click and chat, the proximity trigger is on, with a radius of 6 blocks: the elder calls out to people walking by.

```dscript_green
offer*:
    proximity trigger:
        entry:
            script:
            - chat "Hey, you! Over here! I need help!"
    click trigger:
        script:
        - chat "A thief took my family heirloom. Will you get it back?"
        - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
        - zap answer 2m
```

`entry` fires when a player enters the radius. A click asks the question, shows the buttons, and moves the player to the `answer` step for two minutes.

### Step 3. The Answer

```dscript_green
answer:
    chat trigger:
        1:
            trigger: /Yes/, I'll find it.
            script:
            - chat "Thank you! The thief hides by the old well."
            - narrate "<gray>Quest started: get the heirloom back from the thief."
            - zap thief_interact has_quest
            - zap waiting
        2:
            trigger: /regex:(?i)\b(no|nope)\b/, too dangerous.
            script:
            - chat "I understand. It's dangerous."
            - zap *
    proximity trigger:
        exit:
            script:
            - chat "Not even a simple 'no'?"
            - zap *
```

The key line here is `zap thief_interact has_quest`. When you give `zap` a script name, it switches the step in that other interact script, not the current one. Steps are kept for each player separately, so the thief only starts talking differently to this player.

There's also a `proximity trigger` with `exit`: if the player walks off without a word, the elder takes offense and sends them back to `offer`. This trigger only exists on the `answer` step, so walking away does nothing on the other steps.

![](images/heirloom_accept.png)

### Step 4. The Thief

```dscript_green
thief_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - thief_interact

thief_interact:
    type: interact
    steps:
        idle*:
            click trigger:
                script:
                - chat "What are you looking at?"
        has_quest:
            click trigger:
                script:
                - chat "The old man sent you, didn't he? Fine, take this junk."
                - give heirloom
                - narrate "<gray>Bring the heirloom back to the elder."
                - zap gave_item
        gave_item:
            click trigger:
                script:
                - if <player.inventory.contains_item[heirloom]>:
                    - chat "You got what you came for. Go away!"
                    - stop
                - chat "Lost it already? Here, and don't come back."
                - give heirloom

```

By default the thief is rude. On the `has_quest` step he hands over the heirloom and moves to `gave_item`.

On `gave_item` he checks whether the player has the heirloom. If the player dropped or lost it, the thief gives a new one. Without this the quest could get stuck forever: the elder waits for the item, and there's nowhere left to get it.

### Step 5. The Return

```dscript_green
waiting:
    click trigger:
        1:
            trigger: heirloom
            script:
            - take iteminhand
            - chat "My heirloom! I can't thank you enough."
            - give emerald quantity:5
            - toast "Quest complete: The Family Heirloom" icon:heirloom
            - zap thief_interact idle
            - zap done 3d
        2:
            script:
            - chat "Did you find the thief? He hides by the old well."
```

The first option fires if the player is holding the heirloom: the `trigger` key holds the item script's name. Then `take iteminhand` takes it, the player gets emeralds, and `toast` shows a notification in the corner of the screen, like an advancement does.

The second option, without `trigger`, fires in every other case and reminds the player where to go.

![](images/heirloom_return.png)

After the reward, the thief goes back to `idle`, otherwise you could take heirlooms from him forever. The elder moves to `done` for three days.

### Step 6. The Break

```dscript_green
done:
    click trigger:
        script:
        - chat "Thank you again, <player.name>."
        - narrate "<gray>You can repeat this quest in <script.step_expiration.from_now.formatted>."
```

`<script.step_expiration>` returns when the time on the current step runs out. Three days later `zap` sends the player back to `offer` by itself, and the quest can be taken again.

### The Whole Script

```dscript_green
heirloom:
    type: item
    material: golden_hoe
    display name: <aqua><bold>Family Heirloom
    lore:
    - <gray>The village elder's family heirloom.
    - <gold>Bring it back to the elder.
    enchantments:
    - lure:1
    mechanisms:
        hides: all

elder_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:6
    interact scripts:
    - elder_interact

elder_interact:
    type: interact
    steps:
        offer*:
            proximity trigger:
                entry:
                    script:
                    - chat "Hey, you! Over here! I need help!"
            click trigger:
                script:
                - chat "A thief took my family heirloom. Will you get it back?"
                - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
                - zap answer 2m
        answer:
            chat trigger:
                1:
                    trigger: /Yes/, I'll find it.
                    script:
                    - chat "Thank you! The thief hides by the old well."
                    - narrate "<gray>Quest started: get the heirloom back from the thief."
                    - zap thief_interact has_quest
                    - zap waiting
                2:
                    trigger: /regex:(?i)\b(no|nope)\b/, too dangerous.
                    script:
                    - chat "I understand. It's dangerous."
                    - zap *
            proximity trigger:
                exit:
                    script:
                    - chat "Not even a simple 'no'?"
                    - zap *
        waiting:
            click trigger:
                1:
                    trigger: heirloom
                    script:
                    - take iteminhand
                    - chat "My heirloom! I can't thank you enough."
                    - give emerald quantity:5
                    - toast "Quest complete: The Family Heirloom" icon:heirloom
                    - zap thief_interact idle
                    - zap done 3d
                2:
                    script:
                    - chat "Did you find the thief? He hides by the old well."
        done:
            click trigger:
                script:
                - chat "Thank you again, <player.name>."
                - narrate "<gray>You can repeat this quest in <script.step_expiration.from_now.formatted>."

thief_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - thief_interact

thief_interact:
    type: interact
    steps:
        idle*:
            click trigger:
                script:
                - chat "What are you looking at?"
        has_quest:
            click trigger:
                script:
                - chat "The old man sent you, didn't he? Fine, take this junk."
                - give heirloom
                - narrate "<gray>Bring the heirloom back to the elder."
                - zap gave_item
        gave_item:
            click trigger:
                script:
                - if <player.inventory.contains_item[heirloom]>:
                    - chat "You got what you came for. Go away!"
                    - stop
                - chat "Lost it already? Here, and don't come back."
                - give heirloom
```

### How To Test It

Create the two NPCs well apart, more than six blocks, so the elder's proximity trigger doesn't get in the way:

```
/npc create Elder
/npc assignment --set elder_assignment
/npc create Thief
/npc assignment --set thief_assignment
```

Go through the quest: the elder, the thief, then the elder again with the heirloom in hand.

To do it again without waiting, send the elder back to the first step: `/ex zap elder_interact *`.

### What You Could Add

- **Keep the heirloom from being dropped.** An `on player drops heirloom` event with `determine cancelled` stops it from being thrown on the ground.
- **A time limit.** `zap waiting 1h` instead of `zap waiting` sends the player back to `offer` if they don't make it within an hour. Just remember to send the thief back to `idle` too.
- **A quest chain.** Instead of `done`, move the player to a step that offers the next task.

### Related Technical Docs

- [Zap command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)
- [Take command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/take)
- [Toast command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/toast)
- [ScriptTag.step_expiration tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/scripttag.step_expiration)

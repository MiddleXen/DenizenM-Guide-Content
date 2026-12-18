Kill Quest
----------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What You'll Build

A farmer asks you to kill five zombies. The player agrees, goes hunting and sees a counter above the hotbar. Back at the farmer, they get a diamond, and they can only take the quest again a day later.

This brings together almost everything from the earlier sections, so go through these first:

- [Assignment scripts](/guides/npcs/assignment-scripts) and [interact scripts](/guides/npcs/interact-scripts);
- [Chat trigger](/guides/npcs/chat-trigger);
- [Flags](/guides/basics/flags) and [world scripts](/guides/first-steps/world-script).

The quest is built step by step, and each step below is a piece of one script. The whole thing is at the end of the page.

### The Plan

Before writing any code, it's worth splitting the quest into states. For each player, the farmer is in one of three:

1. **`offer`**: the farmer offers the job. This is the default step.
2. **`answer`**: the farmer has asked a question and waits for a yes or a no.
3. **`hunting`**: the player took the quest. Clicking the farmer shows how many are left, or hands out the reward.

Interact script steps are kept separately for each player, so one farmer can wait for an answer from one player while rewarding another.

The zombie kills are counted in the player flag `zombie_quest_kills`. As long as that flag exists, the player is on the quest.

### Step 1. The NPC

The assignment script turns on the two triggers we need and links the interact script:

```dscript_green
farmer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - farmer_interact
```

Create an NPC and assign the script:

```
/npc create Farmer
/npc assignment --set farmer_assignment
```

### Step 2. The Offer

```dscript_green
offer*:
    click trigger:
        script:
        - if <player.has_flag[zombie_quest_cooldown]>:
            - chat "Thanks again! Come back in <player.flag_expiration[zombie_quest_cooldown].from_now.formatted>."
            - stop
        - if <player.has_flag[farmer_talking]>:
            - stop
        - flag <player> farmer_talking expire:10s
        - chat "Zombies break into my farm every night."
        - wait 2s
        - chat "Kill five of them, and I'll pay you a diamond. Deal?"
        - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
        - flag <player> farmer_talking:!
        - zap answer 1m
```

Let's go through it.

**A break between quests.** After the reward, the player gets a `zombie_quest_cooldown` flag for a day. While it's there, the farmer says how long is left, and that's it. The `flag_expiration` tag returns when the flag will disappear, and `.from_now.formatted` turns it into a readable `23h 59m`.

**Protection from extra clicks.** There's a `wait 2s` between the lines. If the player clicks again during those two seconds, the script starts a second time alongside the first, and the lines get mixed up. So we set a `farmer_talking` flag for the conversation and check it at the start. `expire:10s` is there in case the script stops halfway: the flag still goes away by itself.

<span class="parens">There's also the `engage` command, which does the same thing more briefly. But it locks the NPC for every player at once, and the flag only for one.</span>

**Buttons.** `.click_chat[yes]` turns a word into a button: clicking it is the same as typing `yes` in chat.

**Moving on.** `zap answer 1m` moves the player to the `answer` step. After a minute without an answer, they go back to `offer` by themselves, so the farmer doesn't wait forever.

![](images/zombie_offer.png)

### Step 3. The Answer

```dscript_green
answer:
    chat trigger:
        1:
            trigger: /Yes/, I'll do it.
            script:
            - flag <player> zombie_quest_kills:0
            - chat "Great! Come back when it's done."
            - narrate "<gray>Quest started: kill 5 zombies."
            - zap hunting
        2:
            trigger: /regex:(?i)\b(no|nope)\b/, not today.
            script:
            - chat "Shame. Ask me if you change your mind."
            - zap *
```

The text after the keyword is what the player "says" in chat. If they typed `yes` or clicked the button, chat shows `You -> Farmer: Yes, I'll do it.`

The "no" uses a regular expression. A plain `/No/` would also fire on `I know`; the details are on the [chat trigger](/guides/npcs/chat-trigger) page.

A player who agrees gets a `zombie_quest_kills:0` counter and moves to the `hunting` step. There's no time on `zap` here: the quest shouldn't cancel itself while the player is out hunting.

### Step 4. The Counter

Killing a zombie is a world event, not a click on the NPC, so it needs a separate world script:

```dscript_green
zombie_quest_events:
    type: world
    events:
        after player kills zombie flagged:zombie_quest_kills:
        - if <player.flag[zombie_quest_kills]> >= 5:
            - stop
        - flag <player> zombie_quest_kills:++
        - define kills <player.flag[zombie_quest_kills]>
        - actionbar "<gray>Zombies: <white><[kills]>/5"
        - if <[kills]> == 5:
            - narrate "<green>Done! Go back to the farmer for your reward."
```

The `flagged:zombie_quest_kills` switch only lets players on the quest through. Everyone else can kill as many zombies as they like, and the script won't even start.

`flag <player> zombie_quest_kills:++` adds one. The check at the start keeps the counter from going past five, and `actionbar` shows the progress above the hotbar:

![](images/zombie_progress.png)

The event starts with `after`, not `on`. We don't need to cancel the kill, and `after` fires once the zombie is definitely dead.

### Step 5. The Reward

```dscript_green
hunting:
    click trigger:
        script:
        - define kills <player.flag[zombie_quest_kills].if_null[0]>
        - if <[kills]> < 5:
            - chat "That's <[kills]> of 5. Keep going!"
            - stop
        - flag <player> zombie_quest_kills:!
        - give diamond
        - chat "Five zombies! Here's your diamond."
        - flag <player> zombie_quest_cooldown expire:1d
        - zap *
```

If there are fewer than five zombies, the farmer says how many there are so far. `if_null[0]` covers the case where the flag is missing for some reason.

If five are in, we remove the counter, give a diamond, set a one-day break, and send the player back to the default step with `zap *`. A day later the quest can be taken again.

### The Whole Script

```dscript_green
farmer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - farmer_interact

farmer_interact:
    type: interact
    steps:
        offer*:
            click trigger:
                script:
                - if <player.has_flag[zombie_quest_cooldown]>:
                    - chat "Thanks again! Come back in <player.flag_expiration[zombie_quest_cooldown].from_now.formatted>."
                    - stop
                - if <player.has_flag[farmer_talking]>:
                    - stop
                - flag <player> farmer_talking expire:10s
                - chat "Zombies break into my farm every night."
                - wait 2s
                - chat "Kill five of them, and I'll pay you a diamond. Deal?"
                - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
                - flag <player> farmer_talking:!
                - zap answer 1m
        answer:
            chat trigger:
                1:
                    trigger: /Yes/, I'll do it.
                    script:
                    - flag <player> zombie_quest_kills:0
                    - chat "Great! Come back when it's done."
                    - narrate "<gray>Quest started: kill 5 zombies."
                    - zap hunting
                2:
                    trigger: /regex:(?i)\b(no|nope)\b/, not today.
                    script:
                    - chat "Shame. Ask me if you change your mind."
                    - zap *
        hunting:
            click trigger:
                script:
                - define kills <player.flag[zombie_quest_kills].if_null[0]>
                - if <[kills]> < 5:
                    - chat "That's <[kills]> of 5. Keep going!"
                    - stop
                - flag <player> zombie_quest_kills:!
                - give diamond
                - chat "Five zombies! Here's your diamond."
                - flag <player> zombie_quest_cooldown expire:1d
                - zap *

zombie_quest_events:
    type: world
    events:
        after player kills zombie flagged:zombie_quest_kills:
        - if <player.flag[zombie_quest_kills]> >= 5:
            - stop
        - flag <player> zombie_quest_kills:++
        - define kills <player.flag[zombie_quest_kills]>
        - actionbar "<gray>Zombies: <white><[kills]>/5"
        - if <[kills]> == 5:
            - narrate "<green>Done! Go back to the farmer for your reward."
```

### How To Test It

1. Create an NPC and assign the script, as in step 1.
2. Click the farmer and agree.
3. Summon zombies with `/summon zombie` and kill five. Creative mode makes it easiest.
4. Go back to the farmer for the diamond.

To do the quest again without waiting, remove the break: `/ex flag <player> zombie_quest_cooldown:!`.

If something doesn't work, turn on debug and see what the console says, as described in [Problem Solving](/guides/first-steps/problem-solving).

### What You Could Add

- **Other mobs.** Replace `zombie` in the event with `skeleton`, or with `zombie|husk` so both kinds count.
- **The number in one place.** The five shows up in the script several times. Storing it once in a definition or a server flag makes the difficulty easier to change.
- **Quitting the quest.** Add a chat trigger on `/regex:(?i)\bquit\b/` to the `hunting` step that removes the flag and runs `zap *`.

### Related Technical Docs

- [Zap command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)
- [Entity kills entity event doc](https://denizenm-meta.middlexen.dev/Docs/Events/entity%20killed)
- [Flag command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/flag)
- [Actionbar command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/actionbar)

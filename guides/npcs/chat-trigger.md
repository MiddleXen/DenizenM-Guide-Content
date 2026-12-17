Talking To NPCs: Chat Triggers
------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What It Looks Like

With a `chat trigger`, the player writes to the NPC in regular chat, and the NPC answers. A guard at the gate asks whether you want to enter, and how old you are:

```dscript_green
guard_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - guard_interact

guard_interact:
    type: interact
    steps:
        start*:
            click trigger:
                script:
                - chat "Halt! Do you want to enter the castle?"
                - narrate "<&7>Say <element[<&a>yes].click_chat[yes]> <&7>or <element[<&c>no].click_chat[no]><&7>."
                - zap question 1m
        question:
            chat trigger:
                1:
                    trigger: /yes|sure/, I want to enter
                    script:
                    - chat "And how old are you?"
                    - zap age 1m
                2:
                    trigger: /no/, not today
                    script:
                    - chat "Then move along."
                    - zap *
                3:
                    trigger: /*/
                    script:
                    - chat "I asked a simple question. Yes or no?"
        age:
            chat trigger:
                1:
                    trigger: /regex:\d+/
                    script:
                    - if <context.keyword> < 16:
                        - chat "Only <context.keyword>? Too young."
                    - else:
                        - chat "<context.keyword>? Go on in."
                    - zap *
                2:
                    trigger: /*/
                    script:
                    - chat "That's not a number."
```

![](images/guard_chat.png)

If steps and `zap` are new to you, read about [interact scripts](/guides/npcs/interact-scripts) first.

### What Goes In `trigger`

The word the player has to say goes between the slashes. Options are checked in order, and the first match fires.

| Written as | When it fires |
|---|---|
| `/hello/` | The message contains `hello` |
| `/yes\|sure/` | It contains either word |
| `/strict:hello/` | The message is only `hello` |
| `/regex:\d+/` | The regular expression matched, here any number |
| `/*/` | The player wrote anything at all |

Upper and lower case don't matter <span class="parens">(except in `regex`)</span>.

The text outside the slashes is how the player's line will look in chat. The player just types `sure`, and chat shows `You -> Guard: sure, I want to enter`.

Put `/*/` last: it always matches, so nothing after it gets a turn. And you nearly always want one. Without it, if a player types something unexpected, the NPC stays silent, and there's no telling whether it's broken or just didn't hear.

#### Careful With Short Words

The word is looked for anywhere in the message, even inside other words. So `/no/` fires on `no`, on `I don't know`, and on `snow`. If that gets in the way, be more specific:

- `/strict:no/`: the whole message is `no`;
- `/regex:(?i)\b(no|nope)\b/`: the message has `no` or `nope` in it as a separate word. The `(?i)` part ignores case, and `\b` means a word boundary.

### What The Player Said

- `<context.keyword>`: the word that set the trigger off. For `/regex:\d+/` it's the number that was found: out of `I am 25`, the guard took `25`.
- `<context.message>`: the whole message.

Remember that a player wrote this. Check the value before you use it, and [never run it through `.parsed`](/guides/advanced/parse-tag).

### Buttons Instead Of Typing

Players can't be bothered to type answers. The `.click_chat[yes]` tag turns a word in chat into a button: clicking it is the same as the player typing `yes` to the NPC next to them. That's how `yes` and `no` are made in the example.

> **In DenizenM:** this works out of the box. The button needs the `denizen.clickable` permission, and in DenizenM every player has it by default. In regular Denizen you have to grant it with a permissions plugin.

### Why The NPC Can't Hear

Regular chat shouldn't reach an NPC by accident, so to get an answer the player has to:

- stand within 3 blocks of the NPC;
- face it;
- be able to see it, not be behind a wall.

If any of that isn't met, the message goes to regular chat as usual. It also goes there if the current step has no `chat trigger`.

You can change the distance in `on assignment`: `- trigger name:chat state:true radius:5`. Don't make it too large, or the NPC will start butting into other people's conversations. The other conditions are set in [the config](/guides/background/config), under `Triggers.Chat`.

### Related Technical Docs

- [Chat triggers language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/chat%20triggers)
- [Click_chat tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/elementtag.click_chat)
- [Trigger command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)

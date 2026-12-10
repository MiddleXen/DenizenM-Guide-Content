Квест на доставку предмета (Частично)
-------------------------------------

### Пример скрипта

Текстовый разбор ещё в разработке, но ниже приведён полностью рабочий пример квеста на доставку предмета между двумя NPC с подробными комментариями.

Скрипт рассчитан на современный `plugins/Denizen/config.yml` (где `Interact -> Queue speed: instant`). Удобнее всего открыть его в [редакторе скриптов](/guides/first-steps/script-editor).

[Ссылка на Pastebin](https://paste.denizenscript.com/View/89670)

```dscript_green
# | Как подключить скрипт:
# /npc create Questy McQuestface
# /npc assignment --set item_questgiver_assign
# Затем в точке назначения:
# /npc create Thiefy McThiefface
# /npc assignment --set item_quest_goal_assign
# Сбросить кулдаун при тестировании:
# /ex zap item_questgiver_interact *
# После тестов добавьте 'debug: false' в каждый контейнер.

my_item_quest_item:
    type: item
    material: golden_hoe
    display name: <&b><bold>Priceless Heirloom
    lore:
    - <&7>Questy McQuestface's priceless family heirloom.
    - <&6>[Must Return To Quest Town]
    enchantments:
    - lure:1
    mechanisms:
        hides: all

item_questgiver_assign:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:10
    interact scripts:
    - item_questgiver_interact

item_questgiver_interact:
    type: interact
    steps:
        default*:
            proximity trigger:
                entry:
                    script:
                    - chat "Hey! Over here! I need help!"
            click trigger:
                script:
                - chat "Hi <player.name>! Can you help me? I lost my valuable item!"
                - narrate "<&7>[<element[<&b>Yes I accept].click_chat[yes].on_hover[Click to start quest]> or <element[<&b>No not right now].click_chat[no].on_hover[Click to refuse quest]>]"
                - zap wait_for_accept 5m
        wait_for_accept:
            click trigger:
                script:
                - chat "... Well? Yes or no?!"
                - narrate "<&7>[<element[<&b>Yes I accept].click_chat[yes].on_hover[Click to start quest]> or <element[<&b>No not right now].click_chat[no].on_hover[Click to refuse quest]>]"
            chat trigger:
                1:
                    trigger: /Yes/ I accept
                    script:
                    - chat "Great! Thiefy McThiefface has my item over in Destination Townshiplandplaceville."
                    - chat "It's a priceless family heirloom and I need it returned! I'll reward you well!"
                    - narrate "<&7>[Quest <&b><bold>Priceless Example Quest Of Generations<&7> accepted. Travel to Destination Townshiplandplaceville and speak to Thiefy McThiefface.]"
                    - zap item_quest_goal_interact can_give_item
                    - zap wait_for_return
                2:
                    trigger: /No/ not right now
                    script:
                    - chat "Okay. Maybe somebody more cool and heroic than you will do my quest for me."
                    - narrate "<&7>[Quest refused]"
                    - zap *
            proximity trigger:
                exit:
                    script:
                    - chat "Wow! Rude! Not even a simple 'no'? :("
                    - narrate "<&7>[Quest refused]"
                    - zap *
        wait_for_return:
            click trigger:
                1:
                    trigger: my_item_quest_item
                    script:
                    - chat "Wow! My heirloom!"
                    - take item:my_item_quest_item
                    - narrate "<&7>[<&b><bold>Priceless Family Heirloom<&7> removed]"
                    - chat "Thank you adventurer! Here's your reward!"
                    - toast "Quest Complete: <&b><bold>Priceless Example Quest Of Generations" icon:my_item_quest_item
                    - give xp quantity:1000
                    - narrate "<&7>[Got <&b>1000 XP<&7>]"
                    - narrate "<&7>[Quest <&b><bold>Priceless Example Quest Of Generations<&7> complete. May be repeated in 3 days.]"
                    - zap on_cooldown 3d
                2:
                    script:
                    - chat "Well? Where is it!?"
                    - narrate "<&7>[Travel to Destination Townshiplandplaceville and speak to Thiefy McThiefface.]"
        on_cooldown:
            click trigger:
                script:
                - narrate "Thanks for returning my item :D"
                - narrate "<&7>[You may repeat this quest after <&b><script.step_expiration.from_now.formatted><&7>]"

item_quest_goal_assign:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - item_quest_goal_interact

item_quest_goal_interact:
    type: interact
    steps:
        default*:
            click trigger:
                script:
                - chat "Who are you? What do you want?"
        can_give_item:
            click trigger:
                script:
                - chat "Questy McQuestface sent you, didn't he?"
                - narrate "<&7>[<element[<&b>Yes, give me his item back now!].click_chat[yes].on_hover[Click here to advance quest]> or <element[<&b>No I don't know what you're talking about].click_chat[no].on_hover[Don't click this]><&7>]"
                - zap give_item
        give_item:
            click trigger:
                script:
                - narrate "<&7>[<element[<&b>Yes, give me his item back now!].click_chat[yes].on_hover[Click here to advance quest]> or <element[<&b>No I don't know what you're talking about].click_chat[no].on_hover[Don't click this]><&7>]"
            chat trigger:
                1:
                    trigger: /Yes/ I can take it back
                    script:
                    - chat "Oh dang okay fine take it i didn't even want it anyway"
                    - give my_item_quest_item
                    - narrate "<&7>[Return the <&b><bold>Priceless Family Heirloom<&7> to Questy McQuestface]"
                    - zap please_return_it 1h
                2:
                    trigger: /No/ I don't know what you're talking about
                    script:
                    - chat "... oh okay go away then"
                    - zap can_give_item
        please_return_it:
            click trigger:
                script:
                - chat "Well?! You got your heirloom! Go away!"
```

Квест на убийство мобов (Частично)
----------------------------------

### Старая видеоверсия

Доступен [старый видеоурок](https://one.denizenscript.com/denizen/vids/Putting%20It%20Together:%20A%20Kill%20Quest), но часть синтаксиса в нём устарела — см. [Изменения со времён видеоуроков](/guides/troubleshooting/updates-since-videos).

### Пример скрипта

Рабочий пример NPC-квеста на убийство 5 зомби. Предполагается современный `plugins/Denizen/config.yml` (`Interact -> Queue speed: instant`). Назначается NPC командой `/npc assign --set npc_killquest` или `/ex assignment set npc_killquest`. Удобнее читать в [редакторе скриптов](/guides/first-steps/script-editor).

```dscript_green
npc_killquest:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - npc_killquest_interact

cchat:
    type: format
    format: <&b><npc.name> <&f>to you<&co> <&2><[text]>

instruction_format:
    type: format
    format: <&7><&o>[<[text]><&7><&o>]

npc_killquest_interact:
    type: interact
    steps:
        waiting*:
            click trigger:
                script:
                - if <player.has_flag[npc_engaged]>:
                    - stop
                - if <player.has_flag[kill_zombie_quest_cooldown]>:
                    - narrate format:instruction_format "You can repeat this quest in <player.flag_expiration[kill_zombie_quest_cooldown].from_now.formatted>."
                    - stop
                - flag player npc_engaged expire:1m
                - narrate format:cchat "Hello there. Would you care for a special prize?"
                - wait 5t
                - narrate format:cchat "If so, you can kill 5 zombies for me."
                - wait 5t
                - narrate format:cchat "Will you accept this request?"
                - wait 5t
                - narrate format:instruction_format "Type <&b><&o><element[Yes].click_chat[yes]><&7><&o> or <&b><&o><element[No].click_chat[no]>"
                - zap accept_question 5m
                - flag player npc_engaged:!
        accept_question:
            chat trigger:
                1:
                    trigger: "/Yes/ I accept the quest"
                    script:
                    - if <player.has_flag[npc_engaged]>:
                        - stop
                    - flag player npc_engaged expire:1m
                    - narrate format:cchat "Okay great!"
                    - wait 5t
                    - narrate format:instruction_format "Kill 5 zombies!"
                    - flag player kill_zombie_quest_count:0
                    - zap finish_quest
                    - flag player npc_engaged:!
                2:
                    trigger: "/No/ I don't"
                    script:
                    - if <player.has_flag[npc_engaged]>:
                        - stop
                    - random:
                        - narrate format:cchat "Okay screw off!"
                        - narrate format:cchat "Okay then."
                        - narrate format:cchat "Screw you then!"
                    - zap *
        finish_quest:
            click trigger:
                script:
                - if <player.has_flag[kill_zombie_quest_complete]>:
                    - narrate format:cchat "Great work! Here's your reward!"
                    - give diamond
                    - flag player kill_zombie_quest_complete:!
                    - flag player kill_zombie_quest_cooldown expire:24h
                    - zap *
                - else:
                    - random:
                        - narrate format:cchat "You killed those zombies yet?"
                        - narrate format:cchat "I'm still waiting on the zombies."
                        - narrate format:cchat "Are you gonna kill those zombies or what?"

killquest_zombie_world:
    type: world
    events:
        after player kills zombie flagged:kill_zombie_quest_count:
        - flag player kill_zombie_quest_count:++
        - if <player.flag[kill_zombie_quest_count]> == 5:
            - narrate format:instruction_format "Zombie Quest Complete: Return to the NPC"
            - flag player kill_zombie_quest_count:!
            - flag player kill_zombie_quest_complete
```

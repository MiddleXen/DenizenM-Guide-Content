Триггеры чата (Частично)
------------------------

**Раздел в разработке:** подробное описание chat-триггеров и регулярных выражений. Не забывайте включать `trigger name:chat state:true` в `on assignment`.

### Пример скрипта

```dscript_green
my_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:chat state:true
    interact scripts:
    - my_interact

my_interact:
    type: interact
    steps:
        1:
            chat trigger:
                1:
                    trigger: /Hello/ friendly NPC!
                    script:
                    - chat "Hello, <player.name>!"
                2:
                    trigger: /Goodbye/ friendly NPC!
                    script:
                    - chat "Farewell, <player.name>!"
```

Назначить скрипт выбранному NPC: `/ex assignment set my_assignment`.

### Техническая документация

- [Документация по триггерам чата](https://denizenm-meta.middlexen.dev/Docs/Languages/chat%20triggers)

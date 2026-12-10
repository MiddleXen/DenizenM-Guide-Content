Триггеры чата (Частично)
------------------------

**Раздел в разработке:** подробное описание chat-триггеров и регулярных выражений. Не забывайте включать `trigger name:chat state:true` в `on assignment`.

### Временная ссылка

Пока страница не дописана, можно посмотреть [старый видеоурок](https://one.denizenscript.com/denizen/vids/Your%20First%20Interact%20Script%20And%20Chat%20Trigger).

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

- [Документация по триггерам чата](https://meta.denizenscript.com/Docs/Languages/chat%20triggers)

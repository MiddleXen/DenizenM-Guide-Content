Триггеры приближения (Частично)
-------------------------------

**Раздел в разработке:** подробное описание proximity-триггеров (`entry`, `exit`, `move`). Не забывайте включать `trigger name:proximity state:true` в `on assignment`.

### Пример скрипта

```dscript_green
my_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:proximity state:true radius:10
    interact scripts:
    - my_interact

my_interact:
    type: interact
    steps:
        1:
            proximity trigger:
                entry:
                    script:
                    - chat "Hello, <player.name>!"
                exit:
                    script:
                    - chat "Farewell, <player.name>!"
                move:
                    script:
                    - ratelimit <player> 10s
                    - chat "Still hanging around, <player.name>?"
```

Назначить скрипт выбранному NPC: `/ex assignment set script:my_assignment`.

### Техническая документация

- [Документация по триггерам приближения](https://denizenm-meta.middlexen.dev/Docs/Languages/proximity%20triggers)

Interact-скрипты (Частично)
---------------------------

**Раздел в разработке:** подробное руководство по interact-скриптам, 4 базовым триггерам, шагам (`steps`) и команде `zap`.

### Пример скрипта

```dscript_green
my_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - my_interact

my_interact:
    type: interact
    steps:
        1:
            click trigger:
                script:
                - chat "Hello, <player.name>!"
                - zap 2
        2:
            click trigger:
                script:
                - chat "Hello part 2, <player.name>!"
                - zap *
```

Назначить скрипт выбранному NPC: `/ex assignment set script:my_assignment`.

### Техническая документация

- [Контейнеры Interact-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/interact%20script%20containers)
- [Команда trigger](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)
- [Триггеры Interact-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/Interact%20Script%20Triggers)

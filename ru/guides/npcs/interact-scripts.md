Interact-скрипты (Частично)
---------------------------

**Раздел в разработке:** подробное руководство по interact-скриптам, 4 базовым триггерам, шагам (`steps`) и команде `zap`.

### Временная ссылка

Пока страница не дописана, можно посмотреть [старый видеоурок](https://one.denizenscript.com/denizen/vids/Your%20First%20Interact%20Script%20And%20Chat%20Trigger).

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

- [Контейнеры Interact-скриптов](https://meta.denizenscript.com/Docs/Languages/interact%20script%20containers)
- [Команда trigger](https://meta.denizenscript.com/Docs/Commands/trigger)
- [Триггеры Interact-скриптов](https://meta.denizenscript.com/Docs/Languages/Interact%20Script%20Triggers)

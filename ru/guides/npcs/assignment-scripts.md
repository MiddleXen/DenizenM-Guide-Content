Assignment-скрипты (Частично)
-----------------------------

**Раздел в разработке:** подробное руководство по assignment-скриптам и действию `on assignment`.

### Пример скрипта

```dscript_green
my_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        on click:
        - chat "Hello <player.name>!"
```

Назначить скрипт выбранному NPC: `/ex assignment set script:my_assignment`.

### Техническая документация

- [Контейнеры Assignment-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/assignment%20script%20containers)
- [Действие On Assignment](https://denizenm-meta.middlexen.dev/Docs/Actions/assignment)
- [Список всех действий NPC](https://denizenm-meta.middlexen.dev/Docs/Actions)

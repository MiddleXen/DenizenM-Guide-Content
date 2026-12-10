Assignment-скрипты (Частично)
-----------------------------

**Раздел в разработке:** подробное руководство по assignment-скриптам и действию `on assignment`.

### Временная ссылка

Пока страница не дописана, можно посмотреть [старый видеоурок](https://one.denizenscript.com/denizen/vids/NPCs%20And%20You:%20Your%20First%20Assignment%20Script).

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

- [Контейнеры Assignment-скриптов](https://meta.denizenscript.com/Docs/Languages/assignment%20script%20containers)
- [Действие On Assignment](https://meta.denizenscript.com/Docs/Actions/assignment)
- [Список всех действий NPC](https://meta.denizenscript.com/Docs/Actions)

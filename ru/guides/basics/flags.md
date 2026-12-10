Долгосрочная память: Флаги (Flags)
----------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

На [предыдущей странице](/guides/basics/definitions) вы изучили определения (краткосрочную память). Теперь разберём **флаги**.

### Что такое флаги?

Флаги — это долгосрочная память, которая сохраняется даже после перезапуска сервера и привязывается к конкретному объекту (серверу, игроку, NPC, блоку и т.д.).

Команда `flag` всегда использует синтаксис Data Actions через двоеточие: `- flag <объект> my_flag:my_value`.

### Базовое использование

Попробуем через [команду /ex](/guides/first-steps/ex-command):

1. `/ex flag server greetable:World`
2. `/ex narrate "Hello, <server.flag[greetable]>!"`

![](images/hello_greetable.png)

### Привязка флагов к объектам

Флаги на `server` — глобальные. Чаще всего флаги вешают на конкретного игрока: у каждого игрока будет своё независимое значение.

1. `/ex flag <player> status:learning`
2. `/ex narrate "<player.name> is <player.flag[status]> Denizen!"`

![](images/learning_denizen_flag.png)

### Практический пример: счётчик добытой руды

```dscript_green
ore_counter:
    type: world
    events:
        after player breaks iron_ore:
        - flag player ores_broken:++
        - narrate "You have broken <player.flag[ores_broken]> iron ore so far! Keep it up!"
```

![](images/ore_counter.gif)

Удалить флаг можно действием `!`: `/ex flag player ores_broken:!`.

### Проверка наличия флага (`has_flag`)

Тег `<player.has_flag[имя]>` возвращает `true` или `false`. Удобно для переключателей (когда важен сам факт наличия флага):

```dscript_blue
toggler_task:
    type: task
    script:
    - if <player.has_flag[my_first_toggle]>:
        - flag player my_first_toggle:!
        - narrate "Disabled your toggle."
    - else:
        - flag player my_first_toggle
        - narrate "Enabled your toggle."
```

В сочетании с [командами игроков](/guides/basics/player-commands) так легко делать режимы вроде `/fly` или включения/отключения эффектов.

### Флаги в событиях (`flagged:`)

Флаги глубоко встроены в Denizen. Например, переключатель `flagged:` запускает событие только для игроков с указанным флагом:

```dscript_green
optional_ore_counter:
    type: world
    events:
        after player breaks iron_ore flagged:ore_quest:
        - flag player ores_broken:++
        - narrate "You have broken <player.flag[ores_broken]> iron ore so far! Keep it up!"
```

Есть также `server_flagged:`, `location_flagged:`, тег `<server.online_players_flagged[flag_name]>` и многие другие.

### Время жизни флагов

Флаги сохраняются между рестартами и исчезают только в 4 случаях:
- Явное удаление через `:!`.
- Истечение срока действия (`expire:`).
- Исчезновение объекта (например, смерть моба).
- Удаление файлов сохранения или краш диска.

### Срок действия флагов (кулдауны)

Флаги с `expire:` идеально подходят для длинных кулдаунов (например, ежедневная награда):

```dscript_blue
once_a_day:
    type: task
    script:
    - if <player.has_flag[my_script_cooldown]>:
        - narrate "You can only get this reward once per day. You must wait <player.flag_expiration[my_script_cooldown].from_now.formatted>."
        - stop
    - flag player my_script_cooldown expire:1d
    - narrate "Here's your daily reward!"
    - give diamond
```

Эту логику легко [привязать к NPC](/guides/npcs/assignment-scripts) для выдачи наград по клику.

![](images/once_a_day.gif)

- `expire:1d` принимает `DurationTag` (`1d`, `5h`, `30m` и т.д.).
- `<player.flag_expiration[имя].from_now.formatted>` красиво выводит оставшееся время до сброса.
- События «флаг истёк» не существует — срок проверяется по запросу (подробнее в [документации системы флагов](https://denizenm-meta.middlexen.dev/Docs/Languages/flag%20system)).
- Для коротких кулдаунов (секунды/минуты без сообщения об остатке) проще использовать `- ratelimit <player> 1h`.

### На какие объекты можно вешать флаги?

- `server` — глобальные флаги.
- `PlayerTag` — игроки (даже офлайн).
- `NPCTag` — NPC Citizens.
- `EntityTag` — сущности (пока чанк загружен).
- `LocationTag` — блоки в мире (для чтения тега чанк должен быть загружен, при необходимости используйте `chunkload`).
- `ChunkTag`, `WorldTag`.
- Предметы — см. [Кастомные предметы](/guides/basics/custom-items).
- Отмеченные (noted) области и инвентари — см. [Notables](/guides/advanced/notables).

### Имена флагов

Используйте простые имена из букв, цифр и подчёркиваний `_`.

#### Подкарты (Maps и Sub-maps)

Точка `.` в имени флага автоматически создаёт вложенные карты (`MapTag`): `- flag server myroot.mysubmap.mykey:myvalue`. Подробнее — в разделе [Подкарты](/guides/advanced/submapping).

#### Зарезервированные имена

Не начинайте имена флагов с двойного подчёркивания `__` — такие имена зарезервированы для внутренних нужд Denizen (`__interact_step`, `__interact_cooldown`).

### Другие хранилища

Для особых задач интеграции с внешними данными в Denizen также есть [команда YAML](https://denizenm-meta.middlexen.dev/Docs/Commands/yaml) и [команда SQL](https://denizenm-meta.middlexen.dev/Docs/Commands/sql).

### Техническая документация

- [Система флагов](https://denizenm-meta.middlexen.dev/Docs/Languages/flag%20system)
- [Документация команды flag](https://denizenm-meta.middlexen.dev/Docs/Commands/flag)
- [FlaggableObject.flag](https://denizenm-meta.middlexen.dev/Docs/Tags/flaggableobject.flag)
- [FlaggableObject.has_flag](https://denizenm-meta.middlexen.dev/Docs/Tags/flaggableobject.has_flag)
- [FlaggableObject.list_flags](https://denizenm-meta.middlexen.dev/Docs/Tags/flaggableobject.list_flags)
- [FlaggableObject.flag_expiration](https://denizenm-meta.middlexen.dev/Docs/Tags/flaggableobject.flag_expiration)
- [FlaggableObject.flag_map](https://denizenm-meta.middlexen.dev/Docs/Tags/flaggableobject.flag_map)
- [Команда chunkload](https://denizenm-meta.middlexen.dev/Docs/Commands/chunkload)
- [Команда ratelimit](https://denizenm-meta.middlexen.dev/Docs/Commands/ratelimit)
- [DurationTag](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DurationTag)

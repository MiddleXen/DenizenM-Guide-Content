Кто я такой: assignment-скрипты
-------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что понадобится

Самих NPC добавляет плагин [Citizens](https://ci.citizensnpcs.co/job/Citizens2/), а Denizen оживляет их. Поэтому для этого раздела на сервере должны стоять оба. Citizens обновляют под каждую версию Minecraft, так что берите сборку, которая поддерживает вашу.

Создайте в игре первого NPC:

```
/npc create Greeter
```

Он появится там, где вы стоите, и сразу станет *выбранным*. Все команды `/npc` работают с выбранным NPC. Чтобы выбрать другого, посмотрите на него и введите `/npc select`.

Пока это просто статуя. Дадим ей характер.

### Первый скрипт

Поведение NPC описывает скрипт типа `assignment`. Само слово значит «назначение»: вы пишете скрипт и назначаете его NPC.

```dscript_green
greeter_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        on click:
        - chat "Hello, <player.name>!"
```

Загрузите скрипт через `/ex reload` и назначьте его выбранному NPC:

```
/npc assignment --set greeter_assignment
```

Теперь нажмите на NPC правой кнопкой мыши:

![](images/greeter_click.png)

То же назначение можно сделать и командой Denizen: `/ex assignment set script:greeter_assignment`. Это пригодится, когда NPC создаёт сам скрипт.

### Как он устроен

В ключе `actions` перечислены *действия* — события из жизни самого NPC. Они похожи на события в [world-скриптах](/guides/first-steps/world-script), но есть важная разница. World-скрипт слушает весь сервер, и в нём пришлось бы проверять, по какому NPC кликнули. Действия срабатывают только для тех NPC, которым назначен этот скрипт.

**`on assignment`** выполняется один раз, в момент назначения. Здесь NPC настраивают: включают триггеры, меняют внешний вид, дают предмет в руку.

**`on click`** выполняется при каждом нажатии правой кнопкой. В этот момент привязаны и игрок, и NPC, поэтому работают и `<player>`, и `<npc>`.

Команда `chat` говорит от имени NPC. От `narrate` она отличается тем, что сообщение подписано именем NPC, а игроки рядом могут его услышать.

#### Команда `trigger`

*Триггер* — это способ, которым игрок обращается к NPC. Их четыре:

| Триггер | Когда срабатывает | Без настройки |
|---|---|---|
| `click` | Правый клик по NPC | Включён |
| `chat` | Игрок пишет в чат рядом с NPC | Включён |
| `damage` | Левый клик по NPC | Выключен |
| `proximity` | Игрок подходит или уходит | Выключен |

Последний столбец задаётся в [конфиге](/guides/background/config), и на чужом сервере он может быть другим. Поэтому нужные триггеры всегда включайте в `on assignment` сами, даже `click`.

Узнать, что включено у выбранного NPC, можно командой `/npc trigger`.

У триггеров есть короткая пауза между срабатываниями, у `click` — две секунды. Если кликать быстрее, лишние клики пропадут. Паузу можно поменять: `- trigger name:click state:true cooldown:5s`.

### Другие действия

Действий много, вот несколько полезных:

- `on spawn` — NPC появился в мире;
- `on damaged` — NPC получил урон, от игрока или от моба;
- `on death` — NPC убили;
- `on enter proximity` и `on exit proximity` — игрок подошёл или ушёл, для них нужен включённый триггер `proximity`.

Полный список — [в документации](https://denizenm-meta.middlexen.dev/Docs/Actions).

### Один скрипт на много NPC

Если на сервере десять продавцов, десять скриптов не нужны. Назначьте всем один, а различия храните во [флагах](/guides/basics/flags) самих NPC:

```dscript_green
shopkeeper_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        on click:
        - chat "Welcome to the <npc.flag[shop_name].if_null[shop]>!"
```

Выберите NPC и поставьте ему флаг: `/ex flag <npc> shop_name:bakery`. Этот продавец скажет «Welcome to the bakery!», а те, у кого флага нет, — «Welcome to the shop!».

### Поменяли скрипт — что дальше

Обычные правки подхватываются после `/ex reload`, назначать скрипт заново не нужно. Исключение — `on assignment`. Он уже выполнился один раз и сам не повторится. Если вы добавили в него, например, новый триггер, назначьте скрипт ещё раз той же командой `/npc assignment --set`.

### Когда этого мало

Действие `on click` каждый раз делает одно и то же. Для приветствия этого хватает, а для разговора — нет: NPC должен помнить, о чём вы уже говорили. Для этого есть [interact-скрипты](/guides/npcs/interact-scripts), о них следующая страница.

### Техническая документация

- [Assignment-скрипты](https://denizenm-meta.middlexen.dev/Docs/Languages/assignment%20script%20containers)
- [Все действия](https://denizenm-meta.middlexen.dev/Docs/Actions)
- [Команда trigger](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)
- [Команда assignment](https://denizenm-meta.middlexen.dev/Docs/Commands/assignment)

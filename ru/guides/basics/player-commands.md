Команды игроков (Command-скрипты)
---------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое команды игроков?

Команда игрока — это то, что игрок пишет в чат со слэшем, чтобы что-то сделать. Команды бывают самые разные: от развлечений до инструментов модерации, и в Minecraft они повсюду. Denizen позволяет делать свои собственные команды.

На этой странице мы шаг за шагом соберём команду `/warp` — она позволяет создавать точки, к которым потом могут телепортироваться другие игроки. На её примере вы увидите, как вообще устроены свои команды и о чём стоит подумать, когда их пишешь.

### Базовая структура

У любой своей команды в Denizen одинаковая основа. Она похожа на task-скрипты, которые вы уже видели, только обязательных ключей побольше:

```dscript_blue
ScriptContainerName:
    type: command
    name: [commandName]
    description: [a short description of your command]
    usage: [a description of the usage]
    permission: [permission key]
    script:
    - (commands here)
```

В [редакторе](/guides/first-steps/script-editor) это не нужно набирать руками: начните писать `command` в начале строки и выберите подсказку «Denizen command container». Расширение вставит заготовку. Строки `permission` в ней нет, её допишите сами, а ещё там будет `debug: false` — пока учитесь, его лучше убрать, чтобы видеть отладку.

Что значат ключи:

- `type: command` — это скрипт команды.
- `name` — название команды, то есть то, что игрок напишет в чат <span class="parens">(без слэша `/`)</span>.
- `description` и `usage` — описание и подсказка, как пользоваться. Их показывает стандартная команда `/help`.
- `permission` — право, без которого команду использовать нельзя. Название можно придумать любое. На тестовом сервере вы, скорее всего, оператор, так что права вас пока не остановят.

Начнём с заполнения обязательных ключей:

```dscript_green
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp
    permission: dscript.warp
    script:
    - narrate "<&[base]>This is where my command will go!"
```

Загрузите скрипт и напишите в игре `/warp`. В чате появится `This is where my command will go!`. До настоящих варпов пока далеко, но команда уже работает — она что-то делает.

![](images/warp_command_example_1.png)

### Аргументы команды

Команда редко состоит из одного названия. Чаще ей нужны подробности от игрока. Наша команда должна и создавать точки, и переносить к ним. Например, `/warp create spawn` должна создать точку с названием `spawn`. Здесь `create` и `spawn` — это *аргументы* команды.

Как и в событиях, у command-скрипта есть теги `context`, в которых лежит информация о том, как игрок вызвал команду. Главный из них — `<context.args>`: список всех аргументов, которые написал игрок.

Научим команду создавать точки и переносить к ним:

```dscript_yellow
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp create|goto [warp-name]
    permission: dscript.warp
    script:
    - choose <context.args.first>:
        - case create:
            - define name <context.args.get[2]>
            - flag server warps.<[name]>:<player.location>
            - narrate "<&[base]>Created warp <&[emphasis]><[name]><&[base]>!"
        - case goto:
            - define name <context.args.get[2]>
            - teleport <player> <server.flag[warps.<[name]>]>
            - narrate "<&[base]>Warped to <&[emphasis]><[name]><&[base]>!"
```

Попробуйте: напишите `/warp create test`, отойдите подальше и напишите `/warp goto test`. Вы окажетесь там, где создали точку.

Что здесь происходит:

- `choose` смотрит на первый аргумент и выбирает подходящий `case`. Это как цепочка `if`/`else if`, только удобнее, когда сравниваешь одно значение с несколькими вариантами.
- Если первый аргумент `create`, скрипт ставит на сервер флаг с именем из второго аргумента и запоминает в нём, где стоит игрок. Точки хранятся во флагах сервера, поэтому переживут перезапуск.
- Если первый аргумент `goto`, скрипт телепортирует игрока в место, записанное во флаге с этим именем.

Если игрок напишет команду хоть немного не так, как мы ожидаем, скрипт сломается. Как с этим быть, разберём ниже.

Заметьте, что `usage` тоже поменялся. На работу скрипта он не влияет, но подсказку лучше держать в актуальном виде.

А ещё в `narrate` используются разные цвета: `<&[base]>` для обычного текста и `<&[emphasis]>` для выделения. Это стандартные цвета, которые настраиваются в `config.yml` Denizen. Такие мелочи делают команды заметно приятнее для игроков: важное сразу бросается в глаза.

#### Игрок в аргументе

Многие команды умеют что-то делать с *другим* игроком, и тогда в команду нужно передать его ник. Например, мы можем захотеть отправлять на точку не только себя, но и кого-то ещё.

Пусть команда выглядит так: `/warp player (ник) (точка)`. Тогда скрипт получится таким:

```dscript_yellow
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp create [warp-name] | goto [warp-name] | player [player] [warp-name]
    permission: dscript.warp
    script:
    - choose <context.args.first>:
        - case create:
            - define name <context.args.get[2]>
            - flag server warps.<[name]>:<player.location>
            - narrate "<&[base]>Created warp <&[emphasis]><[name]><&[base]>!"
        - case goto:
            - define name <context.args.get[2]>
            - teleport <player> <server.flag[warps.<[name]>]>
            - narrate "<&[base]>Warped to <&[emphasis]><[name]><&[base]>!"
        - case player:
            - define playerName <context.args.get[2]>
            - define destination <context.args.get[3]>
            - define playerToWarp <server.match_player[<[playerName]>]>
            - teleport <[playerToWarp]> <server.flag[warps.<[destination]>]>
            - narrate "<&[base]>Warped <&[emphasis]><[playerToWarp].name> <&[base]>to <&[emphasis]><[destination]><&[base]>!"
```

Проверьте на ком-нибудь другом на сервере. Если вы на локальном сервере один, напишите свой собственный ник.

Заметьте: ник из аргумента не передаётся в `teleport` напрямую. Сначала тег `<server.match_player[...]>` находит по нику самого игрока. Это важный шаг. Для некоторых вещей, например материалов, Denizen сам поймёт, что имеется в виду, если написать просто название. С игроками так не работает. К тому же `match_player` понимает неполные ники: если на сервере есть `bobby`, то `<server.match_player[bob]>` найдёт его <span class="parens">(если, конечно, на сервере нет игрока с ником ровно `bob`)</span>.

![](images/warp_command_example_2.png)

### Автодополнение

Команду можно сделать удобнее, добавив автодополнение — подсказки, которые Minecraft показывает, когда игрок нажимает Tab. Для этого есть ключ `tab completions`:

```dscript_blue
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp create [warp-name] | goto [warp-name] | player [player] [warp-name]
    permission: dscript.warp
    tab completions:
        1: create|goto|player
        2: <context.args.first.equals[goto].if_true[<server.flag[warps].keys>].if_false[]>
        3: <context.args.first.equals[player].if_true[<server.flag[warps].keys>].if_false[]>
    script:
    #...здесь ничего не меняется
```

Попробуйте набрать команду и посмотрите, как появляются подсказки.

Числа `1`, `2`, `3` — это номер аргумента. Пока игрок набирает первый аргумент, ему предлагаются `create`, `goto` и `player`, и подходящий вариант подсвечивается. Когда он набирает второй аргумент, скрипт смотрит на первый: если там `goto`, подсказками становятся названия всех точек из флага `warps`, иначе подсказок нет. С третьим аргументом то же самое, только для `player`.

![](images/warp_command_tabcomplete.png)

Помните: автодополнение только подсказывает. Работы за скрипт оно не делает, и обрабатывать аргументы всё равно нужно самому. Игрок может и не воспользоваться подсказкой, а написать что угодно.

Вы, наверное, заметили, что если добавить подсказки ников для `player`, строка для второго аргумента станет совсем длинной. Когда упираешься в такое, это первый знак, что команда становится слишком сложной и её стоит разделить на несколько. Например, отдельно `/createwarp [название]` и отдельно `/warpto [название] (игрок)`.

### Не доверяйте игроку

Скрипт в таком виде работает, если все пользуются им правильно. Но никто этого не гарантирует. Отсюда важное правило: *никогда не доверяйте игроку*. Не рассчитывайте, что игрок будет делать то, чего вы от него хотите или ждёте.

Кто-то попытается схитрить или сломать систему, а кто-то просто ошибётся. Люди неидеальны, и команда должна быть к этому готова.

Даже с нашей простой командой многое может пойти не так:

- Что, если игрок попытается перейти на несуществующую точку?
- Что, если он создаст точку, которая уже есть?
- Что, если он забудет написать аргументы?
- Что, если напишет лишние?
- Что, если напишет что-то непонятное вместо `create` или `goto`?
- Что, если указанного игрока нет на сервере?
- Что, если в названии точки есть символы, которые ломают имя флага, — точка `.` или что-то ещё?

![](images/warp_command_errors.png)

Что-то из этого почти безобидно <span class="parens">(лишние аргументы)</span>, что-то вызовет ошибки в скрипте <span class="parens">(несуществующая точка)</span>, а что-то испортит данные <span class="parens">(новая точка затрёт старую с тем же названием)</span>. Поэтому все такие ошибки игрока нужно ловить, чтобы всё работало гладко для всех.

Вот наш скрипт со всеми проверками:

```dscript_green
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp create [warp-name] | goto [warp-name] | player [player] [warp-name]
    permission: dscript.warp
    tab completions:
        1: create|goto|player
        2: <context.args.first.equals[goto].if_true[<server.flag[warps].keys.parse[unescaped].if_null[]>].if_false[]>
        3: <context.args.first.equals[player].if_true[<server.flag[warps].keys.parse[unescaped].if_null[]>].if_false[]>
    script:
    # Команду вызвали без аргументов — игрок, скорее всего, не знает, что писать.
    # Подскажем ему.
    - if <context.args.is_empty>:
        - narrate "<&[error]>/warp create [warp-name]"
        - narrate "<&[error]>/warp goto [warp-name]"
        - narrate "<&[error]>/warp player [player] [warp-name]"
        - stop
    - choose <context.args.first>:
        - case create:
            # Проверяем, сколько аргументов написано
            - if <context.args.size> < 2:
                - narrate "<&[error]>You need to give the warp a name!"
                - stop
            - else if <context.args.size> > 2:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define name <context.args.get[2]>
            # Не даём затереть существующую точку.
            # ".escaped" не даёт странным символам в названии сломать имя флага
            - if <server.has_flag[warps.<[name].escaped>]>:
                - narrate "<&[error]>A warp already exists with the name of <&[emphasis]><[name]><&[error]>!"
                - stop
            # Значит, понадобится ещё и '/warp delete [название]'
            - flag server warps.<[name].escaped>:<player.location>
            - narrate "<&[base]>Created warp <&[emphasis]><[name]><&[base]>!"
        - case goto:
            - if <context.args.size> < 2:
                - narrate "<&[error]>You need to specify where to warp to!"
                - stop
            - else if <context.args.size> > 2:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define name <context.args.get[2]>
            # Проверяем, что такая точка есть
            - if !<server.has_flag[warps.<[name].escaped>]>:
                - narrate "<&[error]>No warp by <&[emphasis]><[name]> <&[error]>exists!"
                - stop
            - teleport <player> <server.flag[warps.<[name].escaped>]>
            - narrate "<&[base]>Warped to <&[emphasis]><[name]><&[base]>!"
        - case player:
            - if <context.args.size> < 3:
                - narrate "<&[error]>You need to specify a player and where to warp to!"
                - stop
            - else if <context.args.size> > 3:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define playerName <context.args.get[2]>
            - define destination <context.args.get[3]>
            # Запасное значение ловит ник, которого нет на сервере
            - define playerToWarp <server.match_player[<[playerName]>].if_null[null]>
            - if <[playerToWarp]> == null:
                - narrate "<&[error]>Can't find player by name '<&[emphasis]><[playerName]><&[error]>'!"
                - stop
            - if !<server.has_flag[warps.<[destination].escaped>]>:
                - narrate "<&[error]>No warp by <&[emphasis]><[destination]> <&[error]>exists!"
                - stop
            - teleport <[playerToWarp]> <server.flag[warps.<[destination].escaped>]>
            - narrate "<&[base]>Warped <&[emphasis]><[playerToWarp].name> <&[base]>to <&[emphasis]><[destination]><&[base]>!"
        # Первый аргумент не подошёл ни под один case — коротко объясняем игроку
        - default:
            - narrate "<&[error]>Unknown argument '<&[emphasis]><context.args.first><&[error]>'!"
```

Попробуйте теперь специально написать команду неправильно — она вас остановит и объяснит, что не так.

Какие защиты здесь добавлены:

- Проверяется число аргументов: игрок действительно написал всё, что нужно, и ничего лишнего.
- Проверяется, есть ли у сервера флаг с такой точкой, чтобы не было путаницы и затирания.
- При любой проблеме скрипт останавливается и говорит игроку, в чём дело.
- В автодополнении стоит `.if_null[]`: пока точек нет совсем, флага `warps` не существует, и без запасного значения в консоль сыпались бы ошибки.
- У `match_player` тоже есть запасное значение — так скрипт узнаёт, что такого игрока нет.
- Название точки пропускается через `.escaped`, а в подсказках — обратно через `unescaped`. Так точка `.` в названии, например `my.home`, не превратится в разделитель вложенных флагов <span class="parens">(помните, точка в имени флага разделяет уровни)</span>.

Скрипт стал намного длиннее, но для команд и вообще для всего, что вводит игрок, это необходимо. Подробнее — в [Частых ошибках](/guides/troubleshooting/common-mistakes#не-доверяйте-игрокам).

![](images/warp_command_safe.png)

### Покажите ваши права

Кроме того, правильно ли игрок написал команду, нужно проверить, *можно* ли ему ею пользоваться. В самом Minecraft системы прав нет <span class="parens">(есть только оператор или не оператор)</span>, но есть множество плагинов прав, например LuckPerms. Если у вас уже есть сервер, такой плагин, скорее всего, на нём стоит.

Первый уровень — доступ к команде вообще. За него отвечает строка `permission: dscript.warp`, которая есть во всех примерах. Благодаря ей игрок, который не оператор и у которого нет права `dscript.warp`, команду использовать не сможет. Такое право стоит добавлять любой своей команде, даже если ей будут пользоваться все: тогда, если понадобится, доступ можно будет закрыть в плагине прав, не трогая скрипт.

Название права может быть любым: вы создаёте новое право и сами придумываете ему имя. Обычно пишут что-то вроде `dscript.[команда]` или `[проект].[команда]`. Главное, чтобы по названию было понятно, к чему оно относится.

![](images/warp_command_noperms.png)

Иногда одного доступа к команде мало. Например, пользоваться точками могут все, а создавать новые и переносить других игроков — нет. Тогда проверку права добавляют прямо в скрипт:

```dscript_green
warp_command:
    type: command
    name: warp
    description: Warps you to magical places.
    usage: /warp create [warp-name] | goto [warp-name] | player [player] [warp-name]
    permission: dscript.warp
    tab completions:
        1: create|goto|player
        2: <context.args.first.equals[goto].if_true[<server.flag[warps].keys.parse[unescaped].if_null[]>].if_false[]>
        3: <context.args.first.equals[player].if_true[<server.flag[warps].keys.parse[unescaped].if_null[]>].if_false[]>
    script:
    - if <context.args.is_empty>:
        - narrate "<&[error]>/warp create [warp-name]"
        - narrate "<&[error]>/warp goto [warp-name]"
        - narrate "<&[error]>/warp player [player] [warp-name]"
        - stop
    - choose <context.args.first>:
        - case create:
            #+ Для создания точек нужно отдельное право
            - if !<player.has_permission[dscript.warp.create]>:
                - narrate "<&[error]>You don't have permission to use this!"
                - stop
            - if <context.args.size> < 2:
                - narrate "<&[error]>You need to give the warp a name!"
                - stop
            - else if <context.args.size> > 2:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define name <context.args.get[2]>
            - if <server.has_flag[warps.<[name].escaped>]>:
                - narrate "<&[error]>A warp already exists with the name of <&[emphasis]><[name]><&[error]>!"
                - stop
            - flag server warps.<[name].escaped>:<player.location>
            - narrate "<&[base]>Created warp <&[emphasis]><[name]><&[base]>!"
        - case goto:
            - if <context.args.size> < 2:
                - narrate "<&[error]>You need to specify where to warp to!"
                - stop
            - else if <context.args.size> > 2:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define name <context.args.get[2]>
            - if !<server.has_flag[warps.<[name].escaped>]>:
                - narrate "<&[error]>No warp by <&[emphasis]><[name]> <&[error]>exists!"
                - stop
            - teleport <player> <server.flag[warps.<[name].escaped>]>
            - narrate "<&[base]>Warped to <&[emphasis]><[name]><&[base]>!"
        - case player:
            #+ Чтобы переносить других игроков, тоже нужно отдельное право
            - if !<player.has_permission[dscript.warp.other]>:
                - narrate "<&[error]>You don't have permission to use this!"
                - stop
            - if <context.args.size> < 3:
                - narrate "<&[error]>You need to specify a player and where to warp to!"
                - stop
            - else if <context.args.size> > 3:
                - narrate "<&[error]>You provided too many arguments!"
                - stop
            - define playerName <context.args.get[2]>
            - define destination <context.args.get[3]>
            - define playerToWarp <server.match_player[<[playerName]>].if_null[null]>
            - if <[playerToWarp]> == null:
                - narrate "<&[error]>Can't find player by name '<&[emphasis]><[playerName]><&[error]>'!"
                - stop
            - if !<server.has_flag[warps.<[destination].escaped>]>:
                - narrate "<&[error]>No warp by <&[emphasis]><[destination]> <&[error]>exists!"
                - stop
            - teleport <[playerToWarp]> <server.flag[warps.<[destination].escaped>]>
            - narrate "<&[base]>Warped <&[emphasis]><[playerToWarp].name> <&[base]>to <&[emphasis]><[destination]><&[base]>!"
        - default:
            - narrate "<&[error]>Unknown argument '<&[emphasis]><context.args.first><&[error]>'!"
```

Изменились две вещи: перед созданием точки и перед переносом другого игрока появилась проверка тегом `has_permission`. Проверьте на другом игроке или, если вы на локальном сервере один, снимите оператора с себя <span class="parens">(`deop` в консоли сервера)</span>.

Строки с `#+` — это обычные комментарии. Плюс после решётки ничего не меняет в работе скрипта, но редактор подсвечивает такие строки как заголовки, не так, как остальные комментарии. Удобно, чтобы выделить важное.

### Техническая документация

Новичкам эти ссылки сейчас не нужны, лучше идите дальше по руководству. Вернитесь к ним позже.

- [Command-скрипты](https://denizenm-meta.middlexen.dev/Docs/Languages/command%20script%20containers)
- [Тег match_player](https://denizenm-meta.middlexen.dev/Docs/Tags/server.match_player)
- [Тег match_offline_player](https://denizenm-meta.middlexen.dev/Docs/Tags/server.match_offline_player)

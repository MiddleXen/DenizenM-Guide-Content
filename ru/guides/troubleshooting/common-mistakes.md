Частые ошибки
-------------

Подборка самых распространённых ошибок новичков в Denizen и как делать правильно.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Отображаемый текст и реальные данные

Важно разделять *отображаемый текст* (для игрока) и *реальные данные* (для скрипта): из данных можно формировать текст, но никогда не извлекайте данные обратно из текста.

#### Лор предмета — это не данные

Не парсите `+15` из текста лора предмета. Храните данные в:
- флагах предмета (`<[item].flag[flagname]>`)
- ключах item-скрипта (`<[item].script.data_key[keyname]>`)
- стандартных атрибутах Minecraft

А уже на их основе формируйте лор для игрока.

#### Игроки — это не их ники

Ники могут меняться, поэтому не используйте `<player.name>` для хранения данных — только для вывода текста игрокам <span class="parens">(единственное исключение — команда `execute` для сторонних плагинов)</span>.

#### Система объектов

В Denizen игрок — это объект `PlayerTag`, а не просто строка с ником или UUID. Когда объект попадает в обычную строку, обратно в объект его нужно преобразовывать через `.as[player]` или `<server.match_player[...]>`.

### Не доверяйте игрокам

![](images/cheatingplayer.png)

Игроки могут ошибаться при вводе команд или пытаться найти уязвимости (например, перевести отрицательную сумму `-100`).

Небезопасный пример:

```dscript_red
pay_command:
    type: command
    name: pay
    usage: /pay [player] [amount]
    description: Pays the specified player.
    script:
    - money take quantity:<context.args.get[2]>
    - money give players:<server.match_player[<context.args.get[1]>]> quantity:<context.args.get[2]>
    - narrate "<blue>You paid <gold><server.match_player[<context.args.get[1]>].name> <green>$<context.args.get[2]>"
```

Безопасный вариант со всеми проверками:

```dscript_green
pay_command:
    type: command
    name: pay
    usage: /pay [player] [amount]
    description: Pays the specified player.
    permission: myscript.pay
    script:
    - if <context.args.size> < 2:
        - narrate "<red>/pay [player] [amount]"
        - stop
    - define target <server.match_player[<context.args.get[1]>].if_null[null]>
    - if <[target]> == null:
        - narrate "<red>Unknown player '<yellow><context.args.get[1]><red>'."
        - stop
    - define amount <context.args.get[2]>
    - if !<[amount].is_decimal>:
        - narrate "<red>Invalid amount input (not a number)."
        - stop
    - if <[amount]> <= 0:
        - narrate "<red>Amount must be more than zero."
        - stop
    - if <player.money> < <[amount]>:
        - narrate "<red>You do not have <green>$<[amount]><red>."
        - stop
    - money take quantity:<[amount]>
    - money give players:<[target]> quantity:<[amount]>
    - narrate "<blue>You paid <gold><[target].name> <green>$<[amount]>"
```

### Не сравнивайте сырые объекты

```dscript_red
- if <player.item_in_hand> == i@diamond_sword:
    - narrate "You have a diamond sword!"
```

![](images/bigfancysword.png)

Как только меч чуть потеряет прочность, получит зачарование или имя, его внутреннее представление изменится (`i@diamond_sword[durability=1]`) и сравнение сломается.

Вместо этого используйте `matches`:

```dscript_blue
- if <player.item_in_hand> matches diamond_sword:
    - narrate "You have a diamond sword!"
```

или сравнивайте конкретное текстовое свойство (`.material.name`, `.name`, `.note_name`):

```dscript_blue
- if <player.item_in_hand.material.name> == diamond_sword:
    - narrate "You have a diamond sword!"
```

Прямое сравнение через `==` безопасно только для двух живых тегов уникальных объектов, например `- if <[target]> == <player>:` в [примере `/pay`](#не-доверяйте-игрокам).

### Не злоупотребляйте fallback-значениями

![](images/somanyerrors.png)

Fallback вроде `.if_null[...]` нужен только там, где пустой результат действительно ожидаем (например, ввод игрока в `server.match_player` или стартовое значение флага `<player.flag[coins].if_null[0]>`). Если вешать `.if_null[...]` на каждый тег подряд (вроде `<player.name>`), вы просто скроете реальные ошибки в скрипте.

### Кавычки ставятся вокруг всего аргумента

В Denizen аргументы разделяются пробелами, поэтому кавычки всегда оборачивают **весь** аргумент с пробелом (`- flag player "my_flag:my value"`), а не его часть (`my_flag:"my value"` — ошибка!). Также не берите в кавычки имена команд и ключи:

```dscript_red
"This is wrong":
    "type": "task"
    "script":
    - "flag" player flag:value
```

```dscript_blue
This is right:
    type: task
    script:
    - flag player flag:value
```

### Смотрите в консоль отладки

![](images/debugconsole.png)

Всегда держите консоль открытой при разработке скриптов — сообщения об ошибках и debug-лог сразу покажут точную причину проблемы.

### Аккуратно отключайте debug

Никогда не выключайте глобальный debug. Когда конкретный скрипт полностью готов и проверен, добавьте в него `debug: false` (ошибки при этом всё равно будут выводиться):

```dscript_blue
No debug script:
    type: task
    debug: false
    script:
    - define a b
    - (commands here)
```

### Не тестируйте на боевом сервере

Всегда пишите и проверяйте скрипты на [локальном тестовом сервере](/guides/first-steps/local-test-server), а на рабочий переносите уже проверенный вариант.

### Не пишите `== true` и `== false`

В `if` и `while` логический тег работает сам по себе: вместо `- if <tag> == true:` пишите `- if <tag>:`, а вместо `== false` — `- if !<tag>:`.

### Обычный текст — не тег

В [синтаксисе команд в документации](https://meta.denizenscript.com/Docs/Languages/command%20syntax) запись `[<#>]` означает «подставьте число» — сами скобки `<>` писать не нужно (`- heal 3`, а не `- heal <3>`). Если нужно применить тег к обычному числу или строке, используйте `<element[3].div[5]>`.

### Команда `adjust` не подходит для предметов и блоков

Из-за разницы между [уникальными и общими объектами](https://meta.denizenscript.com/Docs/Languages/Unique%20Objects%20vs%20Generic%20Objects) команда `adjust` не меняет предмет в слоте или блок в мире:
- для предметов в инвентаре используйте `inventory adjust slot:5 ...` или `.with[...]`
- для блоков в мире используйте `adjustblock <[location]> lit:true`
- для флагов на предметах используйте `inventory flag` или `.with_flag[...]`

### Не пишите сырые координаты

Вместо жёстких координат `x,y,z` в скрипте используйте:
- отмеченные локации (`note`): `/ex note <player.location.below> as:arena1_pillar`
- якоря NPC (`anchor`): `/npc anchor --save point1`
- флаги для динамических точек

### Не пишите сырую нотацию объектов

Префиксы вроде `l@`, `p@`, `i@` используются Denizen только внутри. В скриптах их писать нельзя — просто опускайте префикс, используйте подходящий тег (см. [Не пишите сырые координаты](#не-пишите-сырые-координаты)) или конструктор при необходимости (см. [Не злоупотребляйте тегами-конструкторами](#не-злоупотребляйте-тегами-конструкторами)).

### Не злоупотребляйте тегами-конструкторами

Теги вроде `<entity[...]>`, `<cuboid[...]>`, `<inventory[...]>` нужны только там, где Denizen не знает тип объекта автоматически (например, в `note`). В обычных командах писать `- give <item[stick]>` не нужно — достаточно `- give stick`.

### Взлом объектов — плохая идея

Не дописывайте свойства вручную к строке объекта вроде `<player.item_in_hand>[lore=Fancy]` и не склеивайте списки через `<some_list>|a|b`. Внутренние форматы могут меняться, а в списках используется экранирование. Всегда используйте официальные теги: `.with[lore=Fancy]` и `<some_list.include[a|b]>`.

### Инвентари в режиме Creative управляются клиентом

В режиме Creative клиент сам решает состояние инвентаря и может дублировать или спавнить любые предметы с произвольным NBT. Никогда не выполняйте команды от имени сервера из данных, хранящихся на предмете:

```dscript_red
dangerous_powertools:
    type: world
    events:
        after player right clicks block with:powertool_item:
        - execute as_server <player.item_in_hand.flag[powertool_command]>

powertool_item:
    type: item
    material: stick
    flags:
        powertool_command: broadcast It Works!
```

### Команда `/ex` — только для тестов

Не используйте `/ex` в командных блоках или конфигах других плагинов — для этого создавайте нормальный `command`-скрипт.

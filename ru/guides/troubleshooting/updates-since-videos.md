Что изменилось со времён видеоуроков
------------------------------------

С тех пор как много лет назад вышли первые видеоуроки по Denizen, он сильно изменился! На этой странице собрано то, что стоит знать, если вы учились по видео или по старым скриптам.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Редактор

В видео скрипты писали в Notepad++ — по сути, чуть улучшенном текстовом редакторе. С тех пор появился настоящий редактор скриптов на основе расширения для VS Code.

Подробнее на странице [Редактор скриптов](/guides/first-steps/script-editor).

Заодно скрипты больше не хранят в файлах `.yml`. Теперь расширение — `.dsc`.

### Мы теперь в Discord

В видео показано общение с ботом в IRC. Если вы пробовали туда зайти, то уже видели сообщение о переезде в Discord. Да и раз вы нашли этот гайд, вы, наверное, в курсе.

Но на всякий случай: мы в Discord, [заходите!](https://discord.gg/F2nftfP3nq) Там помогают живые люди, а боты ищут по документации и проверяют скрипты.

### Двоеточие вместо фигурных скобок

Фигурные скобки заменило двоеточие. Как рассказано на странице [Команда if](/guides/basics/if-command), с двоеточием внутрь `if`, `foreach` и подобных команд можно поставить несколько команд. Закрывающий символ, как у скобок, не нужен: вернулись на прежний отступ — и скрипт идёт дальше как обычно.

Если у вас есть скрипты со скобками, перевести их быстро: удалите все закрывающие скобки `}`, замените открывающую `{` на двоеточие и уберите пробелы между двоеточием и концом строки.

Вот скрипт до и после:

```dscript_red
old_brace_syntax:
    type: task
    script:
    - if <player.has_flag[test]> {
        - narrate "This is an example of braced syntax!"
        }
    - narrate "This narrate will always run!"
```

```dscript_green
new_colon_syntax:
    type: task
    script:
    - if <player.has_flag[test]>:
        - narrate "This is an example of colon syntax!"
    - narrate "This narrate will always run!"
```

С двоеточием писать проще, выглядит аккуратнее, и Denizen к тому же разбирает его быстрее!

### Определения

У команды `define` два больших изменения. Во-первых, изменился сам тег определения. Во-вторых, `define` теперь поддерживает [действия с данными](https://denizenm-meta.middlexen.dev/Docs/Languages/data%20actions).

В видео встречались два вида записи: «древний» с процентами (`%this%`) и «старый» через тег (`<def[this]>`). Сейчас тег определения выглядит так: `<[this]>` <span class="parens">(для определения с именем `this`, конечно)</span>. Как пользоваться определениями и менять их, рассказано на странице [Определения](/guides/basics/definitions).

`%name%` — древность, которая совсем не поддерживается, никогда её не используйте. А `<def[name]>` — просто старая запись того же `<[name]>` <span class="parens">(это тот же базовый тег, только теперь вместо тега с именем `def` используется тег без имени)</span>.

Вот пример старой записи и новой:

```dscript_red
old_definition_syntax:
    type: task
    script:
    - define name <player.name>
    # Древний синтаксис
    - narrate "Hello, %name%!"
    # Старый синтаксис
    - narrate "Hello, <def[name]>!"
```

```dscript_green
new_definition_syntax:
    type: task
    script:
    - define name <player.name>
    - narrate "Hello, <[name]>!"
```

### Команда `while`

Раньше `while` принимала только один аргумент, поэтому для сравнений приходилось писать теги вроде `<player.health.is[>=].to[10]>`.

Теперь такого ограничения нет: `while` понимает операторы так же, как `if`.

Вот task-скрипт, который ждёт, пока здоровье игрока упадёт ниже 10, а потом предупреждает его. В старой и новой записи:

```dscript_red
old_while_syntax:
    type: task
    script:
    - narrate "Challenge: don't lose too much health!"
    - while <player.health.is[>=].to[10]>:
        - wait 1s
    - narrate "Your health got too low! You lose!"
```

```dscript_green
new_while_syntax:
    type: task
    script:
    - narrate "Challenge: don't lose too much health!"
    - while <player.health> >= 10:
        - wait 1s
    - narrate "Your health got too low! You lose!"
```

А для такого «ждём, пока что-то случится» теперь есть отдельная команда `waituntil`:

```dscript_green
waituntil_example:
    type: task
    script:
    - narrate "Challenge: don't lose too much health!"
    - waituntil rate:1s <player.health> < 10
    - narrate "Your health got too low! You lose!"
```

### Assignment-скрипты

Раньше к NPC подключали несколько interact-скриптов с условиями, какой из них сработает. Теперь в interact-скриптах есть шаги и команда `zap`, поэтому interact-скрипт нужен (и поддерживается) только один. Числа перед ним в ключе `interact scripts` больше не нужны, их стоит убрать.

Старая и новая запись:

```dscript_red
old_assignment_script:
    type: assignment
    interact scripts:
    - 10 my_cool_npc_interaction
```

```dscript_green
new_assignment_script:
    type: assignment
    interact scripts:
    - my_cool_npc_interaction
```

### `stop` вместо `queue clear`

Чтобы остановить очередь посреди работы, раньше писали `queue clear`. Теперь для этого есть `stop`.

Замена простая:

```dscript_red
old_queue_clear:
    type: task
    script:
    - if <player.has_flag[buff]>:
        - queue clear
    - narrate "You don't have the necessary buff!"
```

```dscript_green
new_stop:
    type: task
    script:
    - if <player.has_flag[buff]>:
        - stop
    - narrate "You don't have the necessary buff!"
```

### `.has_flag[]` для проверки флага

Раньше, в том числе в видео про квест на убийство мобов, `.flag[]` использовали и чтобы прочитать значение флага, и чтобы проверить, есть ли он вообще.

Теперь есть ли флаг, проверяют через `.has_flag[]`. А `.flag[]` только читает значение, и пользоваться им нужно там, где флаг точно есть <span class="parens">(или с запасным значением)</span>. Пример:

```dscript_red
old_flag:
    type: task
    script:
    - if <player.flag[VIP]>:
        - narrate "Your VIP level is <player.flag[VIP]>!"
```

```dscript_green
new_has_flag:
    type: task
    script:
    - if <player.has_flag[VIP]>:
        - narrate "Your VIP level is <player.flag[VIP]>!"
```

### Флаги переписаны

Кроме `has_flag`, позже, в декабре 2020 года, систему флагов переписали целиком.

Из того, что было в видео, важнее всего вот что: тег `<player.flag[NAME].expiration>` из видео про квест теперь пишется как `<player.flag_expiration[NAME].from_now>`.

Флаги изменились очень сильно, поэтому учитесь по свежей документации, а не по старым видео. Начните со страницы [Флаги](/guides/basics/flags).

### Отмена событий стала умнее

В видео про меню из инвентаря учили отменять общее событие клика, а действия запускать в более конкретных событиях.

Это по-прежнему верно, но для современного Denizen кое-чего не хватает. <span class="parens">(Сейчас проще всего написать `gui: true` в inventory-скрипте, как показано на странице [Меню из инвентаря](/guides/put-it-together/inventory-guis).)</span>

Раньше срабатывали все события подряд, а отмена означала лишь то, что само действие в игре не произойдёт. Современный Denizen умнее: после отмены события следующие скриптовые события на него уже не запускаются. Это [можно отключить для нужных событий](https://denizenm-meta.middlexen.dev/Docs/Languages/Script%20Event%20Cancellation), но лучше сделать так, чтобы общее событие с отменой срабатывало *последним*. Для этого достаточно дать ему большой `priority`.

То есть вместо `on player clicks in my_inventory:` теперь пишут `on player clicks in my_inventory priority:100:`, и так же со строкой события `drags`. События выполняются по возрастанию приоритета, по умолчанию он `0`. Значит, сначала отработают все конкретные события с обычным приоритетом, и только потом — общие события с отменой, у которых теперь `100`.

### Теги с крышкой больше не используются

В видео показывали тег `<^npc>`, который возвращал NPC из очереди до того, как сработал аргумент `npc:`, и упоминали похожий `<^player>`. Они устарели и больше не нужны: вместо них просто пользуйтесь `define`.

```dscript_blue
better_npc_handler:
    type: task
    script:
    - narrate "Let's pass NPCs backwards"
    - define npc <npc>
    - run my_other_task def:<[npc]> npc:<[some_other_npc]>
```

Здесь команда `define` и тег `<[npc]>` заменяют то, для чего раньше был нужен `<^npc>`.

<span class="parens">Их убрали, потому что ими почти никто не пользовался, а их сложное устройство замедляло движок скриптов, даже когда они не использовались.</span>

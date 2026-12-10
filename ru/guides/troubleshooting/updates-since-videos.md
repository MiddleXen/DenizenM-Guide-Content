Изменения со времён старых видеоуроков
---------------------------------------

Со времени записи старых видеоуроков по Denizen многое обновилось. Ниже собраны ключевые изменения, которые нужно учитывать.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Редактор скриптов

Вместо Notepad++ теперь рекомендуется **VS Code** с расширением Denizen — см. [Настройка редактора](/guides/first-steps/script-editor). Расширение файлов скриптов теперь `.dsc`, а не `.yml`.

### Мы переехали в Discord

Вместо старого IRC поддержка и боты теперь находятся в [Discord](https://discord.gg/F2nftfP3nq).

### Синтаксис с двоеточием вместо фигурных скобок

Фигурные скобки `{ }` заменены двоеточием `:` и отступами (см. [Команда If](/guides/basics/if-command)):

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

### Синтаксис определений (`<[name]>`)

Вместо устаревших `%name%` и `<def[name]>` используется `<[name]>` и [Data Actions](https://denizenm-meta.middlexen.dev/Docs/Languages/data%20actions) (см. [Определения](/guides/basics/definitions)):

```dscript_red
old_definition_syntax:
    type: task
    script:
    - define name <player.name>
    # Древний синтаксис
    - narrate "Hello, %name%!"
    # Устаревший синтаксис
    - narrate "Hello, <def[name]>!"
```

```dscript_green
new_definition_syntax:
    type: task
    script:
    - define name <player.name>
    - narrate "Hello, <[name]>!"
```

### Новый синтаксис `while` и `waituntil`

`while` теперь поддерживает обычные операторы сравнения, а для простого ожидания условия есть команда `waituntil`:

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

```dscript_green
waituntil_example:
    type: task
    script:
    - narrate "Challenge: don't lose too much health!"
    - waituntil rate:1s <player.health> < 10
    - narrate "Your health got too low! You lose!"
```

### Обновления Assignment-скриптов

Цифры приоритета перед именем interact-скрипта больше не нужны:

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

### `.has_flag[]` для проверки наличия флага

Вместо проверки через `.flag[]` (как в старом видео [Квест на убийство](/guides/put-it-together/kill-quest)) используйте `.has_flag[]`:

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

### Обновлённая система флагов

Вместо `<player.flag[NAME].expiration>` теперь используется `<player.flag_expiration[NAME].from_now>`. Подробнее — на странице [Флаги](/guides/basics/flags).

### Отмена событий и приоритеты

В современном Denizen после отмены события остальные обработчики не запускаются (см. [Отмена событий](https://denizenm-meta.middlexen.dev/Docs/Languages/Script%20Event%20Cancellation)). В [GUI-меню](/guides/put-it-together/inventory-guis) для этого теперь есть `gui: true`, либо задавайте `priority:100` общему обработчику отмены, чтобы он срабатывал последним.

### Теги `<^npc>` и `<^player>` удалены

Вместо них просто сохраняйте объект в определение через `define`:

```dscript_blue
better_npc_handler:
    type: task
    script:
    - narrate "Let's pass NPCs backwards"
    - define npc <npc>
    - run my_other_task def:<[npc]> npc:<[some_other_npc]>
```

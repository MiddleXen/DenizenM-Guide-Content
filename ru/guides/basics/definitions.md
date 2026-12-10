Краткосрочная память: Определения (Definitions)
-----------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое определения (Definitions)?

**Определения** <span class="parens">(их часто сокращённо называют defs)</span> — это краткосрочная память внутри скрипта, аналог локальных переменных в программировании. Они позволяют сохранить любое значение в памяти и использовать его дальше по ходу выполнения скрипта.

### Как пользоваться определениями?

Определения создаются и меняются командой `define`, а читаются тегом определения.

#### Тег определения

Полное имя тега — `<definition[<name>]>`, но на практике всегда используется короткая запись `<[<name>]>`.

Например, значение определения `target` читается как `<[target]>`. Если внутри лежит `EntityTag`, можно сразу обращаться к подтегам: `<[target].health>`.

#### Команда `define`

Стандартный формат: `- define <имя> <значение>`.

Примеры:
- `- define target <player.target>` — сохраняет сущность, на которую смотрит игрок.
- `- define count 10` — сохраняет число `10`.
- `- define goal <player.health.mul[2]>` — сохраняет удвоенное текущее здоровье игрока.

### Пример использования

```dscript_green
def_sample:
    type: task
    script:
    - define current <player.health>
    - define goal <util.random.int[2].to[10]>
    - narrate "Your health is <[current]>. Let's heal you to <[current].add[<[goal]>]>!"
    - heal <[goal]>
```

Попробуйте `/ex run def_sample` в игре.

### Зачем нужны определения?

1. **Случайные значения:** если вызвать `<util.random...>` дважды (в `narrate` и в `heal`), выпадут два разных числа. Определение позволяет сгенерировать число один раз и переиспользовать его.
2. **Фиксация изменяющихся значений:** если в скрипте есть `wait`, за время паузы здоровье игрока может измениться.

Плохой пример (без определения):

```dscript_red
this_needs_defs:
    type: world
    events:
        after player breaks *_ore:
        - ratelimit <player> 30s
        - if <player.health> < 5:
            - narrate "You mined a <context.material.name>! Pretty impressive."
            - wait 2s
            - narrate "But shouldn't you be healing, not mining shiny things, <player.name>?"
            - wait 2s
            - narrate "You only have <player.health> health left."
```

Хороший пример (значение сохранено заранее):

```dscript_green
better_with_defs:
    type: world
    events:
        after player breaks *_ore:
        - ratelimit <player> 30s
        - define health <player.health>
        - if <[health]> < 5:
            - narrate "You mined a <context.material.name>! Pretty impressive."
            - wait 2s
            - narrate "But shouldn't you be healing, not mining shiny things, <player.name>?"
            - wait 2s
            - narrate "You only have <[health]> health left."
```

3. **Читаемость:** длинные и сложные теги удобно вынести в короткое определение.

### Время жизни

Определение привязано к конкретной очереди (queue), в которой создано, и исчезает сразу после её завершения <span class="parens">(подробнее в разделе [Очереди](/guides/basics/queues))</span>.

Определения **НЕ** передаются между разными событиями или повторными запусками одного и того же события:

```dscript_red
cant_go_between_scripts:
    type: world
    events:
        after player breaks iron_ore:
        - define health <player.health>
        after player breaks stone:
        - narrate "You had <[health]> health when you broke iron."
```

```dscript_red
no_queue_persistence:
    type: world
    events:
        after player breaks iron_ore:
        - narrate "You had <[next_health]> health when you broke that last bit of iron."
        - define next_health <player.health>
```

При запуске другого task-скрипта через `run` у него тоже свой набор определений <span class="parens">(как передавать их — см. [Параметры run](/guides/basics/run-options))</span>. Для долгосрочного хранения данных переходите на [следующую страницу: Флаги](/guides/basics/flags).

### Изменение определений и Data Actions

Определение можно просто перезаписать повторным `define`:

```dscript_green
def_sample:
    type: task
    script:
    - define current <player.health>
    - define goal 1
    - if <player.inventory.contains_item[healing_tool]>:
        - define goal 20
    - narrate "Your health is <[current]>. Let's heal you to <[current].add[<[goal]>]>!"
    - heal <[goal]>
```

Для частых операций (увеличить на 1, добавить в список, удалить) есть удобный синтаксис **Data Actions**:

Без дополнительного аргумента:
- `++` — увеличить на 1: `- define mydef:++`
- `--` — уменьшить на 1: `- define mydef:--`
- `!` — удалить определение: `- define mydef:!`

С числовым значением:
- `+` — прибавить: `- define mydef:+:3`
- `-` — вычесть: `- define mydef:-:3`
- `*` — умножить: `- define mydef:*:3`
- `/` — разделить: `- define mydef:/:3`

Для списков (`ListTag`):
- `->` — добавить элемент: `- define mydef:->:new_value`
- `<-` — удалить элемент: `- define mydef:<-:old_value`
- `|` — добавить все элементы списка: `- define mydef:|:a|b|c`

```dscript_blue
data_actions_test:
    type: task
    script:
    - define mydef 3
    # Попробуйте заменить строку ниже на разные data actions
    - define mydef:++
    - narrate "mydef became <[mydef]>"
```

Для работы с вложенными картами (`MapTag`) и `definemap` см. [Подкарты (Submapping)](/guides/advanced/submapping).

### Другие источники определений

Определения создаются не только через `define`, но и в [циклах](/guides/basics/loops), а также некоторыми командами (например, `shoot`).

### Техническая документация

- [Документация команды define](https://meta.denizenscript.com/Docs/Commands/define)
- [Тег definition](https://meta.denizenscript.com/Docs/Tags/definition)
- [Data Actions](https://meta.denizenscript.com/Docs/Languages/data%20actions)

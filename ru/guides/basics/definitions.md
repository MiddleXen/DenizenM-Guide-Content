Краткосрочная память: определения (Definitions)
-----------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое определения?

Вы уже умеете писать базовые скрипты, работать с типами скриптов, командами и тегами, а также менять игровые значения, на которые опираются теги (например, уменьшать `<player.health>` командой `- hurt 10`).

Но что, если нужно хранить произвольное значение в памяти, читать его тегом и менять по желанию, не привязывая к реальному игровому параметру?

Для этого существуют **определения (definitions)** <span class="parens">(их часто сокращённо называют «дефами» / defs)</span> — простая краткосрочная память внутри скрипта. В математике и обычном программировании это *переменные*.

### Как пользоваться определениями?

Определения создаются и изменяются командой `define`, а читаются специальным тегом определения. У каждого определения есть имя <span class="parens">(обычно фиксированное, но может быть и динамическим)</span> и значение, хранящееся в памяти.

#### Тег определения

Формально этот тег называется `<definition[<name>]>`, но в скриптах используется короткая запись `<[<name>]>`.

Например, определение `target` читается как `<[target]>`. Если внутри хранится `EntityTag`, к нему можно сразу применять подтеги: `<[target].health>`.

Если вспомнить [формат тегов](/guides/first-steps/tags), тег начинается с базового имени и может принимать вход в `[]`. Здесь базовое имя пустое — «пустое базовое имя» и служит сокращением для `definition`.

#### Команда `define`

Стандартный формат: `- define <name> <value>`.

Примеры:
- `- define target <player.target>` — сохраняет в `target` сущность, на которую смотрит игрок.
- `- define count 10` — записывает в `count` число `10`.
- `- define goal <player.health.mul[2]>` — сохраняет в `goal` удвоенное текущее здоровье игрока.

### Базовый пример использования

Простой task-скрипт, демонстрирующий `define` и теги определений:

```dscript_green
def_sample:
    type: task
    script:
    - define current <player.health>
    - define goal <util.random.int[2].to[10]>
    - narrate "Your health is <[current]>. Let's heal you to <[current].add[<[goal]>]>!"
    - heal <[goal]>
```

При запуске `/ex run def_sample` в игре скрипт покажет текущее здоровье, выберет случайную прибавку и вылечит игрока ровно на эту величину <span class="parens">(либо до максимума)</span>.

### Зачем нужны определения?

Первый частый сценарий видно уже в примере выше — **случайные значения**. Если бы мы написали `<util.random...>` дважды (в `narrate` и в `heal`), игрок увидел бы в чате одно число, а вылечился бы на другое. Определение позволяет сгенерировать значение один раз и многократно использовать его.

Второй важный сценарий — **значения, которые могут измениться за время пауз (`wait`)**. Посмотрите на проблемный скрипт:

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

За 4 секунды пауз игрок может успеть полечиться <span class="parens">(или умереть)</span>, и последняя строка выведет нелепое `You only have 20 health left.`.

Сохранив здоровье в определение в начале, мы фиксируем нужное значение:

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

Третий сценарий — **читаемость кода**: длинный сложный тег можно вынести в короткое определение, чтобы команды оставались аккуратными.

### Время жизни

Определения — это *краткосрочная* память. Формально определение привязано к очереди, в которой создано, и исчезает вместе с завершением этой очереди <span class="parens">(подробнее в разделе [Система очередей](/guides/basics/queues))</span>.

Это значит, что каждый запуск скрипта имеет собственный набор определений. Определение из одного события или прошлого запуска недоступно в другом событии или следующем запуске.

Примеры того, как определения **НЕ** работают:

```dscript_red
cant_go_between_scripts:
    type: world
    events:
        after player breaks iron_ore:
        - define health <player.health>
        after player breaks stone:
        - narrate "You had <[health]> health when you broke iron."
```

Не сработает, потому что `health` создано в другом событии.

```dscript_red
no_queue_persistence:
    type: world
    events:
        after player breaks iron_ore:
        - narrate "You had <[next_health]> health when you broke that last bit of iron."
        - define next_health <player.health>
```

Тоже не сработает: определение из предыдущего срабатывания события исчезло и недоступно при следующем срабатывании.

То же касается команды `run`: у запущенного `task`-скрипта свой набор определений <span class="parens">(как передать их явно, описано на странице [Параметры запуска (`run` / `inject`)](/guides/basics/run-options))</span>.

А для долгосрочной памяти на [следующей странице](/guides/basics/flags) рассматриваются флаги.

### Продвинутое изменение определений

Существующее определение можно просто перезаписать новым `define`:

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

Если нужно изменить текущее значение (например, прибавить 1), можно написать `- define mydef <[mydef].add[1]>`, но есть гораздо более чистый способ — **Data Actions** (действия над данными).

#### Как использовать Data Actions?

Вместо длинного тега достаточно написать `- define mydef:++`.

Действия без дополнительного аргумента:
- `++` — увеличить на 1 (`- define mydef:++`)
- `--` — уменьшить на 1 (`- define mydef:--`)
- `!` — очистить / удалить определение (`- define mydef:!`)

Действия с числовым аргументом:
- `+` — прибавить (`- define mydef:+:3`)
- `-` — вычесть (`- define mydef:-:3`)
- `*` — умножить (`- define mydef:*:3`)
- `/` — разделить (`- define mydef:/:3`)

Действия для списков (`ListTag`):
- `->` — добавить элемент в список (`- define mydef:->:new_value`)
- `<-` — удалить элемент из списка (`- define mydef:<-:old_value`)
- `|` — объединить (добавить элементы списка) (`- define mydef:|:a|b|c`)

Попробуйте протестировать их на таком скрипте:

```dscript_blue
data_actions_test:
    type: task
    script:
    - define mydef 3
    # Меняйте строку ниже на разные data actions и запускайте скрипт
    - define mydef:++
    - narrate "mydef became <[mydef]>"
```

Для проверки списочных действий замените первую строку на `- define mydef <list[old_value|some_other_value]>`.

#### Что ещё?

Команды `define` и `definemap` также умеют динамически собирать карты данных (`MapTag`) — об этом рассказано в [продвинутом разделе про вложенные карты](/guides/advanced/submapping).

### Другие источники определений

Определения создаются не только командой `define`: их также создают [циклы](/guides/basics/loops), некоторые команды <span class="parens">(например, `shoot` — об этом указано в их документации)</span> и иногда сторонние плагины, интегрированные с Denizen.

### Техническая документация

- [Документация команды define](https://denizenm-meta.middlexen.dev/Docs/Commands/define)
- [Тег definition](https://denizenm-meta.middlexen.dev/Docs/Tags/definition)
- [Документация по data actions](https://denizenm-meta.middlexen.dev/Docs/Languages/data%20actions)

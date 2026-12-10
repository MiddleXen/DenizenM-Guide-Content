Ветвление логики: команда `if`
------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое команда `if`?

Вы уже научились запускать команды при событиях и подставлять данные через теги. Теперь пришло время объединить эти идеи с помощью команды `if` — выбирать, какие команды выполнять в зависимости от конкретной ситуации.

Команда `if` делает ровно то, что означает её название: «*если* условие истинно — выполни эти команды; иначе пропусти их».

### Как выглядит команда `if`?

Базовый формат очень прост:

```dscript_blue
- if (some condition here):
    - (some commands)
    - (go here)
```

`if` пишется как обычная команда с условием в аргументах, но с двоеточием `:` в конце и списком вложенных команд с дополнительным отступом в 4 пробела. Следите за отступом: если команды не сдвинуты вправо, Denizen выполнит их независимо от условия.

Посмотрим на живой пример:

```dscript_green
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> < 25:
            - heal
            - actionbar "<&[base]>The bell has healed you!"
```

![](images/magic_bell.png)

Этот скрипт мгновенно исцеляет игрока при клике ПКМ по колоколу, но *только если* его здоровье ниже 25%.
<span class="parens">(Мы будем дорабатывать этот скрипт дальше, а в разделе [Флаги](flags) добавим ему кулдаун.)</span>

Также скрипт выводит сообщение в *actionbar*, используя базовый цвет из вашего `Denizen/config.yml`.

### Условия

Условие в `if` можно задать несколькими способами.

Самый простой — булев тег <span class="parens">(возвращающий `true` или `false`)</span>, например `- if <player.on_fire>:`. Чтобы инвертировать условие («если НЕ»), поставьте `!` перед тегом: `- if !<player.on_fire>:` сработает, только если игрок **не** горит.

Если тег возвращает не `true`/`false`, а какое-то значение, его сравнивают с другим значением в формате `- if (первое) (оператор) (второе):`, например `- if <player.name> == mcmonkey4eva:`.

Основные операторы сравнения:
- `==` — равно <span class="parens">(`3 == 3` истинно, `3 == 4` ложно)</span>.

<hr>

- `!=` — не равно <span class="parens">(`3 != 3` ложно, `3 != 4` истинно)</span>.

<hr>

- `>` (больше), `>=` (больше или равно), `<` (меньше), `<=` (меньше или равно) — числовые сравнения. Хотя `<` и `>` используются для тегов, здесь они стоят отдельным аргументом и никогда не путаются с тегами.

<hr>

- `contains` и `in` — проверка вхождения в список, например `- if one|two contains one:` или `- if one in one|two:`.

<hr>

- `matches` — продвинутое сопоставление, например `- if <player.item_in_hand> matches diamond_sword:`.

### Объединение условий (`&&` и `||`)

Когда одного сравнения недостаточно, условия можно комбинировать:
- `&&` («И»): сработает, только если истинны **все** условия. Например, `- if <player.on_fire> && <player.health_percentage> < 25:`.

<hr>

- `||` («ИЛИ»): сработает, если истинно **хотя бы одно** условие. Например, `- if <player.on_fire> || <player.health_percentage> < 25:`.

Можно объединять сколько угодно условий подряд, но нельзя смешивать `&&` и `||` без группировки — Denizen не будет угадывать порядок приоритета. Для явной группировки используйте круглые скобки `()` с пробелами вокруг них:

```dscript_blue
- if ( <player.name> == mcmonkey4eva && <player.health_percentage> > 90 ) || ( <player.on_fire> && <player.health_percentage> < 25 ):
    - narrate "wow mcmonkey specifically is doing pretty well! That or somebody is dying from a fire..."
```

Группы можно даже вкладывать друг в друга, но слишком длинные условия ухудшают читаемость — часто лучше разбить их на последовательные проверки с `stop` (см. ниже).

### Самое частое применение `if`

Чаще всего `if` используют, чтобы отсечь ненужные случаи в начале события с помощью команды `stop`:

```dscript_green
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> > 25:
            - stop
        - heal
        - actionbar "<&[base]>The bell has healed you!"
```

Логика та же, но записана «от обратного»: если здоровья больше 25% — сразу останавливаемся. Когда проверок много, такой стиль избавляет от глубоких вложенных отступов и громоздких строк.

### Развилка на дороге

До сих пор мы либо выполняли команды, либо пропускали их. Теперь добавим второй путь: «если условие истинно — выполни это, иначе — *выполни другое*». Для этого используется команда `else`.

![](images/bell_fork.png)

### Как выглядит команда `else`?

Базовый формат:

```dscript_blue
- if (some condition here):
    - (commands for when the condition is 'true')
- else:
    - (commands for 'false')
```

`else` не принимает параметров и должна идти строго сразу после блока `if`. Её команды выполнятся, если условие в `if` оказалось ложным.

Применим `else` к нашему колоколу:

```dscript_green
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> < 25:
            - heal
            - actionbar "<&[base]>The bell has healed you!"
        - else:
            - actionbar "<&[error]>The bell does nothing: you're healthy enough already."
```

Особенно полезен `else`, когда *после* развилки идут общие команды, которые должны выполниться в любом случае:

```dscript_green
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> > 90:
            - actionbar "<&[error]>The bell does nothing: you're healthy enough already."
            - stop
        - if <player.health_percentage> < 25:
            - actionbar "<&[base]>The bell has saved you!"
        - else:
            - actionbar "<&[base]>The bell has healed you!"
        - heal
```

Без `else` пришлось бы дублировать `- heal` (и дописывать лишний `- stop`), что в больших скриптах быстро превращается в хаос:

```dscript_red
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> > 90:
            - actionbar "<&[error]>The bell does nothing: you're healthy enough already."
            - stop
        - if <player.health_percentage> < 25:
            - actionbar "<&[base]>The bell has saved you!"
            - heal
            - stop
        - actionbar "<&[base]>The bell has healed you!"
        - heal
```

### А если путей больше двух?

![](images/trifork.png)

Чтобы выбрать один из нескольких вариантов (3, 4 и более), используется цепочка `else if`.

### Как писать `else if`?

Базовый формат:

```dscript_blue
- if (first condition here):
    - (commands for when the first condition is 'true')
- else if (second condition):
    - (second condition 'true' commands)
- else:
    - (commands for when all conditions were 'false')
```

Блоков `else if` может быть сколько угодно, главное — начинать всегда с обычного `if`, а необязательный `else` ставить в самом конце.

Пример с нашим колоколом (лечит только при среднем ранении, но не при полном здоровье и не при критически низком):

```dscript_green
magic_healing_bell:
    type: world
    events:
        after player right clicks bell:
        - if <player.health_percentage> > 90:
            - actionbar "<&[error]>The bell does nothing: you're healthy enough already."
        - else if <player.health_percentage> < 25:
            - actionbar "<&[error]>The bell can't save you: you're too far gone."
        - else:
            - actionbar "<&[base]>The bell has healed you!"
            - heal
```

Благодаря этому `stop` вообще не понадобился — `- heal` выполняется ровно в одной ветке.

### При чём тут деревья?

![](images/logic_tree.png)

В программировании разные пути выполнения `if` часто называют **ветками (branches)**, а общую структуру переходов — **деревом (tree)**: выполнение начинается с «корня» (первой команды) и «разветвляется» на каждом `if`.

Также часто говорят, что `if` «прошёл» (*passed*), когда условие истинно и его блок выполнился, или «не прошёл» (*failed*), когда условие ложно.

### Шаг дальше

При необходимости можно вкладывать один `if` внутрь другого (главное — следить за читаемостью), а для более сложных сценариев повторения и обхода данных переходите к следующим разделам руководства, например [Циклы](/guides/basics/loops).

### Техническая документация

- [Документация команды if](https://denizenm-meta.middlexen.dev/Docs/Commands/if)
- [Документация команды else](https://denizenm-meta.middlexen.dev/Docs/Commands/else)
- [Сравниваемые значения (Comparable)](https://denizenm-meta.middlexen.dev/Docs/Languages/comparable)
- [Операторы сравнения (Operator)](https://denizenm-meta.middlexen.dev/Docs/Languages/operator)

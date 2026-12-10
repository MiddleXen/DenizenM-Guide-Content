Условия: команда If
-------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое команда `if`?

Команда `if` позволяет выполнять блок команд только тогда, когда выполнено определённое условие: «*если* условие истинно — выполнить команды, иначе пропустить».

### Как выглядит команда `if`?

Базовый формат:

```dscript_blue
- if (some condition here):
    - (some commands)
    - (go here)
```

В конце строки `if` ставится двоеточие `:`, а вложенные команды пишутся с дополнительным отступом в 4 пробела. Если забыть отступ, Denizen выполнит команды независимо от условия.

Пример в реальном скрипте:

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

Этот скрипт лечит игрока при клике по колоколу, но *только если* у него осталось меньше 25% здоровья <span class="parens">(в разделе [Флаги](flags) мы добавим сюда ещё и кулдаун)</span>.

### Условия

Условием может быть простой логический тег (`true`/`false`), например `- if <player.on_fire>:`. Чтобы инвертировать условие («НЕ»), поставьте `!` перед тегом: `- if !<player.on_fire>:`.

Либо можно сравнивать два значения: `- if (первое) (оператор) (второе):`, например `- if <player.name> == mcmonkey4eva:`.

Доступные операторы сравнения:
- `==` — равно <span class="parens">(`3 == 3` — истина, `3 == 4` — ложь)</span>.

<hr>

- `!=` — не равно <span class="parens">(`3 != 4` — истина)</span>.

<hr>

- `>`, `>=`, `<`, `<=` — числовые сравнения (больше, больше или равно, меньше, меньше или равно). Символы `<` и `>` здесь не путаются с тегами, потому что стоят отдельным аргументом.

<hr>

- `contains` и `in` — проверка наличия элемента в списке: `- if one|two contains one:` или `- if one in one|two:`.

<hr>

- `matches` — продвинутое сопоставление, например `- if <player.item_in_hand> matches diamond_sword:`.

### Объединение условий (`&&` и `||`)

- `&&` («И») — истинно, когда верны **все** условия: `- if <player.on_fire> && <player.health_percentage> < 25:`.

<hr>

- `||` («ИЛИ») — истинно, когда верно **хотя бы одно** условие: `- if <player.on_fire> || <player.health_percentage> < 25:`.

Если нужно смешать `&&` и `||` в одном `if`, обязательно сгруппируйте их круглыми скобками `()` с пробелами вокруг:

```dscript_blue
- if ( <player.name> == mcmonkey4eva && <player.health_percentage> > 90 ) || ( <player.on_fire> && <player.health_percentage> < 25 ):
    - narrate "wow mcmonkey specifically is doing pretty well! That or somebody is dying from a fire..."
```

### Самый частый паттерн: ранний `stop`

Чтобы избежать глубокой вложенности, часто проверяют обратное условие и выходят командой `stop`:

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

Такой стиль особенно удобен, когда перед основным действием нужно проверить несколько разных требований подряд.

### Развилка: команда `else`

![](images/bell_fork.png)

Чтобы выполнить альтернативные команды, когда условие `if` не выполнилось, используйте `else`:

```dscript_blue
- if (some condition here):
    - (commands for when the condition is 'true')
- else:
    - (commands for 'false')
```

`else` всегда идёт сразу после `if`. Пример:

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

`else` особенно полезен, когда после развилки идут общие команды, которые должны выполниться в обоих случаях:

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

Без `else` пришлось бы дублировать `- heal` (и любые другие общие команды) в каждой ветке:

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

### Несколько веток: `else if`

![](images/trifork.png)

Для выбора одной ветки из нескольких используется `else if`:

```dscript_blue
- if (first condition here):
    - (commands for when the first condition is 'true')
- else if (second condition):
    - (second condition 'true' commands)
- else:
    - (commands for when all conditions were 'false')
```

Цепочку `else if` можно продолжать сколько угодно раз; необязательный блок `else` всегда ставится в самом конце:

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

### Ветки и деревья логики

![](images/logic_tree.png)

Разные пути выполнения скрипта называют «ветками» (branches). Когда условие `if` истинно — говорят, что проверка прошла (pass); когда ложно — не прошла (fail). При необходимости `if` можно вкладывать внутрь другого `if`, а для повторения действий переходите к [Циклам](/guides/basics/loops).

### Техническая документация

- [Документация команды if](https://meta.denizenscript.com/Docs/Commands/if)
- [Документация команды else](https://meta.denizenscript.com/Docs/Commands/else)
- [Comparable](https://meta.denizenscript.com/Docs/Languages/comparable)
- [Операторы](https://meta.denizenscript.com/Docs/Languages/operator)

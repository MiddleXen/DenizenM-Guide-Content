Циклы (Loops)
-------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое цикл?

Циклы позволяют повторять блок команд нужное число раз, не копируя один и тот же код. В Denizen есть 3 команды циклов:
- `repeat` — повторить блок заданное количество раз.
- `foreach` — пройтись по каждому элементу списка (`ListTag`).
- `while` — повторять блок, пока истинно условие.

### Команда `repeat`

Формат:

```dscript_blue
- repeat (number of times):
    - (commands here)
```

Пример:

```dscript_green
my_lightning_task:
    type: task
    script:
    - repeat 5:
        - strike <player.location>
        - narrate "you have been struck by lightning!"
        - wait 1s
    - narrate "no more lightning"
```

Пауза `wait 1s` не даёт всем 5 ударам произойти мгновенно за один тик. Чтобы знать номер текущей итерации, добавьте `as:имя`:

```dscript_green
my_lightning_task:
    type: task
    script:
    - repeat 5 as:count:
        - strike <player.location>
        - narrate "you have been struck by lightning <[count]> times!"
        - wait 1s
    - narrate "no more lightning"
```

### Команда `foreach`

Вместо того чтобы вручную перебирать список через `repeat` и `.get[...]`:

```dscript_red
my_cow_task:
    type: task
    script:
    - define cows <player.location.find_entities[cow].within[30]>
    - repeat <[cows].size> as:index:
        - define cow <[cows].get[<[index]>]>
        - narrate "There's a cow just <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
```

используйте `foreach` — он сразу кладёт каждый элемент списка в указанное определение:

```dscript_blue
- foreach (some list) as:(definition to store each entry):
    - (commands here)
```

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
```

Внутри `foreach` также автоматически доступно определение `<[loop_index]>` с номером текущей итерации:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "<[loop_index]> - There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
```

### Команда `while`

Повторяет блок, пока истинно условие (синтаксис такой же, как в [команде if](/guides/basics/if-command)):

```dscript_blue
- while (condition):
    - (commands here)
```

Пример:

```dscript_green
my_move_task:
    type: task
    script:
    - define location <player.location>
    - while <player.is_online> && <[location].distance[<player.location>]> < 3:
        - narrate "You're too close, move away!"
        - wait 2s
```

В `while` почти всегда обязателен `wait`, иначе цикл начнёт крутиться без остановки и зависнет сервер. По возможности избегайте бесконечных `while true` — для периодических задач используйте событие [delta time](https://denizenm-meta.middlexen.dev/Docs/Events/delta%20time).

### Остановка цикла (`stop`)

Команда `repeat stop` / `foreach stop` / `while stop` прерывает только цикл, не останавливая остальную часть скрипта:

```dscript_green
my_lightning_task:
    type: task
    script:
    - repeat 5 as:count:
        - strike <player.location>
        - narrate "you have been struck by lightning <[count]> times!"
        - if <player.health> < 5:
            - repeat stop
        - wait 1s
    - narrate "no more lightning"
```

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
        - if <[cow].is_baby>:
            - narrate "omg its a baby!!"
            - foreach stop
```

### Пропуск итерации (`next`)

Команда `repeat next` / `foreach next` / `while next` сразу переходит к следующему шагу цикла. Вместо обёртки всего блока в `if`:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - if !<[cow].is_baby>:
            - narrate "<[loop_index]> - There's a cow just <[cow].location.distance[<player.location>].round> blocks away!"
            - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
```

можно написать чище через `foreach next`:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - if <[cow].is_baby>:
            - foreach next
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:fireworks_spark at:<[cow].location> visibility:50 quantity:100 data:0 offset:3
```

### Техническая документация

- [Команда foreach](https://denizenm-meta.middlexen.dev/Docs/Commands/foreach)
- [Команда repeat](https://denizenm-meta.middlexen.dev/Docs/Commands/repeat)
- [Команда while](https://denizenm-meta.middlexen.dev/Docs/Commands/while)

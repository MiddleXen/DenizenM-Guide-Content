Циклы (Loops)
-------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое цикл?

До сих пор все скрипты выполнялись в одном направлении — сверху вниз. Команды шли строго по порядку, одна за другой, и разве что `if` иногда пропускал несколько из них.

А что, если нужно выполнить уже написанные команды ещё раз? Самое прямолинейное решение — написать их снова. Если повторить нужно всего дважды или речь об одной строке, так ещё можно. Но очень быстро это выходит из-под контроля: попробуйте написать одно и то же двадцать раз, а потом что-то в нём поменять.

К счастью, так делать не нужно. В Denizen есть три команды-цикла, которые повторяют блок команд:

- `repeat` — повторить блок заданное число раз;
- `foreach` — повторить блок для каждого элемента списка, по разу на каждый;
- `while` — повторять блок, пока выполняется условие. Это как `if`, который проверяется снова и снова, пока условие не перестанет выполняться.

### Команда `repeat`

Самое простое, что делают с циклом, — просто повторяют команды ещё раз. Для этого лучше всего подходит `repeat`.

`repeat`, как и следует из названия, повторяет блок команд несколько раз. Общий вид:

```dscript_blue
- repeat (number of times):
    - (commands here)
```

Устроено так же, как `if`: в конце строки `repeat` двоеточие, а команды, которые нужно повторять, сдвинуты на ступеньку вправо. Так Denizen понимает, что повторять нужно именно их.

В настоящем скрипте это выглядит так:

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

Попробуйте в игре: `/ex run my_lightning_task`.

Цикл выполнится 5 раз: каждый раз в игрока бьёт молния, а в чат приходит «you have been struck by lightning!».

В конце блока стоит `wait`. Эта команда приостанавливает скрипт на заданное время, здесь — на секунду. Во многих циклах это важно, чтобы команды не выполнялись мгновенно одна за другой. Без `wait` в этом примере все пять молний ударили бы как будто одновременно.

Когда цикл закончится, скрипт пойдёт дальше и напишет «no more lightning».

А если нужно сказать игроку, в который раз в него бьёт молния? Можно завести определение и считать повторы самому, но `repeat` уже делает это за вас. Достаточно добавить аргумент `as:` с именем определения:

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

Теперь в чате будет «you have been struck by lightning 1 times!», потом «2 times!» и так до 5. Если не писать `as:`, номер повтора всё равно доступен как `<[value]>`.

### Команда `foreach`

`repeat` удобен, но гораздо чаще нужно пройтись по списку и что-то сделать с каждым его элементом.

Допустим, мы хотим показать игроку, где пасутся все коровы вокруг него. С `repeat` пришлось бы писать примерно так:

```dscript_red
my_cow_task:
    type: task
    script:
    - define cows <player.location.find_entities[cow].within[30]>
    - repeat <[cows].size> as:index:
        - define cow <[cows].get[<[index]>]>
        - narrate "There's a cow just <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
```

Работать будет, но есть способ намного лучше — команда `foreach`. Её название так и переводится: «для каждого». Она выполняет блок команд по одному разу для каждого элемента списка.

Устроена она так же, как `repeat`:

```dscript_blue
- foreach (some list) as:(definition to store each entry):
    - (commands here)
```

Вот тот же скрипт с `foreach`:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
```

Встаньте рядом с коровами и попробуйте: `/ex run my_cow_task`.

Намного лучше. Главное — больше не нужно доставать корову из списка самому: на каждом шаге она уже лежит в определении `cow`. Если не писать `as:`, элемент будет в `<[value]>`.

Кроме того, у `foreach` есть встроенное определение `<[loop_index]>` — номер текущего шага. Например:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "<[loop_index]> - There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
```

Теперь каждая строка в чате будет начинаться с номера: «1 - », «2 - » и так далее.

### Команда `while`

Бывает, что заранее неизвестно, сколько раз нужно повторить, зато известно, когда остановиться. Для этого есть `while` — «пока». Это как `if`, который выполняет блок под собой снова и снова, пока условие верно.

```dscript_blue
- while (condition):
    - (commands here)
```

Условие пишется точно так же, как в `if`. Подробнее о том, как они устроены, — на [странице про if](/guides/basics/if-command).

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

Попробуйте: `/ex run my_move_task`. Скрипт будет снова и снова просить вас отойти, пока вы не окажетесь в 3 блоках от того места, где стояли.

Как и в примере с `repeat`, в конце цикла стоит `wait`. В `repeat` он нужен не всегда, а в `while` — почти всегда. Без него цикл будет проверять условие без остановки, раз за разом, и весь сервер замрёт, пока цикл не закончится. А если цикл не закончится никогда — сервер упадёт.

Зачем здесь `<player.is_online>`? Если игрок выйдет с сервера, так и не отойдя, цикл без этой проверки крутился бы вечно.

И предупреждение: `while` лучше не использовать без необходимости. С ним очень легко сделать так называемый «бесконечный цикл» — цикл, у которого нет шанса остановиться. Если такой цикл запустился, остановить его, кроме как выключив сервер, очень трудно.

Ещё некоторые пишут `while true`, чтобы скрипт работал вечно. Так делать не стоит. Для того, что должно происходить постоянно, есть [событие `delta time`](https://denizenm-meta.middlexen.dev/Docs/Events/delta%20time) — оно срабатывает раз в заданное время.

### Остановка цикла

Иногда цикл нужно прервать на полпути, но не останавливать весь скрипт. `stop` останавливает весь скрипт, а `repeat stop`, `foreach stop` и `while stop` — только свой цикл.

Например, в первом примере перестанем бить игрока молнией, если у него осталось меньше 5 здоровья:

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

Раз здесь `repeat stop`, закончится только цикл, а последняя строка с `narrate` всё равно выполнится.

С `foreach` так же. Например, прекратим искать коров, как только найдём телёнка:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
        - if <[cow].is_baby>:
            - narrate "omg its a baby!!"
            - foreach stop
```

### Следующий, пожалуйста

Бывает, что нужно не прервать цикл совсем, а пропустить остаток текущего шага и сразу перейти к следующему. Для этого есть `repeat next`, `foreach next` и `while next`.

Возьмём пример с коровами и пропустим всех телят. Можно, конечно, убрать весь блок внутрь `if`:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - if !<[cow].is_baby>:
            - narrate "<[loop_index]> - There's a cow just <[cow].location.distance[<player.location>].round> blocks away!"
            - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
```

А можно использовать `next`:

```dscript_green
my_cow_task:
    type: task
    script:
    - foreach <player.location.find_entities[cow].within[30]> as:cow:
        - if <[cow].is_baby>:
            - foreach next
        - narrate "There's a cow <[cow].location.distance[<player.location>].round> blocks away!"
        - playeffect effect:firework at:<[cow].location> visibility:50 quantity:100 offset:3
```

Работают оба варианта. Но с `next` основные команды не уезжают на лишнюю ступеньку вправо, и когда проверок несколько, скрипт остаётся ровным — так же, как с `stop` на странице про `if`.

### Техническая документация

Новичкам эти ссылки сейчас не нужны, лучше идите дальше по руководству. Вернитесь к ним позже.

- [Команда foreach](https://denizenm-meta.middlexen.dev/Docs/Commands/foreach)
- [Команда repeat](https://denizenm-meta.middlexen.dev/Docs/Commands/repeat)
- [Команда while](https://denizenm-meta.middlexen.dev/Docs/Commands/while)

Система очередей (Queues)
-------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Предисловие

Система очередей (queues) — фундаментальный механизм Denizen. При первом прохождении достаточно понять саму идею того, как работают очереди; глубокие технические детали пригодятся позже.

### Что такое очередь?

Когда запускается скрипт, Denizen создаёт **очередь (queue)** — конкретный запущенный экземпляр этого скрипта.

Каждая очередь:
- запускается, ждёт и завершается независимо от остальных;
- хранит собственный набор временных данных (определения, привязанный `<player>`, `<npc>`, контекстные теги);
- удаляется сразу после завершения.

### `/ex` и `/exs`

Попробуйте выполнить в игре подряд две команды:
1. `/ex define example <player.name>`
2. `/ex narrate <[example]>`

Во второй команде будет ошибка, потому что каждый `/ex` создаёт новую отдельную очередь.

![](images/queue_ex_fail.png)

А вот команда `/exs` (execute-sustained) сохраняет одну общую очередь между запусками:
1. `/exs define example <player.name>`
2. `/exs narrate <[example]>`

![](images/queue_exs_success.png)

### Пример скрипта

```dscript_green
queue_demo:
    type: task
    script:
    - define choice <util.random_decimal>
    - narrate "<queue.id> is an instance of <script.name> and chose <[choice]>"
    - wait 5s
    - narrate "<queue.id> remembers that it chose <[choice]>"
```

Запустите `/ex run queue_demo` дважды подряд — каждая очередь получит свой уникальный `<queue.id>`, своё случайное число и отсчитает 5 секунд независимо.

![](images/queue_demo_script.png)

### Ключевые свойства очередей

- **Изолированность:** разные запуски одного и того же скрипта не мешают друг другу, имеют свои `define`, `<player>`, `<npc>`, `<context.*>` и [save-аргумент](https://meta.denizenscript.com/Docs/Languages/the%20save%20argument).
- **Временность:** очереди не переживают перезапуск сервера. Если нужно запланировать запуск сквозь рестарт, используйте [`runlater`](https://meta.denizenscript.com/Docs/Commands/runlater).
- **Уникальные ID:** у каждой запущенной очереди уникальный идентификатор (не храните ссылки на очереди в долгосрочных флагах).
- **Выполнение без пауз и с паузами:** пока очередь не встретила `wait` или `~`-команду, она выполняется мгновенно за один тик. Как только встречается `wait`, очередь ставится на паузу и отдаёт управление серверу. В консоли при этом можно увидеть сообщение `Forcing queue ... into a timed queue...` — это нормальное поведение.
- **Не только из скриптов:** очереди также создаются командами `/ex`, `/exs`, а команда `inject` (см. [Параметры run/inject](/guides/basics/run-options)) выполняет команды прямо в текущей очереди.

### Отслеживание запущенной очереди

```dscript_green
start_a_queue:
    type: task
    script:
    - run wild_queue save:myqueue
    - while <entry[myqueue].created_queue.is_valid>:
        - narrate "Queue has <entry[myqueue].created_queue.determination.size> determinations thus far"
        - wait 1s
    - narrate "The queue finished and determined: <entry[myqueue].created_queue.determination.formatted>"

wild_queue:
    type: task
    script:
    - while true:
        - determine passively <util.random_boolean>
        - if <util.random_chance[20]>:
            - stop
        - wait 0.5s
```

Команда `run` сразу запускает `wild_queue` до первой паузы (`wait`) или завершения, после чего управление возвращается обратно в `start_a_queue`.

### Техническая документация

- [Команды ex и exs](https://meta.denizenscript.com/Docs/Languages/ex%20command)
- [Тип объекта QueueTag](https://meta.denizenscript.com/Docs/ObjectTypes/queuetag)
- [Теги QueueTag](https://meta.denizenscript.com/Docs/Tags/queuetag)
- [ScriptTag.queues](https://meta.denizenscript.com/Docs/Tags/ScriptTag.queues)
- [util.queues](https://meta.denizenscript.com/Docs/Tags/util.queues)
- [Команда runlater](https://meta.denizenscript.com/Docs/Commands/runlater)
- [Аргументы player и npc](https://meta.denizenscript.com/Docs/Languages/the%20player%20and%20npc%20arguments)
- [Аргумент save](https://meta.denizenscript.com/Docs/Languages/the%20save%20argument)
- [Waitable-команды](https://meta.denizenscript.com/Docs/Languages/waitable)

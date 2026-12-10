Процедуры (Procedure-скрипты)
-----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Основы процедур

**Procedure-скрипт** — это по сути собственный кастомный тег. Он позволяет вынести повторяющиеся вычисления в отдельный скрипт и вызывать его прямо внутри тегов.

#### Контейнер Procedure-скрипта

Процедура может принимать входные определения через ключ `definitions:` и **обязана** вернуть результат командой `determine`:

```dscript_green
surrounding_blocks:
    type: procedure
    definitions: center
    script:
    - repeat 3 as:x from:-1:
        - repeat 3 as:z from:-1:
            - define blocks:->:<[center].add[<[x]>,0,<[z]>]>
    # Процедура ОБЯЗАНА вернуть значение через determine.
    - determine <[blocks]>
```

#### Вызов через тег `proc`

```dscript_green
some_script:
    type: task
    script:
    # Получаем площадку 3x3 под ногами игрока
    - define locations <player.location.proc[surrounding_blocks]>
    # Показываем фейковый камень на 2 секунды
    - showfake <[locations]> stone d:2s
```

Варианты вызова процедуры:

1. Без входных параметров:

```dscript_blue
# Предполагается, что у 'my_procedure_script' вообще нет входных определений
- define my_value <proc[my_procedure_script]>
```

2. С несколькими параметрами через `.context[...]`:

```dscript_blue
# Предполагается, что у 'my_procedure_script' есть 3 входных определения
- define my_value <proc[my_procedure_script].context[apple|orange|lasagna]>
```

3. Сокращённая запись для первого параметра (`ObjectTag.proc`):

```dscript_blue
# Предполагается, что у 'my_procedure_script' есть 1 входное определение
- define fruit apple
- define my_value <[fruit].proc[my_procedure_script]>
```

Осторожно при передаче списка в `.context[...]`: обычный список через `|` распадётся на отдельные аргументы!

```dscript_blue
# Правильно: colors передаётся первым параметром целиком, далее 'apple' и '14'
- define my_value <[colors].proc[my_procedure_script].context[apple|14]>
```

```dscript_red
# Неправильно: список colors распадётся на 3 отдельных аргумента
- define my_value <proc[my_procedure_script].context[<[colors]>|apple|14]>
```

Подробнее об этой ловушке — в [Частых ошибках](/guides/troubleshooting/common-mistakes#взлом-объектов-плохая-идея).

### Task vs Procedure

#### Побочные эффекты

Процедуры **не должны** менять состояние мира (ставить блоки, спавнить мобов, менять флаги и т.д.). В процедуре обычно используются только `define`, `determine`, `if`, `foreach`/`repeat` и теги.

#### Возврат значения

`task` может не возвращать ничего, а `procedure` **всегда** возвращает значение. Сравните громоздкий вызов `task`:

```dscript_yellow
get_fruits:
    type: task
    definitions: message
    script:
    - determine <[message].split.filter[is_in[orange|apple|banana]]>

task_example:
    type: world
    events:
        on player chats:
        # Запускаем task, ждём его завершения (~) и сохраняем результат
        - ~run get_fruits def:<context.message> save:fruit_list
        # Из сохранённой очереди берём результат determine и случайный элемент
        - narrate "No way, I like <entry[fruit_list].created_queue.determination.first.random.if_null[nothing]> too!"
```

и чистый вызов `procedure`:

```dscript_green
get_fruits:
    type: procedure
    definitions: message
    script:
    - determine <[message].split.filter[is_in[orange|apple|banana]]>

proc_example:
    type: world
    events:
        on player chats:
        # Сразу вызываем процедуру как тег прямо внутри сообщения
        - narrate "No way, I like <context.message.proc[get_fruits].random.if_null[nothing]> too!"
```

#### Порядок выполнения и паузы

Процедура не может ждать (`wait`) и выполняется синхронно в момент раскрытия тега. Если вычисление занимает много времени, оно заморозит весь сервер. Долгие задачи лучше выносить в `task` с `~run`:

```dscript_blue
smooth_example:
    type: task
    script:
    - narrate "What's the millionth digit of pi? Hmm..."
    # Оператор ~ ждёт завершения задачи, но сервер продолжает работать без лагов
    # и обрабатывает остальные события и игроков.
    - ~run digit_of_pi def:1000000 save:digit
    - narrate "Ya, the millionth digit is <entry[digit].queue.determination.first>."
```

```dscript_red
laggy_example:
    type: task
    script:
    - narrate "What's the millionth digit of pi? Hmm..."
    # Сервер зависнет, пока процедура полностью не закончит вычисление для narrate.
    - narrate "Ya, the millionth digit is <proc[digit_of_pi].context[1000000]>."
```

### Когда что выбирать?

- **Task** — когда нужно что-то *сделать* в мире, ответ не обязателен или работа может занять время с `wait`.
- **Procedure** — когда нужно просто *вычислить* и вернуть значение без изменения мира прямо внутри тега.

### Техническая документация

- [Контейнеры Procedure-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/procedure%20script%20containers)
- [Тег proc](https://denizenm-meta.middlexen.dev/Docs/Tags/proc)
- [Тег proc.context](https://denizenm-meta.middlexen.dev/Docs/Tags/proc.context)
- [Тег ObjectTag.proc](https://denizenm-meta.middlexen.dev/Docs/Tags/objecttag.proc)
- [Команда determine](https://denizenm-meta.middlexen.dev/Docs/Commands/determine)

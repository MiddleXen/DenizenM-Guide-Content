Разговор с NPC: chat trigger
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Как это выглядит

С `chat trigger` игрок пишет NPC в обычный чат, а тот отвечает. Стражник у ворот спросит, хотите ли вы войти и сколько вам лет:

```dscript_green
guard_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - guard_interact

guard_interact:
    type: interact
    steps:
        start*:
            click trigger:
                script:
                - chat "Halt! Do you want to enter the castle?"
                - narrate "<&7>Say <element[<&a>yes].click_chat[yes]> <&7>or <element[<&c>no].click_chat[no]><&7>."
                - zap question 1m
        question:
            chat trigger:
                1:
                    trigger: /yes|sure/, I want to enter
                    script:
                    - chat "And how old are you?"
                    - zap age 1m
                2:
                    trigger: /no/, not today
                    script:
                    - chat "Then move along."
                    - zap *
                3:
                    trigger: /*/
                    script:
                    - chat "I asked a simple question. Yes or no?"
        age:
            chat trigger:
                1:
                    trigger: /regex:\d+/
                    script:
                    - if <context.keyword> < 16:
                        - chat "Only <context.keyword>? Too young."
                    - else:
                        - chat "<context.keyword>? Go on in."
                    - zap *
                2:
                    trigger: /*/
                    script:
                    - chat "That's not a number."
```

![](images/guard_chat.png)

Если шаги и `zap` вам незнакомы, сначала прочитайте про [interact-скрипты](/guides/npcs/interact-scripts).

### Что писать в `trigger`

Слово, которое должен сказать игрок, стоит между косыми чертами. Варианты проверяются по порядку, и срабатывает первый подходящий.

| Запись | Когда срабатывает |
|---|---|
| `/hello/` | В сообщении есть `hello` |
| `/yes\|sure/` | Есть любое из слов |
| `/strict:hello/` | Сообщение состоит только из `hello` |
| `/regex:\d+/` | Подошло регулярное выражение, здесь — любое число |
| `/*/` | Игрок написал что угодно |

Большие и маленькие буквы не различаются <span class="parens">(кроме `regex`)</span>.

Текст за косыми чертами — это то, как реплика игрока будет выглядеть в чате. Игрок пишет просто `sure`, а в чате появляется `You -> Guard: sure, I want to enter`.

Вариант `/*/` ставьте последним: он подходит всегда, и до следующих за ним очередь не дойдёт. И почти всегда он нужен. Без него игрок напишет что-то не то, NPC промолчит, и будет непонятно, сломан он или не расслышал.

#### Осторожно с короткими словами

Слово ищется в любом месте сообщения, даже внутри других слов. Поэтому `/no/` сработает и на `no`, и на `I don't know`, и на `snow`. Если это мешает, уточните, что вам нужно:

- `/strict:no/` — сообщение целиком состоит из `no`;
- `/regex:(?i)\b(no|nope)\b/` — где-то в сообщении есть отдельное слово `no` или `nope`. Часть `(?i)` включает поиск без учёта больших и маленьких букв, а `\b` означает границу слова.

### Что сказал игрок

- `<context.keyword>` — слово, на которое сработал триггер. Для `/regex:\d+/` это найденное число: из `I am 25` стражник взял `25`.
- `<context.message>` — всё сообщение целиком.

Помните, что это пишет игрок. Проверяйте значение, прежде чем им пользоваться, и [никогда не вычисляйте его через `.parsed`](/guides/advanced/parse-tag).

### Кнопки вместо набора текста

Печатать ответы игрокам лень. Тег `.click_chat[yes]` делает слово в чате кнопкой: нажатие на неё равносильно тому, что игрок сам написал `yes` стоящему рядом NPC. Так сделаны `yes` и `no` в примере.

> **В DenizenM:** это работает сразу. Кнопке нужно право `denizen.clickable`, и в DenizenM оно по умолчанию есть у всех игроков. В обычном Denizen его нужно выдать через плагин прав.

### Почему NPC не слышит

Обычный чат не должен случайно попадать к NPC, поэтому для ответа нужно, чтобы игрок:

- стоял не дальше 3 блоков от NPC;
- смотрел в его сторону;
- видел его, а не стоял за стеной.

Если что-то не выполнено, сообщение уйдёт в общий чат как обычно. Туда же оно уйдёт, если на текущем шаге нет `chat trigger`.

Расстояние меняется в `on assignment`: `- trigger name:chat state:true radius:5`. Слишком большим его не делайте, иначе NPC начнёт встревать в чужие разговоры. Остальные условия задаются в [конфиге](/guides/background/config), в разделе `Triggers.Chat`.

### Техническая документация

- [Chat trigger](https://denizenm-meta.middlexen.dev/Docs/Languages/chat%20triggers)
- [Тег click_chat](https://denizenm-meta.middlexen.dev/Docs/Tags/elementtag.click_chat)
- [Команда trigger](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)

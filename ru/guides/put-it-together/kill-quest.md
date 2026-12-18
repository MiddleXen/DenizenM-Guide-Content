Квест на убийство мобов
-----------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что получится

Фермер просит убить пять зомби. Игрок соглашается, идёт охотиться и видит счётчик над хотбаром. Вернувшись, он получает алмаз, а повторить квест можно только через сутки.

Здесь собрано вместе почти всё из предыдущих разделов, поэтому сначала стоит пройти:

- [Assignment-скрипты](/guides/npcs/assignment-scripts) и [interact-скрипты](/guides/npcs/interact-scripts);
- [Chat trigger](/guides/npcs/chat-trigger);
- [Флаги](/guides/basics/flags) и [world-скрипты](/guides/first-steps/world-script).

Квест строится по шагам, и каждый шаг ниже — отдельный кусок одного скрипта. Целиком он приведён в конце страницы.

### План

Прежде чем писать код, стоит разложить квест на состояния. Для каждого игрока фермер находится в одном из трёх:

1. **`offer`** — фермер предлагает работу. Это шаг по умолчанию.
2. **`answer`** — фермер задал вопрос и ждёт «да» или «нет».
3. **`hunting`** — игрок взял квест. Клик по фермеру показывает, сколько ещё осталось, или выдаёт награду.

Шаги interact-скрипта хранятся для каждого игрока отдельно, поэтому один фермер может одновременно ждать ответа от одного игрока и выдавать награду другому.

Убитых зомби будем считать во флаге игрока `zombie_quest_kills`. Пока этот флаг есть, игрок на квесте.

### Шаг 1. NPC

Assignment-скрипт включает два нужных триггера и подключает interact-скрипт:

```dscript_green
farmer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - farmer_interact
```

Создайте NPC и назначьте ему скрипт:

```
/npc create Farmer
/npc assignment --set farmer_assignment
```

### Шаг 2. Предложение

```dscript_green
offer*:
    click trigger:
        script:
        - if <player.has_flag[zombie_quest_cooldown]>:
            - chat "Thanks again! Come back in <player.flag_expiration[zombie_quest_cooldown].from_now.formatted>."
            - stop
        - if <player.has_flag[farmer_talking]>:
            - stop
        - flag <player> farmer_talking expire:10s
        - chat "Zombies break into my farm every night."
        - wait 2s
        - chat "Kill five of them, and I'll pay you a diamond. Deal?"
        - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
        - flag <player> farmer_talking:!
        - zap answer 1m
```

Разберём по порядку.

**Перерыв между квестами.** После награды игрок получает флаг `zombie_quest_cooldown` на сутки. Пока он есть, фермер говорит, сколько ещё ждать, и на этом всё заканчивается. Тег `flag_expiration` возвращает момент, когда флаг исчезнет, а `.from_now.formatted` превращает его в понятное `23h 59m`.

**Защита от лишних кликов.** Между репликами стоит `wait 2s`. Если за эти две секунды игрок кликнет ещё раз, скрипт запустится второй раз параллельно, и реплики перемешаются. Поэтому на время разговора ставим флаг `farmer_talking` и в начале проверяем его. `expire:10s` нужен на случай, если скрипт оборвётся на середине: флаг всё равно исчезнет сам.

<span class="parens">Есть ещё команда `engage`, которая делает то же самое короче. Но она занимает NPC сразу для всех игроков, а флаг — только для одного.</span>

**Кнопки.** `.click_chat[yes]` превращает слово в кнопку: нажать её — всё равно что написать `yes` в чат.

**Переход.** `zap answer 1m` переводит игрока на шаг `answer`. Через минуту без ответа он сам вернётся на `offer`, чтобы фермер не ждал вечно.

![](images/zombie_offer.png)

### Шаг 3. Ответ

```dscript_green
answer:
    chat trigger:
        1:
            trigger: /Yes/, I'll do it.
            script:
            - flag <player> zombie_quest_kills:0
            - chat "Great! Come back when it's done."
            - narrate "<gray>Quest started: kill 5 zombies."
            - zap hunting
        2:
            trigger: /regex:(?i)\b(no|nope)\b/, not today.
            script:
            - chat "Shame. Ask me if you change your mind."
            - zap *
```

Строка после ключевого слова — это то, что игрок «скажет» в чате. Если он написал `yes` или нажал кнопку, в чате появится `You -> Farmer: Yes, I'll do it.`

Для «нет» использовано регулярное выражение. Простое `/No/` сработало бы и на `I know` — подробности на странице про [chat trigger](/guides/npcs/chat-trigger).

Согласившемуся игроку ставим счётчик `zombie_quest_kills:0` и переводим его на шаг `hunting`. Время у `zap` здесь не указано: квест не должен сам отмениться, пока игрок охотится.

### Шаг 4. Счётчик

Убийство зомби — это событие мира, а не клик по NPC, поэтому для него нужен отдельный world-скрипт:

```dscript_green
zombie_quest_events:
    type: world
    events:
        after player kills zombie flagged:zombie_quest_kills:
        - if <player.flag[zombie_quest_kills]> >= 5:
            - stop
        - flag <player> zombie_quest_kills:++
        - define kills <player.flag[zombie_quest_kills]>
        - actionbar "<gray>Zombies: <white><[kills]>/5"
        - if <[kills]> == 5:
            - narrate "<green>Done! Go back to the farmer for your reward."
```

Переключатель `flagged:zombie_quest_kills` пропускает только игроков на квесте. Остальные могут убивать зомби сколько угодно, скрипт даже не запустится.

`flag <player> zombie_quest_kills:++` прибавляет единицу. Проверка в начале не даёт счётчику уйти дальше пяти, а `actionbar` показывает прогресс над хотбаром:

![](images/zombie_progress.png)

Событие начинается с `after`, а не с `on`. Отменять убийство не нужно, а `after` срабатывает, когда зомби уже точно мёртв.

### Шаг 5. Награда

```dscript_green
hunting:
    click trigger:
        script:
        - define kills <player.flag[zombie_quest_kills].if_null[0]>
        - if <[kills]> < 5:
            - chat "That's <[kills]> of 5. Keep going!"
            - stop
        - flag <player> zombie_quest_kills:!
        - give diamond
        - chat "Five zombies! Here's your diamond."
        - flag <player> zombie_quest_cooldown expire:1d
        - zap *
```

Если зомби меньше пяти, фермер говорит, сколько уже есть. `if_null[0]` защищает от случая, когда флага по какой-то причине нет.

Если пять набралось, убираем счётчик, выдаём алмаз, ставим перерыв на сутки и через `zap *` возвращаем игрока на шаг по умолчанию. Через сутки квест можно будет взять снова.

### Скрипт целиком

```dscript_green
farmer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - farmer_interact

farmer_interact:
    type: interact
    steps:
        offer*:
            click trigger:
                script:
                - if <player.has_flag[zombie_quest_cooldown]>:
                    - chat "Thanks again! Come back in <player.flag_expiration[zombie_quest_cooldown].from_now.formatted>."
                    - stop
                - if <player.has_flag[farmer_talking]>:
                    - stop
                - flag <player> farmer_talking expire:10s
                - chat "Zombies break into my farm every night."
                - wait 2s
                - chat "Kill five of them, and I'll pay you a diamond. Deal?"
                - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
                - flag <player> farmer_talking:!
                - zap answer 1m
        answer:
            chat trigger:
                1:
                    trigger: /Yes/, I'll do it.
                    script:
                    - flag <player> zombie_quest_kills:0
                    - chat "Great! Come back when it's done."
                    - narrate "<gray>Quest started: kill 5 zombies."
                    - zap hunting
                2:
                    trigger: /regex:(?i)\b(no|nope)\b/, not today.
                    script:
                    - chat "Shame. Ask me if you change your mind."
                    - zap *
        hunting:
            click trigger:
                script:
                - define kills <player.flag[zombie_quest_kills].if_null[0]>
                - if <[kills]> < 5:
                    - chat "That's <[kills]> of 5. Keep going!"
                    - stop
                - flag <player> zombie_quest_kills:!
                - give diamond
                - chat "Five zombies! Here's your diamond."
                - flag <player> zombie_quest_cooldown expire:1d
                - zap *

zombie_quest_events:
    type: world
    events:
        after player kills zombie flagged:zombie_quest_kills:
        - if <player.flag[zombie_quest_kills]> >= 5:
            - stop
        - flag <player> zombie_quest_kills:++
        - define kills <player.flag[zombie_quest_kills]>
        - actionbar "<gray>Zombies: <white><[kills]>/5"
        - if <[kills]> == 5:
            - narrate "<green>Done! Go back to the farmer for your reward."
```

### Как проверить

1. Создайте NPC и назначьте скрипт, как в шаге 1.
2. Нажмите на фермера и согласитесь.
3. Призовите зомби командой `/summon zombie` и убейте пять штук. Проще всего в творческом режиме.
4. Вернитесь к фермеру за алмазом.

Чтобы пройти квест ещё раз без ожидания, снимите перерыв: `/ex flag <player> zombie_quest_cooldown:!`.

Если что-то не работает, включите отладку и посмотрите, что пишет консоль, как описано в разделе [Как решать проблемы](/guides/first-steps/problem-solving).

### Что можно добавить

- **Других мобов.** Замените `zombie` в событии на `skeleton` или `zombie|husk`, чтобы засчитывались оба вида.
- **Число из одного места.** Пятёрка встречается в скрипте несколько раз. Если записать её один раз в определение или во флаг сервера, менять сложность станет проще.
- **Отказ от квеста.** Добавьте на шаг `hunting` chat trigger на `/regex:(?i)\bquit\b/`, который снимает флаг и делает `zap *`.

### Техническая документация

- [Команда zap](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)
- [Событие entity kills entity](https://denizenm-meta.middlexen.dev/Docs/Events/entity%20killed)
- [Команда flag](https://denizenm-meta.middlexen.dev/Docs/Commands/flag)
- [Команда actionbar](https://denizenm-meta.middlexen.dev/Docs/Commands/actionbar)

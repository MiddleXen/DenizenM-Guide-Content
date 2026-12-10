Квест на убийство мобов (Частично)
----------------------------------

**TODO: Добавить заметку об обязательных разделах перед началом.**

**TODO: Написать пошаговое руководство по созданию NPC-квеста на убийство мобов.**

### Старая видеоверсия

Вы всё ещё можете посмотреть [старый видеоурок](https://one.denizenscript.com/denizen/vids/Putting%20It%20Together:%20A%20Kill%20Quest), однако имейте в виду, что часть его приёмов устарела — особенно теги флагов. Перед просмотром загляните в список [Изменения со времён видеоуроков](/guides/troubleshooting/updates-since-videos).

### Пример скрипта

Подробная статья пока не написана, однако ниже приведён готовый скрипт с подробными поясняющими комментариями, показывающий один из способов реализации NPC-квеста на убийство мобов.

Этот пример предполагает **современный конфиг Denizen** (`plugins/Denizen/config.yml`, созданный после июня 2021 года, Release 1743+). Если у вас более старый конфиг, можно:
- Вариант A: удалить `config.yml` и перезапустить сервер, чтобы Denizen сгенерировал новый.
- Вариант B: открыть `config.yml`, найти `Queue speed: 0.5s` в секции `Interact:`, заменить `0.5s` на `instant` и выполнить `/denizen reload config`.

Скрипт готов к запуску: скопируйте его на сервер и назначьте NPC командой `/npc assign --set npc_killquest` или `/ex assignment set npc_killquest`. После этого его можно настраивать под себя и изучать как образец.

Возможно, его будет удобнее читать в [редакторе скриптов](/guides/first-steps/script-editor), чем на этой веб-странице.

```dscript_green
# Основной assignment-скрипт, который назначается NPC
npc_killquest:
    type: assignment
    actions:
        on assignment:
        # Включаем оба триггера, которые будут использоваться
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    # Подключаем interact-скрипт ниже
    - npc_killquest_interact

# Альтернативный формат сообщений NPC, если не нравится стандартный 'chat'
# Если делаете несколько NPC по этому шаблону, format-скрипты нужны всего *один раз* (если формат одинаковый)
cchat:
    type: format
    format: <&b><npc.name> <&f>to you<&co> <&2><[text]>

# Простой и аккуратный формат для подсказок, выдаваемых игроку от скрипта, а не от лица NPC
# (Внеигровое пояснение к тому, что сказал NPC в диалоге).
instruction_format:
    type: format
    # Светло-серый + курсив
    # Также можно написать как <gray><italic>
    format: <&7><&o>[<[text]><&7><&o>]

npc_killquest_interact:
    type: interact
    steps:
        # Шаг по умолчанию: ждём взаимодействия с игроком
        waiting*:
            # Первое взаимодействие с NPC — обычный клик ПКМ по нему
            click trigger:
                script:
                # Пример защиты от спама (engage) для каждого игрока через флаг
                # Engage не даёт игроку спамить кликами по NPC и ломать логику диалога.
                # Игрок вынужден дождаться завершения текущего диалога перед следующим кликом.
                # Работает через проверку has_flag в начале и установку/снятие флага до и после пауз (wait).
                - if <player.has_flag[npc_engaged]>:
                    - stop
                # Проверяем кулдаун ДО установки флага engage, чтобы не пришлось снимать его перед stop
                - if <player.has_flag[kill_zombie_quest_cooldown]>:
                    # Кулдаун можно сделать шагом или командой cooldown, но флаг позволяет удобно показать игроку оставшееся время.
                    - narrate format:instruction_format "You can repeat this quest in <player.flag_expiration[kill_zombie_quest_cooldown].from_now.formatted>."
                    # Если бы проверка была после engage, снятие флага нужно было бы поставить прямо перед stop.
                    - stop
                # Ставим флаг engage на 1 минуту: либо скрипт сам его снимет, либо он исчезнет сам при сбое
                - flag player npc_engaged expire:1m
                # Как альтернатива флагам игрока — встроенные команды engage/disengage на всего NPC:
                # их писать короче, но они блокируют NPC сразу для всех игроков на сервере
                #- engage
                - narrate format:cchat "Hello there. Would you care for a special prize?"
                - wait 5t
                - narrate format:cchat "If so, you can kill 5 zombies for me."
                - wait 5t
                - narrate format:cchat "Will you accept this request?"
                - wait 5t
                # Игрок может написать 'yes' или 'no' в чат вручную ЛИБО нажать на слово в чате
                - narrate format:instruction_format "Type <&b><&o><element[Yes].click_chat[yes]><&7><&o> or <&b><&o><element[No].click_chat[no]>"
                # Переводим шаг (zap) на этап ожидания ответа в чате. Лимит 5 минут — если игрок убежит и вернётся позже, NPC не будет вечно ждать ответа.
                - zap accept_question 5m
                - flag player npc_engaged:!
                #- disengage
        # Второй шаг: активен только пока NPC ждёт ответа на вопрос из click trigger
        accept_question:
            chat trigger:
                1:
                    # Основной chat trigger: если игрок отвечает yes, квест начинается
                    trigger: "/Yes/ I accept the quest"
                    script:
                    - if <player.has_flag[npc_engaged]>:
                        - stop
                    - flag player npc_engaged expire:1m
                    #- engage
                    - narrate format:cchat "Okay great!"
                    - wait 5t
                    - narrate format:instruction_format "Kill 5 zombies!"
                    # Запускаем флаг-счётчик с нуля (зомби ещё не убиты).
                    - flag player kill_zombie_quest_count:0
                    # Переходим на шаг завершения квеста и закрепляем его (без тайм-аута).
                    - zap finish_quest
                    - flag player npc_engaged:!
                    #- disengage
                2:
                    # Хотя это не обязательно, добавим обработку отказа 'no' с возвратом на начальный шаг
                    trigger: "/No/ I don't"
                    script:
                    - if <player.has_flag[npc_engaged]>:
                        - stop
                    # Однообразные фразы быстро надоедают игрокам.
                    # Случайный выбор реплик делает диалоги NPC живее
                    - random:
                        - narrate format:cchat "Okay screw off!"
                        - narrate format:cchat "Okay then."
                        - narrate format:cchat "Screw you then!"
                    # Игрок отказался — возвращаемся на шаг по умолчанию.
                    - zap *
        # Третий шаг: доступно только нажатие, игрок остаётся здесь, пока не выполнит квест
        finish_quest:
            click trigger:
                script:
                # Здесь нет задержек (wait), поэтому engage не требуется.
                # Если квест отмечен как завершённый — выдаём награду.
                - if <player.has_flag[kill_zombie_quest_complete]>:
                    - narrate format:cchat "Great work! Here's your reward!"
                    - give diamond
                    # Удаляем флаг завершения и ставим кулдаун на 24 часа
                    - flag player kill_zombie_quest_complete:!
                    - flag player kill_zombie_quest_cooldown expire:24h
                    # Возвращаемся на начальный шаг, чтобы квест можно было повторить после кулдауна.
                    - zap *
                - else:
                    # Иначе NPC просто напоминает о незавершённом задании.
                    - random:
                        - narrate format:cchat "You killed those zombies yet?"
                        - narrate format:cchat "I'm still waiting on the zombies."
                        - narrate format:cchat "Are you gonna kill those zombies or what?"

killquest_zombie_world:
    type: world
    events:
        # Слушаем событие убийства зомби игроком
        # Событие срабатывает только при наличии флага-счётчика
        after player kills zombie flagged:kill_zombie_quest_count:
        # После убийства увеличиваем счётчик на 1
        - flag player kill_zombie_quest_count:++
        # Как только счётчик достиг 5 — квест выполнен!
        - if <player.flag[kill_zombie_quest_count]> == 5:
            - narrate format:instruction_format "Zombie Quest Complete: Return to the NPC"
            # Удаляем счётчик (чтобы он не считал дальше) и ставим флаг готовности награды
            - flag player kill_zombie_quest_count:!
            # Вместо флага можно было бы использовать '- zap npc_killquest_interact quest_completed' и отдельный шаг.
            # Вариант с флагом и if/else выбран для демонстрации разных подходов.
            - flag player kill_zombie_quest_complete
```

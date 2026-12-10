Квест на доставку предмета (Частично)
-------------------------------------

**TODO: Добавить заметку об обязательных разделах перед началом.**

**TODO: Написать пошаговое руководство по созданию NPC-квеста на получение и доставку предмета.**

### Пример скрипта

Подробная статья пока не написана, однако ниже приведён рабочий скрипт с подробными поясняющими комментариями, показывающий реализацию NPC-квеста «принеси предмет».

Этот пример предполагает **современный конфиг Denizen** (`plugins/Denizen/config.yml`, созданный после ноября 2021 года, Release 1750+). Если у вас более старый конфиг, можно:
- Вариант A: удалить `config.yml` и перезапустить сервер, чтобы Denizen создал новый.
- Вариант B: открыть `config.yml`, найти `Queue speed: 0.5s` в секции `Interact:`, заменить `0.5s` на `instant` и выполнить `/denizen reload config`.

Скрипт можно сразу скопировать на сервер и назначить двум NPC командами из комментария в начале файла. Далее вы сможете изменить его под свои задачи или разобрать как учебный пример.

Возможно, его будет удобнее читать в [редакторе скриптов](/guides/first-steps/script-editor), чем на этой странице.

Также доступна [ссылка на скрипт на Pastebin](https://paste.denizenscript.com/View/89670).

```dscript_green
# | Как использовать этот скрипт:
# /npc create Questy McQuestface
# /npc assignment --set item_questgiver_assign
# Затем перейдите в локацию назначения
# /npc create Thiefy McThiefface
# /npc assignment --set item_quest_goal_assign
# Для начала можно просто скопировать скрипт и заменить детали (название предмета, реплики и т.д.)
# Если делаете несколько таких квестов, обязательно переименуйте каждый контейнер скрипта
# Если при тестировании нужно вручную сбросить кулдаун, выполните:
# /ex zap item_questgiver_interact *
# После завершения тестов не забудьте добавить 'debug: false' в каждый контейнер.



# Сначала объявляем кастомный предмет для квеста
my_item_quest_item:
    type: item
    # Лучше выбрать предмет, который игрок не захочет присвоить себе
    material: golden_hoe
    # Делаем его внешний вид значимым
    display name: <&b><bold>Priceless Heirloom
    lore:
    - <&7>Questy McQuestface's priceless family heirloom.
    - <&6>[Must Return To Quest Town]
    # Можно выдать бесполезное зачарование и скрыть его, чтобы предмет просто светился
    enchantments:
    - lure:1
    mechanisms:
        hides: all

# Теперь создаём assignment и interact скрипты для квестодателя — NPC, которому нужно вернуть предмет
item_questgiver_assign:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:10
    interact scripts:
    - item_questgiver_interact

item_questgiver_interact:
    type: interact
    steps:
        # Шаг по умолчанию: предлагаем квест проходящим мимо игрокам
        default*:
            # Сначала приветствуем игрока, когда он подходит ближе
            proximity trigger:
                entry:
                    script:
                    - chat "Hey! Over here! I need help!"
            click trigger:
                script:
                - chat "Hi <player.name>! Can you help me? I lost my valuable item!"
                # Используем click_chat для удобного ответа в чат и on_hover, чтобы было видно, что текст кликабельный
                - narrate "<&7>[<element[<&b>Yes I accept].click_chat[yes].on_hover[Click to start quest]> or <element[<&b>No not right now].click_chat[no].on_hover[Click to refuse quest]>]"
                # Переходим на шаг принятия квеста с ограничением времени (если игрок бездействует 5 минут — сброс на default)
                - zap wait_for_accept 5m
        # После клика по NPC этот шаг даёт игроку принять или отклонить квест
        wait_for_accept:
            # Если игрок молчит и снова кликает по NPC...
            click trigger:
                script:
                - chat "... Well? Yes or no?!"
                # Дублируем строку narrate.
                # В крупных проектах лучше вынести её в task-скрипт или data-ключ, но для одного повтора проще скопировать.
                - narrate "<&7>[<element[<&b>Yes I accept].click_chat[yes].on_hover[Click to start quest]> or <element[<&b>No not right now].click_chat[no].on_hover[Click to refuse quest]>]"
            chat trigger:
                1:
                    # Если игрок отвечает «да»...
                    trigger: /Yes/ I accept
                    script:
                    # Рассказываем условия квеста
                    - chat "Great! Thiefy McThiefface has my item over in Destination Townshiplandplaceville."
                    - chat "It's a priceless family heirloom and I need it returned! I'll reward you well!"
                    - narrate "<&7>[Quest <&b><bold>Priceless Example Quest Of Generations<&7> accepted. Travel to Destination Townshiplandplaceville and speak to Thiefy McThiefface.]"
                    # Переключаем второго NPC (целевого) на нужный шаг для активного квеста
                    - zap item_quest_goal_interact can_give_item
                    # Переводим текущего NPC в режим ожидания возврата предмета
                    - zap wait_for_return
                2:
                    # Игрок также может отказаться...
                    trigger: /No/ not right now
                    script:
                    - chat "Okay. Maybe somebody more cool and heroic than you will do my quest for me."
                    - narrate "<&7>[Quest refused]"
                    - zap *
            # Если игрок просто ушёл после клика, сбрасываем шаг на default
            proximity trigger:
                exit:
                    script:
                    - chat "Wow! Rude! Not even a simple 'no'? :("
                    - narrate "<&7>[Quest refused]"
                    - zap *
        # Этот шаг обрабатывает ситуацию, когда квест уже взят, но предмет ещё не возвращён
        wait_for_return:
            click trigger:
                # Если предмет у игрока в руке,
                1:
                    trigger: my_item_quest_item
                    script:
                    # Благодарим игрока и забираем предмет
                    - chat "Wow! My heirloom!"
                    - take item:my_item_quest_item
                    - narrate "<&7>[<&b><bold>Priceless Family Heirloom<&7> removed]"
                    - chat "Thank you adventurer! Here's your reward!"
                    # Показываем красивое уведомление (toast), чтобы завершение квеста ощущалось приятно
                    - toast "Quest Complete: <&b><bold>Priceless Example Quest Of Generations" icon:my_item_quest_item
                    # Выдаём награду — в этом примере опыт (можно заменить на деньги или предмет)
                    - give xp quantity:1000
                    - narrate "<&7>[Got <&b>1000 XP<&7>]"
                    # Переходим на шаг кулдауна 'on_cooldown'. По истечении 3 дней игрок автоматически вернётся на default.
                    - narrate "<&7>[Quest <&b><bold>Priceless Example Quest Of Generations<&7> complete. May be repeated in 3 days.]"
                    - zap on_cooldown 3d
                    # TODO: Продумайте, что делать, если игрок потеряет предмет: запретить выброс через world-скрипт, добавить таймер сброса или выдавать заново?
                2:
                    # Если предмета у игрока нет,
                    script:
                    - chat "Well? Where is it!?"
                    # Напоминаем цель квеста
                    - narrate "<&7>[Travel to Destination Townshiplandplaceville and speak to Thiefy McThiefface.]"
        # Шаг ожидания окончания кулдауна
        on_cooldown:
            click trigger:
                script:
                # Сообщаем игроку, что квест ещё на кулдауне, чтобы не было путаницы
                - narrate "Thanks for returning my item :D"
                - narrate "<&7>[You may repeat this quest after <&b><script.step_expiration.from_now.formatted><&7>]"

# Теперь создаём assignment и interact скрипты для второго NPC — того, у которого нужно забрать предмет
item_quest_goal_assign:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
    interact scripts:
    - item_quest_goal_interact

item_quest_goal_interact:
    type: interact
    steps:
        # Шаг по умолчанию: если игрок не на квесте — прогоняем его
        default*:
            click trigger:
                script:
                - chat "Who are you? What do you want?"
        # Шаг для игроков с активным квестом при первом обращении к этому NPC
        can_give_item:
            click trigger:
                script:
                # Даём игроку варианты ответа
                - chat "Questy McQuestface sent you, didn't he?"
                - narrate "<&7>[<element[<&b>Yes, give me his item back now!].click_chat[yes].on_hover[Click here to advance quest]> or <element[<&b>No I don't know what you're talking about].click_chat[no].on_hover[Don't click this]><&7>]"
                # Осторожно: не ставьте здесь таймер на zap, иначе шаг сбросится обратно в default, что сломает квест.
                - zap give_item
        # Шаг разговора с NPC для получения предмета
        give_item:
            click trigger:
                script:
                # Та же идея, что и в click trigger шага wait_for_accept выше
                - narrate "<&7>[<element[<&b>Yes, give me his item back now!].click_chat[yes].on_hover[Click here to advance quest]> or <element[<&b>No I don't know what you're talking about].click_chat[no].on_hover[Don't click this]><&7>]"
            chat trigger:
                1:
                    trigger: /Yes/ I can take it back
                    script:
                    - chat "Oh dang okay fine take it i didn't even want it anyway"
                    - give my_item_quest_item
                    - narrate "<&7>[Return the <&b><bold>Priceless Family Heirloom<&7> to Questy McQuestface]"
                    # Переходим на шаг ожидания на случай повторных кликов по этому NPC
                    # Здесь таймер безопасен: через час шаг вернётся в default
                    - zap please_return_it 1h
                2:
                    # Иногда полезно оставить вариант «нет», даже если он ни к чему не ведёт
                    trigger: /No/ I don't know what you're talking about
                    script:
                    - chat "... oh okay go away then"
                    - zap can_give_item
        # Шаг для игроков, которые уже забрали предмет, но продолжают кликать по NPC
        please_return_it:
            click trigger:
                script:
                - chat "Well?! You got your heirloom! Go away!"
```

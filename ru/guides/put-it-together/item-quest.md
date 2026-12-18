Квест на доставку предмета
--------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что получится

У старейшины деревни вор украл семейную реликвию. Игрок соглашается помочь, находит вора, забирает у него реликвию и приносит обратно. В награду он получает пять изумрудов, а повторить квест можно через три дня.

От [квеста на убийство мобов](/guides/put-it-together/kill-quest) этот отличается тем, что в нём два NPC, и один меняет поведение другого. Ещё здесь появляются свой предмет и proximity trigger. Если что-то из этого незнакомо, загляните сначала в разделы:

- [Свои предметы](/guides/basics/custom-items);
- [Interact-скрипты](/guides/npcs/interact-scripts), [chat trigger](/guides/npcs/chat-trigger) и [proximity trigger](/guides/npcs/proximity-trigger).

Весь скрипт приведён в конце страницы.

### План

Для каждого игрока у старейшины четыре шага:

1. **`offer`** — предлагает квест. Шаг по умолчанию.
2. **`answer`** — ждёт ответа.
3. **`waiting`** — квест взят, старейшина ждёт реликвию.
4. **`done`** — квест выполнен, идёт перерыв.

У вора три шага:

1. **`idle`** — прогоняет всех. Шаг по умолчанию.
2. **`has_quest`** — игрок пришёл от старейшины, вор отдаёт реликвию.
3. **`gave_item`** — реликвия уже отдана.

Флаги тут не нужны: где игрок находится в квесте, видно по шагам. Главный трюк — старейшина сам переключает шаг вора, когда игрок соглашается.

### Шаг 1. Реликвия

Сначала опишем предмет, за которым игрок пойдёт:

```dscript_green
heirloom:
    type: item
    material: golden_hoe
    display name: <aqua><bold>Family Heirloom
    lore:
    - <gray>The village elder's family heirloom.
    - <gold>Bring it back to the elder.
    enchantments:
    - lure:1
    mechanisms:
        hides: all
```

Золотая мотыга выбрана потому, что её вряд ли захочется оставить себе. Зачарование `lure` бесполезно на мотыге, но благодаря ему предмет светится. Механизм `hides: all` прячет строку с зачарованием, и остаётся только свечение.

### Шаг 2. Старейшина: предложение

```dscript_green
elder_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:6
    interact scripts:
    - elder_interact
```

Кроме click и chat здесь включён proximity trigger с радиусом 6 блоков: старейшина окликает тех, кто проходит мимо.

```dscript_green
offer*:
    proximity trigger:
        entry:
            script:
            - chat "Hey, you! Over here! I need help!"
    click trigger:
        script:
        - chat "A thief took my family heirloom. Will you get it back?"
        - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
        - zap answer 2m
```

`entry` срабатывает, когда игрок входит в радиус. Клик задаёт вопрос, показывает кнопки и на две минуты переводит игрока на шаг `answer`.

### Шаг 3. Ответ

```dscript_green
answer:
    chat trigger:
        1:
            trigger: /Yes/, I'll find it.
            script:
            - chat "Thank you! The thief hides by the old well."
            - narrate "<gray>Quest started: get the heirloom back from the thief."
            - zap thief_interact has_quest
            - zap waiting
        2:
            trigger: /regex:(?i)\b(no|nope)\b/, too dangerous.
            script:
            - chat "I understand. It's dangerous."
            - zap *
    proximity trigger:
        exit:
            script:
            - chat "Not even a simple 'no'?"
            - zap *
```

Самое важное здесь — строка `zap thief_interact has_quest`. Если указать в `zap` имя скрипта, шаг переключается в другом interact-скрипте, а не в текущем. Шаги хранятся для каждого игрока отдельно, поэтому вор начнёт по-другому разговаривать только с этим игроком.

Ещё здесь есть `proximity trigger` с `exit`: если игрок молча ушёл, старейшина обижается и возвращает его на шаг `offer`. Этот триггер работает только на шаге `answer`, поэтому на других шагах уход игрока ничего не делает.

![](images/heirloom_accept.png)

### Шаг 4. Вор

```dscript_green
thief_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - thief_interact

thief_interact:
    type: interact
    steps:
        idle*:
            click trigger:
                script:
                - chat "What are you looking at?"
        has_quest:
            click trigger:
                script:
                - chat "The old man sent you, didn't he? Fine, take this junk."
                - give heirloom
                - narrate "<gray>Bring the heirloom back to the elder."
                - zap gave_item
        gave_item:
            click trigger:
                script:
                - if <player.inventory.contains_item[heirloom]>:
                    - chat "You got what you came for. Go away!"
                    - stop
                - chat "Lost it already? Here, and don't come back."
                - give heirloom

```

По умолчанию вор грубит. На шаге `has_quest` он отдаёт реликвию и переходит на `gave_item`.

На `gave_item` он проверяет, есть ли у игрока реликвия. Если игрок её выбросил или потерял, вор отдаст новую. Без этого квест мог бы застрять навсегда: старейшина ждёт предмет, а взять его больше негде.

### Шаг 5. Возвращение

```dscript_green
waiting:
    click trigger:
        1:
            trigger: heirloom
            script:
            - take iteminhand
            - chat "My heirloom! I can't thank you enough."
            - give emerald quantity:5
            - toast "Quest complete: The Family Heirloom" icon:heirloom
            - zap thief_interact idle
            - zap done 3d
        2:
            script:
            - chat "Did you find the thief? He hides by the old well."
```

Первый вариант срабатывает, если у игрока в руке реликвия: в `trigger` записано имя item-скрипта. Тогда `take iteminhand` забирает её, игрок получает изумруды, а `toast` показывает в углу экрана уведомление, как у достижений.

Второй вариант без `trigger` срабатывает во всех остальных случаях и напоминает, куда идти.

![](images/heirloom_return.png)

После награды вор возвращается на шаг `idle`, иначе у него можно было бы бесконечно брать реликвии. Старейшина переходит на `done` на три дня.

### Шаг 6. Перерыв

```dscript_green
done:
    click trigger:
        script:
        - chat "Thank you again, <player.name>."
        - narrate "<gray>You can repeat this quest in <script.step_expiration.from_now.formatted>."
```

`<script.step_expiration>` возвращает момент, когда закончится время на текущем шаге. Через три дня `zap` сам вернёт игрока на `offer`, и квест можно будет взять снова.

### Скрипт целиком

```dscript_green
heirloom:
    type: item
    material: golden_hoe
    display name: <aqua><bold>Family Heirloom
    lore:
    - <gray>The village elder's family heirloom.
    - <gold>Bring it back to the elder.
    enchantments:
    - lure:1
    mechanisms:
        hides: all

elder_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
        - trigger name:chat state:true
        - trigger name:proximity state:true radius:6
    interact scripts:
    - elder_interact

elder_interact:
    type: interact
    steps:
        offer*:
            proximity trigger:
                entry:
                    script:
                    - chat "Hey, you! Over here! I need help!"
            click trigger:
                script:
                - chat "A thief took my family heirloom. Will you get it back?"
                - narrate "<gray>Answer: <element[<green>[Yes]].click_chat[yes]> <element[<red>[No]].click_chat[no]>"
                - zap answer 2m
        answer:
            chat trigger:
                1:
                    trigger: /Yes/, I'll find it.
                    script:
                    - chat "Thank you! The thief hides by the old well."
                    - narrate "<gray>Quest started: get the heirloom back from the thief."
                    - zap thief_interact has_quest
                    - zap waiting
                2:
                    trigger: /regex:(?i)\b(no|nope)\b/, too dangerous.
                    script:
                    - chat "I understand. It's dangerous."
                    - zap *
            proximity trigger:
                exit:
                    script:
                    - chat "Not even a simple 'no'?"
                    - zap *
        waiting:
            click trigger:
                1:
                    trigger: heirloom
                    script:
                    - take iteminhand
                    - chat "My heirloom! I can't thank you enough."
                    - give emerald quantity:5
                    - toast "Quest complete: The Family Heirloom" icon:heirloom
                    - zap thief_interact idle
                    - zap done 3d
                2:
                    script:
                    - chat "Did you find the thief? He hides by the old well."
        done:
            click trigger:
                script:
                - chat "Thank you again, <player.name>."
                - narrate "<gray>You can repeat this quest in <script.step_expiration.from_now.formatted>."

thief_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - thief_interact

thief_interact:
    type: interact
    steps:
        idle*:
            click trigger:
                script:
                - chat "What are you looking at?"
        has_quest:
            click trigger:
                script:
                - chat "The old man sent you, didn't he? Fine, take this junk."
                - give heirloom
                - narrate "<gray>Bring the heirloom back to the elder."
                - zap gave_item
        gave_item:
            click trigger:
                script:
                - if <player.inventory.contains_item[heirloom]>:
                    - chat "You got what you came for. Go away!"
                    - stop
                - chat "Lost it already? Here, and don't come back."
                - give heirloom
```

### Как проверить

Создайте двух NPC подальше друг от друга, больше чем в шести блоках, чтобы не мешал proximity trigger старейшины:

```
/npc create Elder
/npc assignment --set elder_assignment
/npc create Thief
/npc assignment --set thief_assignment
```

Пройдите квест: старейшина, вор, снова старейшина с реликвией в руке.

Чтобы пройти его ещё раз без ожидания, верните старейшину на первый шаг: `/ex zap elder_interact *`.

### Что можно добавить

- **Не давать выбросить реликвию.** Событие `on player drops heirloom` с `determine cancelled` не даст выбросить её на землю.
- **Срок на квест.** `zap waiting 1h` вместо `zap waiting` вернёт игрока на `offer`, если он не управился за час. Только не забудьте вернуть на `idle` и вора.
- **Цепочку квестов.** Вместо `done` переведите игрока на шаг, который предлагает следующее задание.

### Техническая документация

- [Команда zap](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)
- [Команда take](https://denizenm-meta.middlexen.dev/Docs/Commands/take)
- [Команда toast](https://denizenm-meta.middlexen.dev/Docs/Commands/toast)
- [Тег ScriptTag.step_expiration](https://denizenm-meta.middlexen.dev/Docs/Tags/scripttag.step_expiration)

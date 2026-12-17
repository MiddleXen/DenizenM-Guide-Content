Что мне делать: interact-скрипты
--------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем нужен ещё один тип

[Assignment-скрипт](/guides/npcs/assignment-scripts) отвечает на клик всегда одинаково. Но разговор так не работает. Хозяин таверны сначала предлагает комнату и только потом, если игрок согласен, берёт деньги.

Interact-скрипт делит разговор на *шаги*. На каждом шаге NPC реагирует по-своему, и у каждого игрока шаг свой: с одним хозяин только поздоровался, а другой уже платит.

### Хозяин таверны

```dscript_green
innkeeper_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - innkeeper_interact

innkeeper_interact:
    type: interact
    steps:
        start*:
            click trigger:
                script:
                - chat "Welcome! A bed is 5 coins. Click me again if you want one."
                - zap confirm 30s
        confirm:
            click trigger:
                script:
                - if <player.flag[coins].if_null[0]> < 5:
                    - chat "Come back when you have 5 coins."
                    - zap *
                    - stop
                - flag <player> coins:-:5
                - heal
                - chat "Sleep well, <player.name>."
                - zap *
```

NPC назначают по-прежнему assignment-скрипт: `/npc assignment --set innkeeper_assignment`. А interact-скрипт подключён к нему в ключе `interact scripts`.

Дайте себе монет командой `/ex flag <player> coins:12` и дважды нажмите на NPC:

![](images/innkeeper_steps.png)

### Шаги

Названия шагов вы придумываете сами. Здесь их два: `start` и `confirm`.

Звёздочка в `start*` означает шаг по умолчанию, с него начинает каждый новый игрок. Вместо звёздочки можно назвать шаг `1` или `default`. Но когда шагов больше одного, один из них обязательно должен быть начальным. Иначе скрипт не загрузится с ошибкой `Must specify a default step`.

Внутри шага перечислены триггеры, на которые NPC на нём отвечает. Если на текущем шаге нужного триггера нет, NPC промолчит.

#### Переход: команда `zap`

`zap` переводит игрока на другой шаг:

- `- zap confirm` — перейти на шаг `confirm`;
- `- zap *` — вернуться на шаг по умолчанию;
- `- zap confirm 30s` — перейти на 30 секунд, а потом вернуться на шаг по умолчанию.

Время лучше указывать всегда, когда NPC ждёт ответа. Игрок может отвлечься и уйти, а вернувшись через день, нажмёт на хозяина просто поздороваться и неожиданно заплатит за комнату.

Без времени шаг запоминается надолго, в том числе после перезапуска сервера. Для квеста, который игрок выполняет несколько дней, это как раз то, что нужно.

#### Узнать или сменить шаг снаружи

Иногда шаг нужно сменить из другого скрипта. Например, игрок убил последнего зомби, и квест пора сдавать. Тогда укажите имя interact-скрипта:

```dscript_green
- zap innkeeper_interact confirm
```

А проверить, на каком шаге игрок, можно тегом `<script[innkeeper_interact].step[<player>]>`.

### Click trigger и предмет в руке

Самый простой триггер, `click trigger`, вы уже видели. Ещё он умеет отвечать по-разному в зависимости от предмета в руке:

```dscript_green
collector_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:click state:true
    interact scripts:
    - collector_interact

collector_interact:
    type: interact
    steps:
        1:
            click trigger:
                1:
                    trigger: emerald
                    script:
                    - take iteminhand
                    - chat "An emerald! Thank you, <player.name>."
                2:
                    script:
                    - chat "I only care about emeralds."
```

В ключе `trigger` пишут предмет, в том числе имя своего [item-скрипта](/guides/basics/custom-items). Вариант без `trigger` срабатывает, если не подошёл ни один другой.

### Остальные триггеры

- [`chat trigger`](/guides/npcs/chat-trigger) — NPC отвечает на слова игрока.
- [`proximity trigger`](/guides/npcs/proximity-trigger) — NPC замечает, что игрок подошёл.
- `damage trigger` — левый клик. Пишется так же, как `click trigger`. Срабатывает, даже если NPC неуязвим.

### Частые ошибки

- **NPC молчит.** Проверьте по порядку: включён ли триггер <span class="parens">(`/npc trigger`)</span>, назначен ли assignment-скрипт, подключён ли в нём interact-скрипт и нет ли ошибок в консоли после `/ex reload`.
- **NPC застрял на шаге.** Скорее всего, где-то забыт `zap *`. Вернуть себя на начало можно командой `/ex zap innkeeper_interact *`.
- **Реплики сыплются все сразу.** Ставьте между ними `- wait 2s`. Но учтите, что за это время игрок успеет кликнуть ещё раз. Как от этого защититься, показано в [примере квеста](/guides/put-it-together/kill-quest).

### Техническая документация

- [Interact-скрипты](https://denizenm-meta.middlexen.dev/Docs/Languages/interact%20script%20containers)
- [Триггеры](https://denizenm-meta.middlexen.dev/Docs/Languages/Interact%20Script%20Triggers)
- [Click trigger](https://denizenm-meta.middlexen.dev/Docs/Languages/click%20triggers)
- [Команда zap](https://denizenm-meta.middlexen.dev/Docs/Commands/zap)

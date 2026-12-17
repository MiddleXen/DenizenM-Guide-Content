Кто здесь: proximity trigger
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### NPC замечает игрока

Клик и чат ждут, пока игрок обратится сам. С `proximity trigger` первым заговаривает NPC — стоит к нему подойти:

```dscript_green
merchant_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:proximity state:true radius:8
    interact scripts:
    - merchant_interact

merchant_interact:
    type: interact
    steps:
        1:
            proximity trigger:
                entry:
                    script:
                    - ratelimit <player> 1m
                    - chat "Fresh bread, <player.name>! Only today!"
                exit:
                    script:
                    - chat "Come again!"
```

![](images/merchant_proximity.png)

Этот триггер по умолчанию выключен, поэтому строка с `trigger` в `on assignment` обязательна. Там же задаётся `radius` — расстояние в блоках, на котором NPC замечает игрока. Если его не указать, будет 10.

### Три вида

Внутри `proximity trigger` всегда стоит один или несколько из этих ключей:

- `entry` — игрок вошёл в радиус;
- `exit` — игрок вышел из радиуса;
- `move` — игрок находится рядом. Срабатывает снова и снова, пока он не уйдёт, даже если он стоит на месте.

### `entry` без надоедливости

Посмотрите на `ratelimit` в примере. Без него торговец кричал бы о хлебе при каждом проходе мимо, а на оживлённой улице это быстро надоест. `- ratelimit <player> 1m` останавливает скрипт, если для этого же игрока он уже выполнялся меньше минуты назад.

### `move`: пока игрок рядом

`move` подходит для того, что должно происходить всё время, пока игрок рядом. Например, лекарь понемногу восстанавливает здоровье:

```dscript_green
healer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:proximity state:true radius:5
    interact scripts:
    - healer_interact

healer_interact:
    type: interact
    steps:
        1:
            proximity trigger:
                move:
                    script:
                    - ratelimit <player> 2s
                    - if <player.health> < <player.health_max>:
                        - heal 1
                        - playeffect effect:heart at:<player.eye_location> quantity:3 offset:0.5
```

![](images/healer_proximity.png)

`ratelimit` здесь тоже обязателен: `move` срабатывает очень часто, и без ограничения лекарь вылечил бы игрока почти мгновенно. Имейте в виду, что при подходе к NPC `entry` и `move` сработают почти одновременно, поэтому не ставьте приветствие в оба.

### Вместе с другими триггерами

На одном шаге могут быть разные триггеры. NPC может позвать игрока через `entry`, а на клик открыть магазин. Нужно только включить оба в `on assignment` и описать их рядом:

```dscript_blue
steps:
    1:
        proximity trigger:
            entry:
                script:
                - (commands here)
        click trigger:
            script:
            - (commands here)
```

### Не обязательно interact-скрипт

Если шаги не нужны, то же самое можно сделать прямо в assignment-скрипте действиями `on enter proximity` и `on exit proximity`. Триггер всё равно нужно включить.

А если нужно замечать игроков не возле NPC, а в каком-то месте мира, NPC для этого не нужен: отметьте область и используйте события входа и выхода. О том, как это делать, — на странице [про notables](/guides/advanced/notables).

### Техническая документация

- [Proximity trigger](https://denizenm-meta.middlexen.dev/Docs/Languages/proximity%20triggers)
- [Команда trigger](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)
- [Команда ratelimit](https://denizenm-meta.middlexen.dev/Docs/Commands/ratelimit)

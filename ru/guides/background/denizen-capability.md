Что можно сделать с Denizen?
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Если коротко

![](images/throughdenizen.gif)

### Что может сделать продвинутый пользователь?

**Что можно сделать с Denizen, если уделить этому время? Практически всё, что придёт в голову!**

- Подборка качественных открытых скриптов в [разделе ресурсов форума Denizen](https://forum.denizenscript.com/resources/categories/denizen-scripts.1/?prefix_id=2)
- (Устарело) Менеджер регионов уровня WorldGuard, написанный полностью на Denizen: [Spigot - dRegions](https://www.spigotmc.org/resources/denizen-dregions.26864/)
- (Устарело) Скрипт всего на ~20 строк, заставляющий факел светиться в руке: [Forums - Denizen Torch Light](https://forum.denizenscript.com/viewtopic.php?f=13&t=8)

![](images/torchlight.png)

- (Устарело) До создания плагина Sentinel та же идея была реализована в виде скрипта Denizen: [Old Repo Archive - dSentry](https://one.denizenscript.com/denizen/repo/entry/0)

![](images/dsentry.png)

- Любые нестандартные интерфейсы — например, клавиатура для ввода кода в сундуке:

![](images/bankkeypad.gif)

- Или даже [заказ пиццы прямо из Minecraft с помощью скрипта Denizen](https://www.youtube.com/watch?v=5ml8EKTswu8).

### Что может сделать обычный пользователь?

**Даже на базовом уровне возможностей более чем достаточно:**

- Повседневные серверные утилиты, например ежедневный авторестарт всего в несколько строк:

```dscript_green
daily_autorestart:
    type: world
    debug: false
    events:
        on system time 01:00:
        - announce "<gold>Server restart in ten minutes!"
        - wait 5m
        - announce "<gold>Server restart in five minutes!"
        - wait 2m
        - announce "<gold>Server restart in three minutes!"
        - wait 1m
        - announce "<gold>Server restart in two minutes!"
        - wait 1m
        - announce "<gold>Server restart in one minute!"
        - wait 30s
        - announce "<gold>Server restart in thirty seconds!"
        - wait 30s
        - adjust server restart
```

- Квесты (обычно с NPC — подробнее на странице [Denizen и Citizens](/guides/background/denizen-citizens)).
- Кастомные предметы. Item-скрипт пишется буквально за минуту:

```dscript_green
hero_sword:
    type: item
    debug: false
    material: diamond_sword
    display name: <gold>Hero's Sword!
    lore:
    - Sword granted only to the greatest of heroes.
    enchantments:
    - sharpness:5
```

После этого предмет можно выдать командой `- give hero_sword` и привязать к нему особую логику через события world-скрипта.

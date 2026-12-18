Что можно сделать с Denizen?
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Если коротко

![](images/throughdenizen.gif)

### Что может опытный скриптер

**Что можно сделать с Denizen, если взяться всерьёз? Всё, что придёт в голову!**

- Менеджер регионов, который может потягаться с WorldGuard, целиком на скриптах <span class="parens">(dRegions, сейчас уже устарел)</span>.
- Скрипт всего строк на 20, с которым факел в руке освещает всё вокруг:

![](images/torchlight.png)

- Ещё до того, как появился плагин стражников Sentinel, та же идея целиком работала как скрипт Denizen под названием dSentry:

![](images/dsentry.png)

- Или любая другая безумная идея. Например, кодовый замок с кнопками в меню сундука:

![](images/bankkeypad.gif)

### Что может обычный пользователь

**А что можно сделать, если вы не готовы погружаться так глубоко? Всё равно немало!**

- **Мелкие полезности для сервера.** Например, ежедневный перезапуск — это всего несколько строк. Вот такой скрипт целиком:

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

Вот и всё! Большую часть места занимают одинаковые сообщения.

- **Квесты.** Тоже очень популярны. Обычно их делают с NPC, подробнее на странице [Что Denizen умеет с Citizens?](/guides/background/denizen-citizens).
- **Свои предметы.** Item-скрипт может быть совсем простым:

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

Теперь его можно выдать в любой момент командой `- give hero_sword`, а особые свойства добавить через события в world-скрипте. Подробнее на странице [Свои предметы](/guides/basics/custom-items).

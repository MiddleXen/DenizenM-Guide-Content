Ваш первый World-скрипт
-----------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Скрипты, которые срабатывают сами

Вы уже научились [выполнять команды через /ex](/guides/first-steps/ex-command) и [писать task-скрипты](/guides/first-steps/task-script). Но смысл скриптового движка в том, чтобы логика запускалась автоматически при событиях в игре.

### Знакомство с World-скриптом

Для автоматической реакции на события используются контейнеры типа `world`.

World-скрипт содержит блок `events:` со списком событий. Все события начинаются со слова `on` или `after`, например: `on player places block`, `after entity dies`, `on creeper powered`.

### Живой пример World-скрипта

```dscript_green
my_world_script:
    type: world
    events:
        after player breaks block:
        - narrate "Whoa <player.name>, you broke a block!"
```

Сохраните этот скрипт в файл, выполните `/ex reload` и сломайте любой блок — в чате появится сообщение.

![](images/brokeablock.png)

На что обратить внимание:
- `type: world` вместо `task`.
- Вместо `script:` используется блок `events:`.
- Строка события (`after player breaks block:`) имеет дополнительный отступ на 4 пробела внутри `events:`.
- Игрок, сломавший блок, автоматически привязывается к `<player>`.

Событие срабатывает каждый раз, когда происходит действие: сломали 10 блоков — скрипт выполнится 10 раз.

### Какой именно блок сломали?

Узнать детали события можно двумя способами.

#### Контекстные теги (`<context.*>`)

Контекстные теги дают подробную информацию о произошедшем событии. В событии `player breaks block` доступен тег `<context.material>`, который возвращает `MaterialTag`. Добавив `.name`, получим `<context.material.name>`.

Попробуйте `- narrate "Whoa <player.name>, you broke a <context.material.name>!"`, перезагрузите скрипт и сломайте разные блоки.

![](images/brokeastone.png)

Контекстные теги всегда являются базовыми и существуют только внутри соответствующего события (в task-скрипте или `/ex` их нет).

#### Уточнение строки события и переключатели (switches)

Событие `player breaks block` поддерживает указание конкретного материала: `after player breaks stone:`. Тогда скрипт будет реагировать только на камень.

Также можно добавлять переключатели (switches), например `with:<item>`:

`after player breaks stone with:diamond_pickaxe:` — сработает только при ломании камня алмазной киркой.

#### Строки событий статичны

В строке события нельзя писать теги `<>` — динамические проверки делаются внутри через [команду if](/guides/basics/if-command).

Но поддерживаются шаблоны: `*` означает «любой текст» (`with:*_pickaxe`, `after player breaks *_log:`), а `|` означает «или» (`with:diamond_pickaxe|iron_pickaxe`).

### Отмена и изменение события (`determine`)

Чтобы повлиять на исход события, используется команда `determine`. Самый частый вариант — `- determine cancelled`, который отменяет событие (блок не сломается).

Попробуем добавить `- determine cancelled` в наш скрипт:

```dscript_red
my_world_script:
    type: world
    events:
        after player breaks stone with:diamond_pickaxe:
        - narrate "Whoa <player.name>, you broke a <context.material.name>!"
        - determine cancelled
```

Но это не сработает! Почему?

#### Разница между `on` и `after`

`after` запускает скрипт *после* того, как событие уже произошло — прошлое изменить нельзя.
`on` запускает скрипт *до* завершения события — здесь `determine` работает.

Заменим `after` на `on`:

```dscript_green
my_world_script:
    type: world
    events:
        on player breaks stone with:diamond_pickaxe:
        - narrate "Whoa <player.name>, you broke a <context.material.name>!"
        - determine cancelled
```

![](images/breakingthemstones.gif)

По умолчанию `determine` сразу завершает выполнение скрипта. Если после него нужно выполнить ещё команды, добавьте `passively`: `- determine passively cancelled`.

#### Изменение результата события

Помимо отмены, многие события поддерживают собственные значения `determine`. Например, для `player breaks block` можно указать `nothing` (чтобы ничего не выпало) или предмет/список предметов.

Строка `- determine <context.material.item>` даст эффект бесплатного шёлкового касания — любой блок будет выпадать самим собой.

### Несколько событий в одном World-скрипте

Один world-скрипт может содержать сколько угодно событий:

```dscript_green
my_world_script:
    type: world
    events:
        after player breaks block:
        - narrate "Whoa <player.name>, you broke a <context.material.name>!"
        on player breaks stone with:diamond_pickaxe:
        - determine cancelled
        after player places stone:
        - narrate "Why are you putting that stone there? Better not break it with a diamond pickaxe!"
```

### Техническая документация

- [Переключатели событий](https://denizenm-meta.middlexen.dev/Docs/Languages/script%20event%20switches)
- [Переключатели событий игрока](https://denizenm-meta.middlexen.dev/Docs/Languages/player%20event%20switches)
- [Продвинутое сопоставление событий](https://denizenm-meta.middlexen.dev/Docs/Languages/advanced%20script%20event%20matching)
- [Отмена событий](https://denizenm-meta.middlexen.dev/Docs/Languages/script%20event%20cancellation)
- [Специальные контексты](https://denizenm-meta.middlexen.dev/Docs/Languages/script%20event%20special%20contexts)
- [After vs On](https://denizenm-meta.middlexen.dev/Docs/Languages/script%20event%20after%20vs%20on)
- [Безопасность в событиях](https://denizenm-meta.middlexen.dev/Docs/Languages/safety%20in%20events)
- [Приоритет событий](https://denizenm-meta.middlexen.dev/Docs/Languages/script%20event%20priority)
- [Приоритет Bukkit](https://denizenm-meta.middlexen.dev/Docs/Languages/bukkit%20event%20priority)
- [Контейнеры World-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/world%20script%20containers)
- [Список всех событий](https://denizenm-meta.middlexen.dev/Docs/Events/)

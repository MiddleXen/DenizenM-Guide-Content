Ваши первые теги
----------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое тег?

В [гайде по команде /ex](/guides/first-steps/ex-command) вы уже пробовали `/ex narrate "hi <player.name>"`. Часть `<player.name>` — это **тег** (tag). Он похож на плейсхолдеры из других плагинов, но гораздо мощнее.

![](images/playernameexample.png)

Теги в Denizen всегда пишутся в угловых скобках `<>` и подставляют нужное значение в момент выполнения команды.

### Самые частые теги

Чаще всего используются цветовые теги. В Minecraft внутренний знак цвета — `§`, а в плагинах обычно пишут `&7`. В Denizen для серого цвета можно написать `<&7>` или просто `<gray>`, `<&color[gray]>` и т.д. — в Denizen часто есть несколько равнозначных способов записать одно и то же.

### Как теги выглядят на практике?

Простой пример — `- teleport <npc> <player.location>` телепортирует NPC к текущей позиции игрока.

А в сложных скриптах теги могут быть и такими: `- teleport <player.location.find_entities[living].within[<[range]>]> <player.cursor_on[<[distance]>].if_null[<player.location.forward[<[distance]>]>]>`. Пугаться не нужно — в базовых скриптах такие длинные цепочки не требуются, это лишь демонстрация гибкости.

### Как составлять теги?

Теги не ограничены фиксированным списком — вы сами собираете их из частей, как конструктор.

#### Части тега

Есть два строительных блока: **базовые теги (base tags)** и **подтеги (sub-tags)**.

#### Базовые теги

Базовый тег — например `<player>` — возвращает объект (`PlayerTag` текущего игрока). Базовый тег всегда стоит первым в цепочке, и в каждом теге он ровно один.

#### Подтеги

Подтег — например `<PlayerTag.name>` — возвращает имя игрока (`ElementTag`). В документации подтег всегда начинается с типа объекта `(ЧтоТо)Tag`, например `PlayerTag` или `ItemTag`. К базовому тегу можно пристыковать сколько угодно подтегов подряд.

#### Объединение частей

Если подтег начинается с `PlayerTag`, значит перед точкой нужно подставить любой тег, возвращающий `PlayerTag`. Берём базовый `<player>` и добавляем `.name` — получаем `<player.name>`.

#### Длинные цепочки

Тег `<PlayerTag.target>` возвращает сущность, на которую смотрит игрок. Если он смотрит на другого игрока, результатом тоже будет `PlayerTag`, поэтому к нему снова можно добавить `.name` — и получить `<player.target.name>` (ник игрока, на которого вы смотрите).

![](images/howtagsfittogether.gif)

### Типы объектов (PlayerTag, EntityTag, ElementTag)

`PlayerTag` — игрок, `NPCTag` — NPC, `EntityTag` — любая сущность, `ItemTag` — предмет и так далее.

`ElementTag` — базовый тип любого значения: число, текст, логическое значение.

#### Наследование типов

`PlayerTag` и `NPCTag` являются подтипами `EntityTag`. Это значит, что везде, где требуется `EntityTag` <span class="parens">(например, `<EntityTag.health>`)</span>, можно подставить игрока или NPC — поэтому `<player.health>` отлично работает.

А любой объект в Denizen одновременно является `ElementTag`, поэтому теги `ElementTag` можно применять к любому значению.

### Теги с входными параметрами

Некоторые теги принимают параметры в квадратных скобках `[]`. Например, `<util.random.int[<#>].to[<#>]>` возвращает случайное целое число в заданном диапазоне. Попробуйте в игре `/ex narrate <util.random.int[1].to[10]>`.

![](images/utilrandomexample.png)

#### Тег внутри параметра другого тега

Внутрь скобок `[]` можно подставлять другие теги:

```dscript_green
slowly_dying:
    type: task
    script:
    - narrate "You think you're so special with <player.health> health left?!"
    - hurt <player> <util.random.decimal[0].to[<player.health.div[2]>]>
    - narrate "Hah! Take that, <player.name>! Now you only have <player.health> health left!"
```

Здесь `<player.health.div[2]>` вычисляет половину здоровья игрока и передаёт это число как верхнюю границу в `<util.random.decimal[0].to[...]>`.

### Запоминать всё не нужно

В разделе [Поиск инструментов](/guides/basics/finding-tools) вы узнаете, как быстро находить нужные теги через мета-документацию.

### Словарь терминов

- **«Возвращает» (returns)** — значит, что тег заменяется на указанное значение при выполнении строки.
- **«Объект» (object)** — конкретное значение определённого типа (`PlayerTag`, `ItemTag`, `LocationTag` и т.д.).

### Техническая документация

- [Fallback-значения тегов](https://denizenm-meta.middlexen.dev/Docs/Languages/tag%20fallbacks)
- [ObjectTags](https://denizenm-meta.middlexen.dev/Docs/Languages/ObjectTags)
- [Уникальные и общие объекты](https://denizenm-meta.middlexen.dev/Docs/Languages/Unique%20Objects%20vs%20Generic%20Objects)
- [Документация по ElementTag](https://denizenm-meta.middlexen.dev/Docs/Languages/ElementTag)
- [Список всех типов объектов](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes)
- [Список всех тегов](https://denizenm-meta.middlexen.dev/Docs/Tags/)

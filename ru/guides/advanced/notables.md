Особая память: Отмеченные объекты (Notables)
--------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем нужны отмеченные объекты (Notables)?

На каждом сервере есть важные точки, регионы и общие инвентари (спавн, город, арена, рюкзаки). Система **Notable Objects** позволяет дать таким объектам глобальное уникальное имя (note).

Отмеченными могут быть: локации (`LocationTag`), области (`CuboidTag`, `EllipsoidTag`, `PolygonTag`) и инвентари (`InventoryTag`).

#### Чем Notables лучше серверных флагов?

- Отмечается сам объект, а не его копия: изменения через `adjust` применяются напрямую.
- К объекту можно обращаться просто по имени: `- teleport <player> spawn` вместо `- teleport <player> <server.flag[spawn]>`.
- Имена областей работают прямо в строках событий: `on player breaks block in:main_town:`.
- Отмеченные инвентари автоматически общие для всех игроков и сохраняют содержимое между перезапусками.

### Как создать Note?

Команда `note`: `- note [<объект>/remove] [as:<имя>]`.

### Отметка локации (`LocationTag`)

Встаньте в нужную точку и выполните `/ex note <player.location> as:importantspot`:

![](images/ex_note.png)

Теперь можно телепортироваться туда командой `/ex teleport <player> importantspot`.

Полезные варианты:
- Центрировать по блоку: `/ex note <player.location.center> as:importantspot`
- Задать углы поворота: `/ex note <player.location.with_pitch[0].with_yaw[90]> as:importantspot`
- Отметить блок под прицелом (рычаг, кнопку, дверь): `/ex note <player.cursor_on> as:lever`

### Отметка областей (Cuboid, Ellipsoid, Polygon)

#### Кубоиды (`CuboidTag`)

Встаньте в один угол комнаты, посмотрите на противоположный и введите `/ex note <player.location.to_cuboid[<player.cursor_on>]> as:myroom`:

![](images/basic_cuboid_note.png)

Проверка: `/ex narrate <player.location.is_within[myroom]>`.

### Удобный скрипт-инструмент

Вместо ручных команд удобно скачать готовый скрипт-палочку с [форума Denizen](https://forum.denizenscript.com/resources/area-selector-tool.1/): `/seltool` выдаёт палочку выделения, а `/selnote имя` сохраняет область.

![](images/cuboid_wand.png)

#### Использование областей в событиях

События входа и выхода:

```dscript_green
cuboid_note_sample:
    type: world
    events:
        after player enters myroom:
        - narrate "hi <player.name> welcome to my room!!!"
        after player exits myroom:
        - ratelimit <player> 10s
        - narrate "oh bye <player.name>"
```

Переключатель `in:<область>` работает для любого события с локацией:

```dscript_green
in_area_sample:
    type: world
    events:
        after player places block in:myroom:
        - narrate "hey <player.name>! get that block outta here!"
```

#### Эллипсоиды (`EllipsoidTag`)

Работают аналогично кубоидам, но имеют округлую форму (`/seltool ellipsoid` или `/etool`):

![](images/ellipsoid_note.png)

#### Полигоны (`PolygonTag`)

Задаются диапазоном высоты Y и списком углов по контуру (`/seltool polygon` или `/ptool`, высоту можно расширить через `/selheight`). Если возникнут вопросы — спрашивайте в [Discord](https://discord.gg/F2nftfP3nq).

![](images/polygon_note.png)

### Отметка инвентарей (`InventoryTag`)

```dscript_green
my_inventory_script:
    type: inventory
    inventory: chest
    size: 27
    title: Backpack
```

Создать постоянный отмеченный инвентарь: `/ex note <inventory[my_inventory_script]> as:my_inv_note`.

Если открыть `d:my_inventory_script` — каждый игрок получит отдельный новый инвентарь. Если открыть `d:my_inv_note` — все откроют один и тот же общий постоянный инвентарь. Для личных рюкзаков создают уникальное имя с UUID: `backpack_<player.uuid>`.

![](images/backpack_inv.png)

### Редактирование и удаление Note

- Перезаписать: повторно выполнить `/ex note <новый_объект> as:<имя>`.
- Изменить напрямую: `/ex adjust <inventory[my_inv_note]> title:NewTitle` или `/ex give stick to:my_inv_note`.
- Удалить: `/ex note remove as:<имя>`.

### Частые вопросы

- При совпадении имени новый `note` перезаписывает старый.
- Используйте понятные имена в нижнем регистре с `_` (например, `quest_savethecows_lever`, `spawn`), чтобы разные скрипты не конфликтовали между собой.

### Техническая документация

- [Команда note](https://meta.denizenscript.com/Docs/Commands/note)
- [Контейнеры Inventory-скриптов](https://meta.denizenscript.com/Docs/Languages/inventory%20script%20containers)
- [Инструмент выделения кубоидов](https://forum.denizenscript.com/resources/cuboid-selector-tool.1/)
- [Инструмент выделения эллипсоидов](https://forum.denizenscript.com/resources/ellipsoid-selector-tool.3/)
- [Инструмент выделения полигонов](https://forum.denizenscript.com/resources/polygon-selector-tool.2/)

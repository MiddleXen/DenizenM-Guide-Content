Новые команды и теги
--------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

Здесь собрано то, чего нет в обычном Denizen и что чаще всего пригождается. Полный список изменений — в [репозитории DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).

### Эффекты на экране: `posteffect`

Команда накладывает на экран игрока шейдер. Работает на Minecraft **26.3 и новее**.

```dscript_green
- posteffect add effects:minecraft:blur
- wait 3s
- posteffect clear
```

![](images/posteffect_blur.png)

`add` добавляет эффект, `remove` убирает один, `set` заменяет все, а `clear` снимает всё сразу. Кому показывать, указывает `targets:`, без него — привязанному игроку. Эффекты из ресурс-пака указываются так же: `effects:my_pack:scary`.

Какие эффекты сейчас включены, вернёт `<player.post_effects>`. Учтите, что эффект остаётся и после перезахода на сервер, поэтому не забывайте про `clear`.

### Небо и звуки биома

Механизм `attribute` меняет свойства биома: цвет неба и тумана, музыку, частицы, можно ли в нём спать.

```dscript_green
biome_setup:
    type: world
    events:
        on server start:
        - adjust <biome[plains]> attribute:<map[sky_color=#ff4d6d;cloud_height=600]>
```

![](images/biome_sky.png)

Биом меняется на всём сервере сразу. После перезапуска изменения пропадают, поэтому их и применяют в событии `server start`. Игроки, которые уже были на сервере, увидят новое небо после перезахода.

Названия всех свойств перечислены в [документации](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/biometag.attribute).

### Телепорт без рывка: `teleport ... async`

Если телепортировать игрока далеко, сервер должен сначала загрузить там чанки, и все на нём в этот момент чувствуют рывок. С `async` чанки подгружаются в фоне, а игрок перемещается, когда они готовы:

```dscript_green
- ~teleport <player> <[destination]> async
- narrate "You have arrived!"
```

`~` заставляет скрипт дождаться прибытия. Без него следующая строка выполнится, пока игрок ещё на старом месте.

### Звуки и частицы

**Звук, который движется.** Обычно `playsound` играет в точке. С `source:` он идёт от самой сущности и перемещается вместе с ней:

```dscript_green
- playsound sound:entity_ender_dragon_growl source:<[boss]>
```

Место при этом не указывают: звук идёт либо из точки, либо от сущности.

**Звук для конкретных игроков.** `- playsound <[location]> sound:block_note_block_bell targets:<player>` услышит только указанный игрок.

**Частицы издалека.** Клиент не показывает частицы дальше 32 блоков, даже если указать большую видимость. Аргумент `forced` это обходит:

```dscript_green
- playeffect effect:end_rod at:<[location]> quantity:100 visibility:100 forced
```

### Повернуть вместе с транспортом

По умолчанию `look` и `teleport` действуют только на указанную сущность. Если она на чём-то едет и двигать нужно всё вместе, добавьте `with_vehicle`:

```dscript_green
- teleport <player> <[destination]> with_vehicle
```

### Несколько свойств блока сразу

`adjustblock` принимает карту, поэтому все свойства меняются одной строкой:

```dscript_green
- adjustblock <[location]> <map[direction=north;half=top]>
```

### Модели предметов

`custom_model_data` принимает не только число, но и полный набор для новых моделей: `floats`, `strings`, `flags` и `colors`.

```dscript_green
magic_wand:
    type: item
    material: stick
    display name: Magic Wand
    mechanisms:
        custom_model_data: <map[strings=<list[magic_wand]>]>
```

Старая запись с числом, `custom_model_data: 1000`, тоже работает.

### Полезные теги

| Тег | Что возвращает |
|---|---|
| `<player.item_in_hand.rarity_color>` | Цвет редкости предмета |
| `<[location].find_entities.within[50].unsorted>` | Сущности рядом без сортировки по расстоянию. Быстрее, если порядок не важен |
| `<util.is_main_thread>` | Выполняется ли скрипт в основном потоке |
| `<util.current_time_nanos>` | Точное время, удобно для замеров скорости |

### Техническая документация

- [Команда posteffect](https://denizenm-meta.middlexen.dev/Docs/Commands/posteffect)
- [Механизм BiomeTag.attribute](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/biometag.attribute)
- [Команда teleport](https://denizenm-meta.middlexen.dev/Docs/Commands/teleport)
- [Команда playsound](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
- [Команда playeffect](https://denizenm-meta.middlexen.dev/Docs/Commands/playeffect)

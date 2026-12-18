Ресурс-паки: свои предметы, звуки и шрифты
------------------------------------------

Ресурс-пак меняет то, как игра выглядит и звучит у игрока. Сам Denizen не нарисует новый меч и не сыграет новую мелодию, но он может сказать клиенту, какую модель показать и какой звук включить. На этой странице мы соберём небольшой пак со своим предметом, своим звуком и картинками в шрифте и воспользуемся всем этим из скриптов.

Всё здесь проверено на Minecraft 1.21.11 и 26.4. В версии 1.21.4 паки сильно изменились, поэтому старые инструкции из интернета часто уже не работают.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Где лежит пак

Откройте в клиенте меню «Пакеты ресурсов» и нажмите «Открыть папку пакетов». Создайте там папку для своего пака, например `examplepack`.

Пока вы над ним работаете, держите пак обычной папкой, а не `.zip`. Тогда можно править файлы и нажимать в игре `F3 + T`: пакеты перезагрузятся, и изменения будут видны сразу. Архив понадобится только тогда, когда пак пора отдавать игрокам.

К концу страницы пак будет выглядеть так:

```text
examplepack/
├── pack.mcmeta
└── assets/
    ├── examplepack/
    │   ├── font/
    │   │   ├── examplefont.json
    │   │   └── gui.json
    │   ├── items/
    │   │   └── ubersword.json
    │   ├── models/item/
    │   │   ├── prosword.json
    │   │   └── ubersword.json
    │   ├── sounds/custom/
    │   │   ├── fanfare1.ogg
    │   │   └── fanfare2.ogg
    │   ├── sounds.json
    │   └── textures/
    │       ├── gui/custom_inventory.png
    │       ├── item/prosword.png
    │       ├── item/ubersword.png
    │       └── samplefolder/
    │           ├── sampleimage.png
    │           └── sampleimage2.png
    └── minecraft/
        └── items/
            └── wooden_sword.json
```

Все имена папок и файлов — строчными буквами и без пробелов. Используйте только `a-z`, `0-9`, `_` и `-`.

### `pack.mcmeta`

Этот файл лежит в корне пака и говорит Minecraft, для каких версий пак сделан.

```json
{
  "pack": {
    "description": "My Fancy Resource Pack",
    "min_format": 75,
    "max_format": 104
  }
}
```

`min_format` и `max_format` — самый старый и самый новый формат пака, который он поддерживает. У каждой версии Minecraft свой номер:

| Minecraft | Формат ресурс-пака |
|---|---|
| 1.21.11 | 75 |
| 26.2 | 88 |
| 26.3 | 97.1 |
| 26.4 | 104 |

Если пак должен работать на нескольких версиях, в `min_format` пишут самую старую, а в `max_format` — самую новую. Для версии вне этого диапазона пак будет помечен в меню как несовместимый.

`description` — подпись под названием пака в меню. Это может быть просто строка или текстовый компонент вроде `{"text": "My Pack", "color": "gold"}`.

Рядом можно положить `pack.png` — квадратную картинку, которая станет иконкой пака.

### Своё пространство имён

Внутри `assets` может быть папка `minecraft`, которая заменяет файлы игры, и ваши собственные папки, которые добавляют новые. Всё новое кладите в свою папку, например `assets/examplepack/`. Тогда ваши файлы никогда не столкнутся ни с файлами игры, ни с другими паками.

Папка `minecraft` нужна, только если вы меняете то, что уже есть в игре, — например, вид обычного предмета.

### Свои предметы

С версии 1.21.4 вид предмета описывается в три шага:

1. **Описание модели предмета** в папке `items/`. Решает, какую модель показать, и умеет переключаться между моделями в зависимости от данных предмета.
2. **Модель** в папке `models/`. Форма предмета: плоская картинка или объёмная модель.
3. **Текстура** в папке `textures/`. Сама картинка, `.png`.

#### Простой путь: `item_model`

Аккуратнее всего дать предмету собственную модель механизмом `item_model`. Обычные предметы при этом остаются нетронутыми.

Описание кладём в `assets/examplepack/items/ubersword.json`:

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "examplepack:item/ubersword"
  }
}
```

Оно ссылается на модель `examplepack:item/ubersword`, то есть на файл `assets/examplepack/models/item/ubersword.json`:

```json
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "examplepack:item/ubersword"
  }
}
```

`parent` берёт форму у модели из игры: `item/handheld` держится в руке как инструмент, а `item/generated` — как обычный плоский предмет. `layer0` указывает на текстуру `assets/examplepack/textures/item/ubersword.png`. Обычная текстура предмета — 16 на 16 пикселей.

Теперь сторона Denizen:

```dscript_green
uber_sword:
    type: item
    material: wooden_sword
    display name: <light_purple>Uber Sword
    mechanisms:
        item_model: examplepack:ubersword
```

`- give uber_sword` — и у вас в руке свой меч:

![](images/custom_items.png)

<span class="parens">Фиолетовый меч — `uber_sword`, золотой — `pro_sword` из следующего раздела, а третий — обычный деревянный для сравнения.</span>

Свои модели удобнее всего делать в [Blockbench](https://blockbench.net/). Он бесплатный и сразу сохраняет модель в нужном Minecraft формате `.json`.

#### Через `custom_model_data`

Иногда хочется оставить обычный предмет и менять его вид, только когда у него есть определённые данные. Для этого описание модели может выбирать модель по `custom_model_data`. Так как это меняет предмет из игры, файл кладётся в папку `minecraft`: `assets/minecraft/items/wooden_sword.json`.

```json
{
  "model": {
    "type": "minecraft:select",
    "property": "minecraft:custom_model_data",
    "cases": [
      {
        "when": "prosword",
        "model": { "type": "minecraft:model", "model": "examplepack:item/prosword" }
      }
    ],
    "fallback": { "type": "minecraft:model", "model": "minecraft:item/wooden_sword" }
  }
}
```

Деревянный меч со строкой `prosword` в `custom_model_data` получит модель `examplepack:item/prosword`. Все остальные деревянные мечи останутся обычными.

> **В DenizenM:** `custom_model_data` принимает карту со списками `floats`, `strings`, `flags` и `colors`, а строки читать гораздо проще, чем числа. В обычном Denizen этот механизм принимает только одно число.

Item-скрипт для золотого меча:

```dscript_green
pro_sword:
    type: item
    material: wooden_sword
    display name: <gold>Pro Sword
    mechanisms:
        custom_model_data: <map[strings=<list[prosword]>]>
```

### Свои звуки

Звуки кладут в папку `sounds` своего пространства имён, в формате `.ogg`. Другие форматы играть не будут. Сохранить в `.ogg` умеет любой аудиоредактор, например бесплатный [Audacity](https://www.audacityteam.org/).

Потом их перечисляют в `assets/examplepack/sounds.json`:

```json
{
  "quest.fanfare": {
    "sounds": [
      { "name": "examplepack:custom/fanfare1" },
      { "name": "examplepack:custom/fanfare2" }
    ],
    "subtitle": "Excited Trumpet Noises"
  }
}
```

`quest.fanfare` — имя звука. Вместе с пространством имён получается `examplepack:quest.fanfare`.

В `sounds` перечисляются файлы, без расширения `.ogg`. Если файлов несколько, каждый раз выбирается случайный. `subtitle` — подпись, которую увидят игроки с включёнными субтитрами.

У каждого файла могут быть свои настройки, записываются они так: `{"name": "examplepack:custom/fanfare1", "volume": 0.5}`.

- `volume` — громкость от `0.0` до `1.0`, по умолчанию `1.0`.
- `pitch` — высота, по умолчанию `1.0`. Меньше — ниже, больше — выше.
- `weight` — как часто выбирается этот файл по сравнению с остальными. По умолчанию `1`.
- `stream` — по умолчанию `false`. Включайте для звуков длиннее нескольких секунд, например музыки, чтобы они не загружались в память целиком.
- `preload` — по умолчанию `false`. Если `true`, звук загрузится вместе с паком, а не при первом проигрывании.
- `attenuation_distance` — на каком расстоянии звук слышно, в блоках. По умолчанию `16`.
- `type` — по умолчанию `file`. Значение `event` значит, что в `name` написано имя другого звука, а не файл.

Включаем звук из Denizen:

```dscript_green
quest_fanfare:
    type: task
    script:
    - playsound <player> sound:examplepack:quest.fanfare custom
```

Аргумент `custom` говорит `playsound`, что это имя звука из ресурс-пака, а не встроенного. Громкость в `playsound` можно указать и больше `1.0`: звук не станет громче, но будет слышен дальше.

### Свои шрифты

Шрифты позволяют вставить в текст любую картинку: иконку, смайлик или даже целый фон для меню.

#### Простой шрифт

Создайте `assets/examplepack/font/examplefont.json`:

```json
{
  "providers": [
    {
      "type": "bitmap",
      "file": "examplepack:samplefolder/sampleimage.png",
      "ascent": 8,
      "height": 8,
      "chars": ["a"]
    },
    {
      "type": "bitmap",
      "file": "examplepack:samplefolder/sampleimage2.png",
      "ascent": 8,
      "height": 8,
      "chars": ["b"]
    }
  ]
}
```

Каждая запись связывает символ с картинкой. Здесь `a` превращается в `sampleimage.png`, а `b` — в `sampleimage2.png`. Картинки положите в `assets/examplepack/textures/samplefolder/`. Размер может быть любым (8x8, 32x32, 128x128 и так далее). Если нужны картинки для проверки, возьмите эти: [sampleimage.png](images/denizen_pack_image.png), [sampleimage2.png](images/denizen_pack_image2.png).

Перезагрузите пак и попробуйте:

`/ex narrate <&font[examplepack:examplefont]>ab`

Обратите внимание на `examplepack` (папка пространства имён) и `examplefont` (имя файла). Текст `ab` превращается в две картинки:

![](images/custom_font_demo.png)

Чтобы вставить картинки посреди обычной строки, примените `.font` только к этому кусочку:

`/ex narrate "Hi there <element[ab].font[examplepack:examplefont]> how's it going?"`

Или вернитесь к обычному шрифту через `<&font[minecraft:default]>`.

#### Ещё картинки

Скопируйте одну запись от `{` до `}`, поставьте запятую между записями (но не после последней), задайте новый символ и новый файл.

Некоторые пишут в JSON символы вроде `\uE001`, а в скриптах — `<&chr[E001]>`, увеличивая номер для каждой новой картинки. Так удобно поддерживать порядок, но и обычные буквы подходят: шрифт действует только там, где вы написали `<&font>`.

#### Размер и положение

Размер самого `.png` ни на что не влияет. Решают `height` — высота картинки на экране — и `ascent` — насколько она сдвинута вверх от строки. У обычного текста оба равны `8`.

В чате картинки выше `8` будут наезжать на соседние строки.

> **В DenizenM:** для иконок предметов и блоков шрифт вообще не нужен: `<&sprite[minecraft:items:item/emerald]>` вставляет в текст любую текстуру из игры или вашего пака. Подробнее на странице [Оформление текста](/guides/denizenm/text-effects).

### Своё меню из инвентаря

Картинку можно поставить в заголовок инвентаря. Если она размером с всё окно и сдвинута на нужное место, она закроет обычный фон сундука. Так и делают меню с полностью своим видом.

Создайте `assets/examplepack/font/gui.json`:

```json
{
  "providers": [
    {
      "type": "bitmap",
      "file": "examplepack:gui/custom_inventory.png",
      "ascent": 13,
      "height": 127,
      "chars": ["b"]
    },
    {
      "type": "space",
      "advances": {
        "-": -8,
        "=": -169
      }
    }
  ]
}
```

`b` — картинка, фон для сундука в шесть рядов. Тип `space` ничего не рисует, он только сдвигает текст: `-` сдвигает на 8 пикселей влево, чтобы картинка началась от края окна, а `=` возвращает на 169 пикселей назад, чтобы обычный текст заголовка начался на своём месте.

За основу возьмите [шаблон обычного сундука](images/vanilla_inventory_reference.png) и рисуйте поверх него. [Вот, например, изменённый](images/custom_inventory.png).

Теперь inventory-скрипт:

```dscript_green
example_gui:
    type: inventory
    debug: false
    gui: true
    inventory: chest
    title: <&f><&font[examplepack:gui]>-b=<&font[minecraft:default]><&0>Hello there!
    slots:
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [stick] [] [] [] []
    - [] [stone] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
```

Заголовок по кусочкам:

- `<&f>` — белый цвет, чтобы не перекрасить картинку;
- `<&font[examplepack:gui]>` — переключаемся на наш шрифт;
- `-` — сдвиг к краю окна;
- `b` — рисуем фон;
- `=` — сдвиг обратно, туда, где обычно начинается заголовок;
- `<&font[minecraft:default]><&0>` — обычный шрифт и тёмный цвет текста;
- `Hello there!` — сам заголовок.

Откройте его командой `/ex inventory open d:example_gui`:

![](images/example_inv_demo.png)

Повторять устройство обычного сундука не обязательно: скрывайте слоты, рисуйте кнопки — что угодно. Шаблон просто помогает понять, где окажутся предметы. Слоты стоит оставить чуть прозрачными, если хотите, чтобы при наведении на предмет была видна подсветка.

Вот пример поближе к настоящему: [(нажмите, чтобы скачать)](images/awful_inv_demo.png)

![](images/masterpiece_inv.png)

*Картинка выше напоминает: даже когда вы освоили скрипты, для ресурс-пака стоит позвать художника, а не рисовать всё самому.*

Больше идей для своих меню — в канале `#showcase` в [нашем Discord](https://discord.gg/F2nftfP3nq).

### Как отдать пак игрокам

Пока что пак работает только у вас. Чтобы он был у всех игроков:

1. **Сделайте `.zip`.** `pack.mcmeta` должен лежать в корне архива, а не внутри ещё одной папки. Выделите *содержимое* папки пака и запакуйте его, а не саму папку.
2. **Загрузите его туда, где есть прямая ссылка на скачивание.** По ссылке должен скачиваться сам файл, а не открываться страница с кнопкой «Скачать».
3. **Узнайте SHA-1 хеш файла.** На Windows: `certutil -hashfile examplepack.zip SHA1`, на Linux и macOS: `sha1sum examplepack.zip`. По хешу клиент понимает, изменился ли пак, и не скачивает его заново каждый раз.
4. **Отправьте его скриптом:**

```dscript_green
server_pack:
    type: world
    events:
        after player joins:
        - resourcepack url:https://example.com/examplepack.zip hash:0123456789abcdef0123456789abcdef01234567 forced
        on resource pack status status:DECLINED:
        - narrate "<red>Without the server pack some items will look wrong."
```

`forced` значит, что игроков, отказавшихся от пака, отключит от сервера. Если пак необязательный, уберите этот аргумент. Событие `resource pack status` сообщает, принял ли игрок пак и загрузился ли он.

Пак можно задать и в `server.properties` настройками `resource-pack` и `resource-pack-sha1`. Тогда он отправляется вообще без скриптов.

> **В DenizenM:** `resourcepack add` отправляет ещё один пак поверх уже загруженных, а механизмы `remove_resource_pack` и `remove_resource_packs` снимают их. Так удобно, например, подгружать отдельный пак только на время ивента.

### Если что-то не работает

Minecraft почти не жалуется на сломанные паки, поэтому вот на что смотреть:

- **Фиолетово-чёрный квадрат.** Не найдена текстура: проверьте путь в `layer0` и что `.png` там действительно лежит.
- **Предмет выглядит совсем обычным.** Не найдено или не подошло описание модели. Проверьте имя в `item_model`, путь в `items/` и что пак включён.
- **Куб «модель не найдена».** Описание нашлось, а модель в `models/` — нет.
- **Ничего не помогает.** Откройте лог клиента — `logs/latest.log` в папке Minecraft. Ошибки моделей и JSON-файлов пишутся туда вместе с именем файла.

Проверить, правильный ли JSON, поможет [валидатор JSON](https://jsonformatter.curiousconcept.com/). Самая частая ошибка — лишняя запятая после последнего элемента или пропущенная между элементами.

Лучший образец того, как устроены предметы игры, — сама игра. Откройте jar-файл версии из `.minecraft/versions/` как zip-архив: в `assets/minecraft` лежат все описания предметов, модели и текстуры. Копируйте в свой пак только те файлы, которые собираетесь менять, а не всю папку.

### Техническая документация и ссылки

* [Команда playsound](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
* [Команда resourcepack](https://denizenm-meta.middlexen.dev/Docs/Commands/resourcepack)
* [Механизм ItemTag.item_model](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/itemtag.item_model)
* [Blockbench](https://blockbench.net/)
* [Валидатор JSON](https://jsonformatter.curiousconcept.com/)

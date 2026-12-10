Ресурспаки: кастомные предметы, звуки и шрифты
----------------------------------------------

Подробное руководство по структуре ресурспаков Minecraft и их использованию вместе со скриптами Denizen.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Корневая папка ресурспака

Папка: `.minecraft/resourcepacks/MyResourcePack/`. Внутри должны лежать:
- папка `assets`
- файл `pack.mcmeta`
- опционально иконка `pack.png` (`64x64`)

#### Пример файла `pack.mcmeta`

```json
{
   "pack": {
      "pack_format": 9,
      "description": "My Fancy Resource Pack"
   }
}
```

##### Поле `pack_format`

Задаёт версию Minecraft:
- `6` — `1.16.5`
- `7` — `1.17`
- `8` — `1.18`
- `9` — `1.19`
- `13` — `1.19.4`
- `22` — `1.20.4`
- `34` — `1.21`
- Полная таблица версий — на [Minecraft Wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_resource_pack#Formatting_pack.mcmeta).

##### Поле `description`

Поддерживает Unicode-последовательности вроде `\u00A7` для [кодов форматирования](https://minecraft.gamepedia.com/Formatting_codes) (`\u00A74Dark Red!`).

### Папка `assets`

Внутри `.minecraft/resourcepacks/MyResourcePack/assets/` лежат папки пространств имён (namespaces) — по умолчанию `minecraft`, а для кастомных шрифтов и ресурсов удобно создавать собственное пространство имён (например, `examplepack`).

### Папка `minecraft`

Внутри `.minecraft/resourcepacks/MyResourcePack/assets/minecraft/` могут находиться:
- `blockstates` — состояния блоков
- `font` — шрифты
- `models` — модели предметов и блоков
- `textures` — текстуры `.png`
- `sounds` — звуки `.ogg`
- `optifine` — расширения OptiFine ([документация на GitHub](https://github.com/sp614x/optifine/tree/master/OptiFineDoc/doc))

### Папка звуков (`sounds`)

Minecraft использует только формат `.ogg` (сконвертировать можно через [Audio-Online-Convert.com](https://audio.online-convert.com/convert-to-ogg)). Свои звуки удобно класть в подпапку `custom/`. Категории звуков описаны в [SoundCategory](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/SoundCategory.html).

#### Пример `sounds.json`

```json
{
  "entity.player.defense.level": {
    "sounds": [
      {
        "name": "custom/defense_levelup0"
      },
      {
        "name": "custom/defense_levelup1"
      }
    ],
    "subtitle": "Excited Trumpet Noises"
  }
}
```

Дополнительные параметры звука: `volume` (`0.0`–`1.0`), `pitch` (`0.0`–`2.0`), `weight`, `stream` (`true` для длинных треков), `preload`, `attenuation_distance`, `type` (`sound` или `event`).

#### Воспроизведение звука в Denizen

```dscript_green
MyCustomSound:
    type: task
    script:
        - playsound <player> sound:entity.player.defense.level custom
```

### Папка `blockstates`

Файлы в `assets/minecraft/blockstates/` определяют, какие модели используются для различных состояний блоков (поворот, открыто/закрыто, горит и т.д.).

### Папка `models` (`custom_model_data`)

В `assets/minecraft/models/` лежат JSON-модели блоков (`block/`) и предметов (`item/`). Через предикат `custom_model_data` можно привязать десятки уникальных 3D/2D-моделей к одному базовому предмету.

#### Пример `wooden_sword.json`

Базовый файл `/assets/minecraft/models/item/wooden_sword.json`:

```json
{
    "parent": "item/handheld",
    "textures": {
        "layer0": "item/wooden_sword"
    }
}
```

Добавление `custom_model_data` через `overrides`:

```json
{
    "parent": "item/handheld",
    "textures": {
        "layer0": "item/wooden_sword"
    },
    "overrides": [
        { "predicate": { "custom_model_data": 1 }, "model": "item/custom/dserver_ubersword" }
    ]
}
```

С несколькими моделями:

```json
{
    "parent": "item/handheld",
    "textures": {
        "layer0": "item/wooden_sword"
    },
    "overrides": [
        { "predicate": { "custom_model_data": 1 }, "model": "item/custom/dserver_ubersword" },
        { "predicate": { "custom_model_data": 2 }, "model": "item/custom/dserver_prosword" },
        { "predicate": { "custom_model_data": 3 }, "model": "item/custom/dserver_greatsword" },
        { "predicate": { "custom_model_data": 4 }, "model": "item/custom/dserver_decentsword" }
    ]
}
```

#### Модель кастомного предмета (`custom_item.json`)

Для создания моделей удобно использовать [BlockBench](https://blockbench.net/) или [Cubik Pro](https://cubik.studio/). В файле модели указываются пути к текстурам в `assets/minecraft/textures/`:

```json
{
	"textures": {
		"particle": "item/custom/handheld/dserver_ubersword",
		"texture": "item/custom/handheld/dserver_ubersword"
	},
```

#### Использование в скрипте Denizen

Через [команду `/ex`](/guides/first-steps/ex-command): `/ex give wooden_sword[custom_model_data=1]`, либо в `item`-скрипте:

```dscript_green
UberSword:
    type: item
    material: wooden_sword
    mechanisms:
        custom_model_data: 1
```

### Папка текстур (`textures`)

Все текстуры в `assets/minecraft/textures/` должны быть в формате `.png` (обычно квадратные, со стороной, кратной степени двойки: `16x16`, `32x32`, `64x64`).

### Кастомные шрифты

Шрифты позволяют вставлять иконки, эмодзи и даже полностью кастомные фоны инвентарей.

#### Как создать кастомный шрифт?

1. Создайте `assets/examplepack/font/examplefont.json`:

```json
{
  "providers": [
      {
          "type": "bitmap",
          "file": "examplepack:samplefolder/sampleimage.png",
          "ascent": 8,
          "height": 8,
          "chars": [
              "a"
          ]
      },
      {
          "type": "bitmap",
          "file": "examplepack:samplefolder/sampleimage2.png",
          "ascent": 8,
          "height": 8,
          "chars": [
              "b"
          ]
      }
  ]
}
```

2. Поместите картинки в `assets/examplepack/textures/samplefolder/` (тестовые картинки: [sampleimage.png](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/denizen_pack_image.png), [sampleimage2.png](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/denizen_pack_image2.png)). Все имена папок и файлов должны быть в нижнем регистре латиницей.
3. Проверьте в игре: `/ex narrate <&font[examplepack:examplefont]>ab` (вернуть стандартный шрифт: `<&font[minecraft:default]>`).

![](images/custom_font_demo.png)

#### Как добавить ещё картинок в шрифт?

Просто добавляйте новые объекты в массив `"providers"` с другим символом в `"chars"` (удобно использовать свободные Unicode-символы из Private Use Area, например `\uE001`, `\uE002`, чтобы не перекрывать обычные буквы).

#### Как делать большие или маленькие картинки?

Размер отображаемой картинки в игре задаётся полями `height` (высота в пикселях интерфейса) и `ascent` (смещение по вертикали, должно быть `<= height`), а не разрешением исходного PNG-файла.

#### Как сделать кастомный GUI инвентаря?

`assets/examplepack/font/gui.json`:

```json
{
  "providers": [
      {
          "type": "bitmap",
          "file": "examplepack:gui/vanilla_inventory_reference.png",
          "ascent": 13,
          "height": 127,
          "chars": [
              "a"
          ]
      },
      {
          "type": "bitmap",
          "file": "examplepack:gui/custom_inventory.png",
          "ascent": 13,
          "height": 127,
          "chars": [
              "b"
          ]
      },
      {
          "type": "bitmap",
          "file": "examplepack:gui/space.png",
          "ascent": -32768,
          "height": -10,
          "chars": [
              "-"
          ]
      },
      {
          "type": "bitmap",
          "file": "examplepack:gui/space.png",
          "ascent": -32768,
          "height": -170,
          "chars": [
              "="
          ]
      }
  ]
}
```

Референсы: [space.png](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/space.png), [vanilla_inventory_reference.png](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/vanilla_inventory_reference.png), [custom_inventory.png](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/custom_inventory.png).

Подключение в `inventory`-скрипте:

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

![](images/example_inv_demo.png)

Ещё пример ([скачать шаблон](https://github.com/DenizenScript/Denizen-Beginners-Guide/raw/master/source/guides/non-denizen/images/awful_inv_demo.png)):

![](images/masterpiece_inv.png)

Итоговая структура папок:

![](images/examplepack_structure.png)

#### Итоги по шрифтам

Совмещая кастомные символы шрифтов с отрицательными пробелами (`space.png`), вы можете оформлять заголовки GUI, HUD на actionbar/bossbar, кастомные иконки в чате и названиях предметов.

### Полезные советы

- Ресурспак можно держать распакованной папкой и обновлять прямо в игре нажатием `F3 + T`.
- Фиолетово-чёрный квадрат означает неверный путь к модели или текстуре либо ошибку в JSON — проверяйте JSON через [валидатор](https://jsonformatter.curiousconcept.com/).
- Всегда держите имена файлов и папок в нижнем регистре.
- В [Discord](https://discord.gg/F2nftfP3nq) можно посмотреть примеры работ и задать вопросы.

### Полезные ссылки

* [Команда playsound](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
* [JSON Formatter and Validator](https://jsonformatter.curiousconcept.com/)
* [Конвертер в OGG](https://audio.online-convert.com/convert-to-ogg)

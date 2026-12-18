Меню в инвентаре (Inventory GUI)
--------------------------------

На этой странице вы научитесь создавать базовое меню на основе инвентаря в Denizen. Предполагается, что вы уже прошли разделы [Первые шаги](/guides/first-steps/index) и [Основы](/guides/basics/index), так как здесь используются изученные там инструменты.

В частности, понадобятся: [команда /ex](/guides/first-steps/ex-command), [world-скрипты](/guides/first-steps/world-script), [мета-документация](/guides/basics/finding-tools) и [item-скрипты](/guides/basics/custom-items).

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Введение

Inventory GUI — один из самых популярных способов создания меню на серверах Minecraft. Обычно это окно сундука с предметами-кнопками, нажатие на которые запускает нужные действия.

![](images/inv_gui_sample.png)

Такое меню можно собрать в Denizen несколькими способами, но самый простой — использовать специализированный инструмент: [контейнер `inventory`-скрипта](https://denizenm-meta.middlexen.dev/Docs/Languages/inventory%20script%20containers).

### Начальный пример

Вот базовый каркас рабочего inventory-скрипта:

```dscript_blue
my_inventory_script:
    type: inventory
    inventory: chest
    title: <&9><bold>My Inventory GUI Sample
    gui: true
    slots:
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [stone] [] [] [] []
    - [] [] [] [] [] [] [] [] []
```

Это стандартный контейнер `inventory` из мета-документации, но обратите особое внимание на строку `gui: true`.

В интерфейсе типа `chest` слоты идут рядами по 9 штук. Каждый слот задаётся в квадратных скобках `[` и `]`, например `[stone]` в самом центре, а пустые слоты обозначаются как `[]` (или `[air]`).

#### Как открыть это меню?

Открыть меню можно [командой `inventory`](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory) с подкомандой `open` и параметром `destination`, указывающим на ваш inventory-скрипт.

Например, в игре через `/ex`: `/ex inventory open d:my_inventory_script`.

После запуска сразу откроется окно сундука из 3 рядов по 9 слотов с одним камнем по центру. По камню можно кликать, но он пока ничего не делает, при этом забрать его или положить туда свои предметы нельзя — за это отвечает ключ `gui: true`.

### Кнопки вместо обычных камней

В реальном меню нужны понятные кнопки, а не просто камни. По сути кнопка — это кастомный предмет, а значит, для него идеально подходят item-скрипты:

```dscript_green
my_inventory_script:
    type: inventory
    inventory: chest
    title: <&9><bold>My Inventory GUI Sample
    gui: true
    slots:
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [big_button_item] [] [] [] []
    - [] [] [] [] [] [] [] [] [my_inv_gui_cancel_item]

big_button_item:
    type: item
    material: beacon
    display name: <&2>The Big Button
    lore:
    - <&7>Click here to press the button.

my_inv_gui_cancel_item:
    type: item
    material: barrier
    display name: <&c>Cancel
    lore:
    - <&7>Click here to not press the button.
```

Теперь при открытии меню через `/ex` в нём появятся две оформленные кнопки, но при клике они по-прежнему ничего не выполняют.

### Как заставить кнопки работать?

Для обработки нажатий нужен `world`-скрипт и событие [player clicks &lt;item&gt; in &lt;inventory&gt;](https://denizenm-meta.middlexen.dev/Docs/Events/player%20clicks%20in%20inventory).

В этом событии два параметра: предмет и инвентарь. В качестве `<inventory>` указываем имя inventory-скрипта <span class="parens">(`my_inventory_script`)</span>, а в качестве `<item>` — имя нужного item-скрипта <span class="parens">(`big_button_item` и `my_inv_gui_cancel_item`)</span>.

Готовый world-скрипт для нашего меню:

```dscript_green
my_inventory_gui_world:
    type: world
    events:
        after player clicks big_button_item in my_inventory_script:
        - narrate "<&[base]>Wow! You pressed the button!"
        after player clicks my_inv_gui_cancel_item in my_inventory_script:
        - inventory close
```

Этот скрипт регистрирует два события — по одному на каждую кнопку. После перезагрузки скриптов нажатие на маяк выведет сообщение в чат, а нажатие на барьер закроет меню командой `inventory close`.

### И это всё?

Да, всё настолько просто! Поэкспериментируйте: попробуйте разное количество рядов, другие типы интерфейсов (например, `hopper`) или сделайте несколько меню, где кнопка в одном открывает другое через `inventory open`.

### Шаг дальше

Чтобы придать меню уникальный внешний вид, используйте [ресурспаки](/guides/non-denizen/resource-packs): можно заменить текстуры кнопок или вообще привязать фон всего интерфейса к кастомному символу шрифта и вывести его в заголовке инвентаря.

> **В DenizenM:** кнопкам можно задавать модель через новый формат `custom_model_data` со строками — его проще читать, чем числа. А в заголовок меню можно вставлять иконки предметов через `<&sprite[...]>`. Об этом в разделе [Возможности DenizenM](/guides/denizenm/new-features).

### Другие способы

Как упоминалось в начале, Inventory GUI можно реализовать и по-другому:
- Вместо `gui: true` отменять события `on player clicks in my_inventory_script:` и `drags` через `- determine cancelled` (старый способ до появления ключа `gui`).
- Создавать динамический инвентарь без отдельного `inventory`-скрипта.
- Задавать предметы прямо в строке через механизмы, например `stone[display=<&c>Button;lore=<&7>Click me!]`.
- Динамически наполнять слоты предметами (например, витрина магазина с актуальными товарами).
- Использовать отмеченные (`note`) инвентари для общего глобального меню, обновляемого в реальном времени.
- Или вообще выйти за рамки инвентарей — делать меню через чат, книги, сущности и т.д.

### Техническая документация

- [Контейнеры Inventory-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/inventory%20script%20containers)
- [Событие player clicks item in inventory](https://denizenm-meta.middlexen.dev/Docs/Events/player%20clicks%20in%20inventory)
- [Команда inventory](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory)

GUI-меню на основе инвентаря
------------------------------

Эта страница показывает, как создать GUI-меню в Denizen. Предполагается, что вы уже прошли [Первые шаги](/guides/first-steps/index) и [Основы](/guides/basics/index), в частности [команду /ex](/guides/first-steps/ex-command), [world-скрипты](/guides/first-steps/world-script), [поиск инструментов](/guides/basics/finding-tools) и [кастомные предметы](/guides/basics/custom-items).

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Введение

GUI-инвентари — самый популярный способ делать меню на серверах Minecraft: открывается окно сундука с предметами-кнопками, по которым можно кликать.

![](images/inv_gui_sample.png)

Проще всего делать их через специальный контейнер [`inventory`](https://meta.denizenscript.com/Docs/Languages/inventory%20script%20containers).

### Базовый пример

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

Обязательно укажите `gui: true` — это запретит игрокам забирать предметы из меню или класть туда свои. В сундуке в каждой строке 9 слотов: пустой слот пишется как `[]` (или `[air]`), заполненный — `[имя_предмета]`.

#### Как открыть меню?

Используйте [команду `inventory`](https://meta.denizenscript.com/Docs/Commands/inventory): `/ex inventory open d:my_inventory_script`.

### Кнопки вместо обычных блоков

Чтобы кнопки выглядели красиво и имели название/описание, создайте их как `item`-скрипты:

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

### Обработка кликов по кнопкам

Для реакции на нажатия используется `world`-скрипт с событием [player clicks &lt;item&gt; in &lt;inventory&gt;](https://meta.denizenscript.com/Docs/Events/player%20clicks%20in%20inventory):

```dscript_green
my_inventory_gui_world:
    type: world
    events:
        after player clicks big_button_item in my_inventory_script:
        - narrate "<&[base]>Wow! You pressed the button!"
        after player clicks my_inv_gui_cancel_item in my_inventory_script:
        - inventory close
```

### Как пойти дальше

С помощью [ресурспаков](/guides/non-denizen/resource-packs) можно полностью заменить фон меню и иконки кнопок на кастомную графику.

### Альтернативные подходы

- Вместо `gui: true` отменять события `clicks` и `drags` вручную.
- Собирать инвентарь динамически в коде (например, магазин с меняющимся ассортиментом).
- Использовать встроенные свойства вроде `stone[display=<&c>Button;lore=<&7>Click me!]`.
- Использовать отмеченные (`note`) инвентари для общих меню, обновляемых в реальном времени.

### Техническая документация

- [Контейнеры Inventory-скриптов](https://meta.denizenscript.com/Docs/Languages/inventory%20script%20containers)
- [Событие player clicks in inventory](https://meta.denizenscript.com/Docs/Events/player%20clicks%20in%20inventory)
- [Команда inventory](https://meta.denizenscript.com/Docs/Commands/inventory)

Кастомные предметы
------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем это нужно

Рано или поздно захочется создать свои предметы: волшебная палочка, меч с историей, ключ от сундука с наградой. Можно каждый раз собирать такой предмет командами, задавая ему имя, описание и чары. Но удобнее описать его один раз в специальном скрипте, а дальше просто писать его имя везде, где нужен предмет.

Такой скрипт называется **item-скрипт**. Это шаблон: Denizen по нему создаёт предмет каждый раз, когда вы его выдаёте, выбрасываете или кладёте в инвентарь.

### Первый предмет

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
```

Разберём ключи:

- `type: item` — это item-скрипт.
- `material` — из какого обычного предмета он сделан. Это единственный обязательный ключ. Здесь стержень ифрита.
- `display name` — название предмета. Цветовые теги работают как в `narrate`.
- `lore` — строки описания под названием. Это список, каждая строка начинается с `-`.

Сохраните файл, сделайте `/ex reload` и выдайте себе предмет:

```text
/ex give magic_wand
```

![](images/item_magic_wand.png)

Две серые строки внизу подсказки к предмету не относятся. Это техническая информация, которую игра показывает, если включены расширенные подсказки <span class="parens">(`F3+H`)</span>. Без них подсказка заканчивается на «Holds 3 charges.».

Имя скрипта теперь работает везде, где нужен предмет: `- give magic_wand`, `- drop magic_wand <player.location>`, `<item[magic_wand]>`.

<span class="parens">(В некоторых примерах вы встретите цвета вида `<&[item]>` и `<&[lore]>`. Это именованные цвета из файла `plugins/Denizen/config.yml`. Удобно, когда хочется поменять цвет сразу у всех предметов в одном месте, но обычные `<&6>` и `<&7>` работают так же.)</span>

### Чары и механизмы

```dscript_green
ancient_sword:
    type: item
    material: iron_sword
    display name: <&b>Ancient Sword
    lore:
    - <&7>Found deep in an old ruin.
    enchantments:
    - sharpness:3
    mechanisms:
        unbreakable: true
```

- `enchantments` — список чар в виде `название:уровень`.
- `mechanisms` — любые механизмы предмета. Это те же механизмы, что и в команде `adjust` <span class="parens">(о них есть [отдельная страница](/guides/basics/mechanisms))</span>. Здесь `unbreakable: true` делает меч неломающимся.

![](images/item_ancient_sword.png)

Какие механизмы есть у предметов, смотрите в мете: ищите `ItemTag.` в разделе **Mechanisms** <span class="parens">(как искать, рассказано на странице [Поиск нужного инструмента](/guides/basics/finding-tools))</span>. Например, `item_model` и `custom_model_data` пригодятся, когда дойдёте до [ресурс-паков](/guides/non-denizen/resource-packs) и захотите дать предмету свою текстуру.

### Предмет, который что-то делает

Сам по себе item-скрипт только описывает предмет. Чтобы палочка что-то делала, нужен `world`-скрипт с событием. В событиях предмет узнаётся просто по имени скрипта:

```dscript_green
magic_wand_events:
    type: world
    events:
        on player right clicks block with:magic_wand:
        - ratelimit <player> 1s
        - strike <player.cursor_on[50]||<player.location.forward[10]>>
```

- `with:magic_wand` — событие сработает, только если в руке именно наша палочка, а не любой стержень ифрита.
- `ratelimit <player> 1s` — не чаще раза в секунду на игрока. Без этого зажатая кнопка мыши устроит грозу.
- `strike` бьёт молнией туда, куда смотрит игрок, а если он смотрит в небо, то на 10 блоков вперёд.

<span class="parens">(Несмотря на название, `player right clicks block` срабатывает и при клике по воздуху.)</span>

Если нужно проверить предмет не в строке события, а внутри скрипта, есть два способа. Первый — сравнить имя скрипта предмета:

```dscript_blue
- if <player.item_in_hand.script.name||none> == magic_wand:
    - narrate "You're holding the wand!"
```

`||none` здесь обязателен. У обычного предмета, например у простого стержня ифрита, скрипта нет, и без запасного значения тег выдаст ошибку в консоль. С `||none` он просто вернёт `none`, и сравнение будет ложным.

Второй способ — `advanced_matches`. Он понимает те же записи, что и строка события после `with:`, поэтому запасное значение ему не нужно:

```dscript_blue
- if <player.item_in_hand.advanced_matches[magic_wand]>:
    - narrate "You're holding the wand!"
```

Работают оба. `advanced_matches` удобнее, когда нужно проверить сразу несколько предметов: `advanced_matches[magic_wand|ancient_sword]`.

### Флаги на предмете

Предмету можно дать флаги, прямо как игроку. Флаг хранится в самом предмете: отдадите палочку другу, флаг уйдёт вместе с ней. Добавим палочке заряды:

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
    flags:
        charges: 3

magic_wand_events:
    type: world
    events:
        on player right clicks block with:magic_wand:
        - ratelimit <player> 1s
        - if <context.item.flag[charges]> <= 0:
            - narrate "<&c>Your wand is out of charges."
            - stop
        - inventory flag slot:hand charges:--
        - strike <player.cursor_on[50]||<player.location.forward[10]>>
        - narrate "<&e>Charges left: <player.item_in_hand.flag[charges]>"
```

- `flags:` в item-скрипте задаёт флаги, с которыми предмет создаётся. У каждой новой палочки будет 3 заряда.
- `<context.item>` — предмет, которым кликнули. Читаем с него флаг.
- `- inventory flag slot:hand charges:--` меняет флаг у предмета в руке. Обычная команда `flag` тут не подойдёт: предмет лежит в инвентаре, и менять его нужно прямо там.
- Последняя строка читает флаг уже с `<player.item_in_hand>`, потому что `<context.item>` — снимок предмета на момент клика, и там всё ещё старое значение.

![](images/item_wand_charges.png)

### Крафт

Item-скрипту можно добавить рецепт, и тогда предмет можно будет сделать на верстаке:

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
    flags:
        charges: 3
    recipes:
        1:
            type: shaped
            input:
            - air|diamond|air
            - air|blaze_rod|air
            - air|blaze_rod|air
```

- Рецептов может быть несколько, поэтому они пронумерованы: `1:`, `2:` и так далее.
- `type: shaped` — рецепт с формой, как у большинства вещей в игре. Есть и другие типы: `shapeless` <span class="parens">(без формы, просто набор предметов)</span>, `furnace` <span class="parens">(печь)</span>, `stonecutting`, `smithing` и прочие.
- `input` — три строки, три клетки в каждой, через `|`. `air` — пустая клетка.

![](images/item_wand_recipe.png)

Новый рецепт появится в книге рецептов только после перезахода на сервер. Крафтиться он будет сразу.

Ингредиентами могут быть и ваши собственные предметы: напишите вместо `diamond` имя другого item-скрипта.

#### Печь и крафт без формы

Рецепты бывают не только для верстака. Вот предмет с двумя рецептами сразу: его можно выплавить в печи или скрафтить без формы:

```dscript_green
fire_crystal:
    type: item
    material: blaze_powder
    display name: <&c>Fire Crystal
    lore:
    - <&7>Still warm to the touch.
    recipes:
        1:
            type: furnace
            cook_time: 5s
            experience: 2
            input: magma_cream
        2:
            type: shapeless
            input: blaze_powder|redstone|glowstone_dust
```

Рецепт `1` — для печи:

- `input` — что кладём в печь. Здесь один предмет, а не три строки: в печи всего одна клетка.
- `cook_time` — сколько плавится. Без этого ключа — 2 секунды.
- `experience` — сколько опыта получит игрок, когда заберёт результат.

Кладём магмовый крем, через 5 секунд забираем кристалл:

![](images/item_furnace_recipe.png)

Вместо `furnace` можно написать `blast` <span class="parens">(плавильная печь)</span>, `smoker` <span class="parens">(коптильня)</span> или `campfire` <span class="parens">(костёр)</span>. Ключи у них те же.

Рецепт `2` — крафт без формы, `shapeless`. В `input` перечисляем через `|`, что нужно положить на верстак. Где именно лежат предметы, неважно:

![](images/item_shapeless_recipe.png)

### Что важно знать

- **Изменения в скрипте не трогают уже выданные предметы.** Название, описание и флаги записываются в предмет в момент создания. Поменяли `display name` — у новых палочек будет новое имя, а у тех, что уже лежат у игроков, останется старое.
- **Не переименовывайте скрипт, если предметы уже у игроков.** Предмет помнит имя своего скрипта. Переименуете `magic_wand` в `wand` — старые палочки перестанут подходить под `with:wand` и превратятся в обычные стержни ифрита с красивым названием.
- **Обычные рецепты не принимают ваш предмет.** Палочку нельзя использовать в ванильном рецепте вместо стержня ифрита. Если это нужно, добавьте в скрипт `allow in material recipes: true`.

### Частые ошибки

- **Забыли `/ex reload`** после правки. Скрипт не перезагрузился, и `give` выдаёт старую версию или пишет, что предмета нет.
- **Отступы в `recipes` и `flags`.** Это вложенные ключи, им нужен свой уровень отступа. Расширение редактора подсветит ошибку.
- **`material` не тот.** Название должно быть настоящим материалом игры: `blaze_rod`, а не `blaze_stick`. Проверить можно командой `/ex give blaze_rod`.
- **Меняете флаг командой `flag`.** Для предмета в инвентаре нужен `inventory flag`.

### Техническая документация

Новичкам эти ссылки сейчас не нужны, лучше идите дальше по руководству. Вернитесь к ним позже.

- [Item-скрипты](https://denizenm-meta.middlexen.dev/Docs/Languages/item%20script%20containers) — полный список ключей и все типы рецептов
- [Book-скрипты](https://denizenm-meta.middlexen.dev/Docs/Languages/book%20script%20containers)
- [Команда inventory](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory)

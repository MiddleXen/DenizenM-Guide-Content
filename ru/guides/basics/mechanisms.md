Механизмы и свойства (Mechanisms & Properties)
----------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое механизм?

**Механизм** — это способ изменить у объекта одно конкретное значение. Что-то вроде маленькой команды, которая умеет ровно одно: поменять имя предмета, цвет овцы, здоровье моба, возраст пшеницы.

Теги *читают* значения объектов, а механизмы их *меняют*. Почти у каждого механизма есть тег с тем же именем: тег `color` скажет, какого цвета овца, а механизм `color` её перекрасит.

Вот несколько простых механизмов в скриптах-контейнерах:

```dscript_green
ultra_sword:
    type: item
    display name: Ultra Sword
    material: diamond_sword
    mechanisms:
        unbreakable: true
```

![](images/ultra_sword.png)

Здесь в ключе `mechanisms` item-скрипта стоит механизм `unbreakable` со значением `true`. Такой меч никогда не тратит прочность.

```dscript_green
undead_golden_swordsman:
    type: entity
    entity_type: zombie
    mechanisms:
        item_in_hand: golden_sword
        item_in_offhand: golden_sword
        health_data: 80/80
```

![](images/undead_golden_swordsman.png)

Этот скрипт типа `entity` описывает зомби. Механизмы `item_in_hand` и `item_in_offhand` дают ему по золотому мечу в каждую руку, а `health_data` делает ему 80 единиц здоровья из 80 возможных.

### Команда `adjust`

Механизмы работают не только в скриптах-контейнерах. Если нужно поменять что-то у объекта прямо по ходу скрипта, для этого есть команда `adjust`. Пишется она так: `- adjust <объект> <механизм>:<значение>`.

Например, скрипт, который перекрашивает овцу, если нажать на неё палкой:

```dscript_green
random_sheep_colors:
    type: world
    events:
        after player right clicks sheep with:stick:
        - adjust <context.entity> color:<context.entity.allowed_colors.random>
```

![](images/rainbow_sheep.gif)

Когда игрок нажимает ПКМ по овце с палкой в руке, овца становится случайного цвета. `<context.entity>` — это овца, по которой нажали, `color` — механизм, а `<context.entity.allowed_colors.random>` — случайный цвет из тех, что ей можно.

`adjust` меняет механизмы у большинства объектов: игроков, сущностей, сервера и других. Но кое-где нужны другие способы, о них ниже.

#### Где искать механизмы

Механизмов очень много, и запоминать их не нужно. Все они собраны в [документации](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/): там можно найти, например, все механизмы сущностей, поискав `EntityTag`. Как удобно искать в документации, рассказано на странице [Как найти нужную команду, тег или событие](/guides/basics/finding-tools).

### Команда `adjustblock`

`adjustblock` — разновидность `adjust` специально для блоков в мире. Она меняет механизмы материала у блока на конкретном месте <span class="parens">([список таких механизмов](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/materialtag))</span>.

Нужна она реже, но бывает очень удобна. Например, этот скрипт мгновенно доращивает растение до конца — скажем, только что посаженную пшеницу:

```dscript_green
plant_grower:
    type: world
    events:
        after player right clicks block with:stick:
        - if <player.cursor_on.material.supports[age]>:
            - adjustblock <player.cursor_on> age:<player.cursor_on.material.maximum_age>
```

![](images/crop_growth.png)

Сначала `if` проверяет, есть ли у блока под прицелом возраст вообще <span class="parens">(у камня, например, нет)</span>. Если есть — `adjustblock` ставит ему максимальный возраст.

### Как менять предметы

Предметы в инвентарях тоже можно менять. Для этого есть команда `inventory` с аргументом `adjust`.

Может показаться, что поменять предмет в руке игрока можно, просто «подкрутив» сам предмет:

```dscript_red
flint_fancifier_bad:
    type: world
    events:
        after player right clicks block with:flint:
        - adjust <player.item_in_hand> "display:Fancy Flint"
        - adjust <player.item_in_hand> "lore:Built with Denizen!"
```

Но тег `<player.item_in_hand>` вернёт просто «кремень», без указания, *какой именно* кремень. По сути, скрипт пытается изменить идею кремня вообще, а не тот, что лежит у игрока в руке. Если вы не указали конкретный предмет, который где-то существует, в мире ничего не изменится.

Поэтому предметы обычно меняют командой `inventory adjust`: она указывает на конкретный слот, а значит, на конкретный предмет.

Вот *правильный* вариант, который меняет предмет в руке:

```dscript_green
flint_fancifier:
    type: world
    events:
        after player right clicks block with:flint:
        - inventory adjust slot:hand "display:Fancy Flint"
        - inventory adjust slot:hand "lore:Built with Denizen!"
```

![](images/fancy_flint.png)

`slot:hand` — это слот, который игрок держит в руке. Так `inventory adjust` знает, какой именно предмет менять, и меняет его.

#### Тег `with`

Иногда удобнее тег `.with`. В отличие от `inventory adjust`, которому нужен настоящий предмет в инвентаре, `with` берёт любой предмет, даже воображаемый, и возвращает его *копию* с изменениями. Эту копию потом можно отдать любой команде, которая принимает предметы.

Допустим, вы хотите не переименовать предмет в руке, а выдать игроку новую копию — с другим названием и починенную:

```dscript_green
sword_duplicator:
    type: world
    events:
        after player right clicks bedrock with:diamond_sword:
        - ratelimit <player> 1h
        - give <player.item_in_hand.with[display=Your Free Duplicate Sword].with[durability=0]>
        - narrate "<&b>Sword duplicated!"
```

![](images/dup_sword.png)

Этот скрипт позволяет игроку спуститься с алмазным мечом до бедрока и получить его починенную копию, но не чаще раза в час.

Как любой тег, `with` можно приписать в конец любого `ItemTag`. А раз он и сам возвращает `ItemTag`, несколько `with` можно ставить подряд, как в примере.

Такой же тег `with` есть и у материалов <span class="parens">(`MaterialTag`)</span>, чтобы так же работать с блоками.

### Изменение объекта в определении

Команда `adjust` умеет менять и объект, который лежит в определении: она применяет механизм и сразу кладёт результат обратно в это же определение. Пишется это так: `- adjust def:имя механизм:значение`.

Нужно это нечасто, но иногда очень выручает. Главное удобство — можно через `if` решать, какие механизмы применить, прежде чем что-то по-настоящему менять в мире.

Например:

```dscript_green
sword_duplicator:
    type: world
    events:
        after player right clicks bedrock with:diamond_sword:
        - ratelimit <player> 1h
        - define sword <player.item_in_hand>
        - adjust def:sword "display:Your Free Duplicate Sword"
        - if <player.location> matches lava:
            - adjust def:sword "lore:<&c>Forged in lava."
            - adjust def:sword durability:0
        - give <[sword]>
        - narrate "<&b>Sword duplicated!"
```

![](images/lava_sword.png)

Это тот же дубликатор мечей, но теперь копия чинится, только если игрок решится прыгнуть в лаву, прежде чем нажать на бедрок. <span class="parens">(Чтобы проверять скрипт без ожидания, закомментируйте `ratelimit`: поставьте `#` перед `-`.)</span>

Когда механизмов много, такая запись ещё и читается легче: изменения идут друг за другом, по строке на каждое.

### Свойства

**Свойства** — это система, которая описывает объекты без собственной «личности». Камень в руке ничем не отличается от другого такого же камня, а вот камень с другим названием — уже отличается. Свойства как раз и описывают, чем именно.

Обычно у каждого свойства есть один тег и один механизм. Тег читает текущее значение, механизм ставит новое. Часто к ним прилагаются дополнительные теги и механизмы для удобства. Но не наоборот: не каждый тег или механизм связан со свойством.

Заметнее всего свойства в описаниях объектов, которые Denizen использует внутри себя. Описание — это полная запись объекта, по которой его можно восстановить. Обычно перед ней стоит пометка типа, например `i@` для предметов. Видеть такие записи вы будете в основном в отладке.

#### Свойства предметов

Чаще всего свойства встречаются у предметов. Предмет в Denizen — это материал плюс набор свойств.

Например, ударьте кого-нибудь только что скрафченным алмазным мечом в режиме выживания и выполните `/ex narrate <player.item_in_hand>`. Вы увидите `i@diamond_sword[durability=1]`. Здесь у предмета одно свойство, `durability`, со значением `1` — столько прочности меч успел потерять. Несколько свойств разделяются точкой с запятой: `i@diamond_sword[display=Skullbuster;durability=1]`.

<span class="parens">(Помните: [не пишите такие записи в скриптах вручную](/guides/troubleshooting/common-mistakes#не-пишите-сырую-нотацию-объектов). Это внутренний формат данных, а не то, что стоит вставлять в скрипт.)</span>

Любой предмет — это его материал и его свойства. Любой предмет из инвентаря игрока можно так разобрать, и любое его свойство — прочитать или изменить.

#### Свойства материалов

У материалов, как и у предметов, нет «личности». Блок камня — это просто материал на каком-то месте. Пшеница чуть сложнее: это материал на месте плюс свойство `age`, возраст. В примере с `adjustblock` выше вы как раз меняли это свойство механизмом `age`.

Когда вы читаете материал блока, Denizen возвращает его вместе со свойствами. Например, `<player.cursor_on.material>` у созревшей пшеницы вернёт `m@wheat[age=7]`. Так можно проверить, дымит ли костёр, в каком состоянии редстоун или даже какие стороны у грибного блока.

#### Свойства сущностей

У сущностей тоже есть свойства. Их можно читать и менять так же, как свойства материалов, а увидеть все сразу — тегом `<EntityTag.describe>`. Например, `/ex narrate <player.target.describe>`, если смотреть на овцу, перекрашенную скриптом выше, вернёт очень длинную строку. Если её сократить, выглядит она примерно так:

```
e@sheep[age=0;aggressive=false;has_ai=true;...;color=orange;...]
```

Denizen собирает про овцу все данные и выдаёт их в виде `EntityTag` со свойствами. Свойства разделены точкой с запятой, а что хранится в каждом, зависит от самого свойства.

Свойства меняются командой `adjust`, а читаются тегами с тем же именем. Раз свойство называется `color`, значит, у `EntityTag` есть и механизм `color`, и тег `color`. Например, `/ex narrate "The <player.target.entity_type> you're looking at is colored <player.target.color>"` выведет что-то вроде `The SHEEP you're looking at is colored orange`.

#### Свойства прямо в скрипте

Иногда свойства удобно написать прямо в строке скрипта. Если нужен объект всего с парой свойств, проще указать их на месте, чем заводить для этого целый скрипт-контейнер.

Например:

```dscript_green
sand_cannon:
    type: world
    events:
        after player right clicks air with:sand:
        - shoot falling_block[fallingblock_type=sand] origin:<player> speed:1
```

Когда игрок нажимает ПКМ в воздух с песком в руке, скрипт выстреливает падающим блоком. Запись `[fallingblock_type=sand]` говорит, что падать должен именно песок.

```dscript_green
pumpkin_meloner:
    type: world
    events:
        after player right clicks pumpkin_stem with:golden_hoe:
        - modifyblock <context.location> melon_stem[age=7]
```

А этот скрипт превращает стебель тыквы в стебель арбуза, если нажать на него золотой мотыгой. `[age=7]` делает стебель сразу полностью выросшим.

Учтите: в квадратных скобках так можно писать только готовые значения, без тегов. Если значение нужно взять из тега, используйте `with`.

### Техническая документация

Новичкам эти ссылки сейчас не нужны, лучше идите дальше по руководству. Вернитесь к ним позже.

- [Команда adjust](https://denizenm-meta.middlexen.dev/Docs/Commands/adjust)
- [Команда adjustblock](https://denizenm-meta.middlexen.dev/Docs/Commands/adjustblock)
- [Команда inventory](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory)
- [Теги PropertyHolderObject](https://denizenm-meta.middlexen.dev/Docs/Tags/propertyholderobject)
- [Тег EntityTag.describe](https://denizenm-meta.middlexen.dev/Docs/Tags/entitytag.describe)
- [Все механизмы](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/)

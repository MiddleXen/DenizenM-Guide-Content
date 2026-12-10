Механизмы и свойства (Mechanisms & Properties)
----------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое механизм (Mechanism)?

**Механизмы** позволяют напрямую изменить отдельное свойство объекта — по сути это мини-команды внутри системы свойств.

Примеры использования механизмов в контейнерах:

```dscript_green
ultra_sword:
    type: item
    display name: Ultra Sword
    material: diamond_sword
    mechanisms:
        unbreakable: true
```

![](images/ultra_sword.png)

Здесь механизм `unbreakable: true` делает меч неразрушимым.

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

Здесь `entity`-скрипт задаёт зомби золотые мечи в обе руки и 80/80 здоровья.

### Команда `adjust`

Чтобы применить механизм к существующему объекту прямо во время работы скрипта, используется команда `adjust`:

```dscript_green
random_sheep_colors:
    type: world
    events:
        after player right clicks sheep with:stick:
        - adjust <context.entity> color:<context.entity.allowed_colors.random>
```

![](images/rainbow_sheep.gif)

При клике палкой по овце её цвет меняется на случайный.

### Команда `adjustblock`

Для изменения свойств материалов у блоков в мире ([список механизмов MaterialTag](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/materialtag)) используется `adjustblock`. Например, мгновенный рост растений:

```dscript_green
plant_grower:
    type: world
    events:
        after player right clicks block with:stick:
        - if <player.cursor_on.material.supports[age]>:
            - adjustblock <player.cursor_on> age:<player.cursor_on.material.maximum_age>
```

![](images/crop_growth.png)

### Как изменять предметы (`inventory adjust` и `.with`)

Попытка сделать `- adjust <player.item_in_hand> ...` **НЕ** сработает, потому что `<player.item_in_hand>` возвращает просто копию описания предмета, а не сам слот в инвентаре:

```dscript_red
flint_fancifier_bad:
    type: world
    events:
        after player right clicks block with:flint:
        - adjust <player.item_in_hand> "display:Fancy Flint"
        - adjust <player.item_in_hand> "lore:Built with Denizen!"
```

Правильный способ изменить предмет в инвентаре игрока — `inventory adjust`:

```dscript_green
flint_fancifier:
    type: world
    events:
        after player right clicks block with:flint:
        - inventory adjust slot:hand "display:Fancy Flint"
        - inventory adjust slot:hand "lore:Built with Denizen!"
```

![](images/fancy_flint.png)

#### Тег `.with[...]`

Если нужно не менять существующий предмет, а получить его изменённую копию (например, чтобы выдать через `give`), используйте `.with[...]`:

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

Такой же тег `.with` есть и у `MaterialTag` для блоков.

### Изменение объекта в определении (`adjust def:`)

Если нужно применить к объекту несколько механизмов с условиями `if`, удобно сохранить его в определение и изменять через `adjust def:имя`:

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

### Свойства (Properties)

Свойство обычно состоит из пары: тег (для чтения) и механизм (для записи). Во внутреннем отладочном представлении Denizen свойства отображаются в квадратных скобках.

#### Свойства предметов

Например, повреждённый алмазный меч в отладке выглядит как `i@diamond_sword[durability=1;display_name=Skullbuster]`. <span class="parens">(Помните: [не пишите сырую нотацию объектов](/guides/troubleshooting/common-mistakes#не-пишите-сырую-нотацию-объектов) вручную в скриптах.)</span>

#### Свойства материалов

Полностью выросшая пшеница в `<player.cursor_on.material>` отображается как `m@wheat[age=7]`.

#### Свойства сущностей

Список свойств сущности можно увидеть через `<EntityTag.describe>`:

```
e@sheep[age=0;has_ai=true;is_aware=true;color=orange;equipment=li@i@air|i@air|i@air|i@air|;health_data=8/8;speed=0.23]
```

Каждое свойство здесь можно прочитать тегом (`<player.target.color>`) и изменить механизмом (`adjust`).

#### Встроенный синтаксис свойств в скрипте

Когда нужно быстро указать 1–2 статических свойства без создания отдельного контейнера:

```dscript_green
sand_cannon:
    type: world
    events:
        after player right clicks air with:sand:
        - shoot falling_block[fallingblock_type=sand] origin:<player> speed:1
```

```dscript_green
pumpkin_meloner:
    type: world
    events:
        after player right clicks pumpkin_stem with:golden_hoe:
        - modifyblock <context.location> melon_stem[age=7]
```

Если внутри значений нужны динамические теги, используйте `.with[...]` или `adjust def:`.

### Техническая документация

- [Команда adjust](https://denizenm-meta.middlexen.dev/Docs/Commands/adjust)
- [Команда adjustblock](https://denizenm-meta.middlexen.dev/Docs/Commands/adjustblock)
- [Команда inventory](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory)
- [Теги PropertyHolderObject](https://denizenm-meta.middlexen.dev/Docs/Tags/propertyholderobject)
- [EntityTag.describe](https://denizenm-meta.middlexen.dev/Docs/Tags/entitytag.describe)
- [Список всех механизмов](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/)

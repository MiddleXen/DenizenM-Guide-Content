Оформление текста
-----------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что нового

В DenizenM можно красить не только текст, но и его тень, а прямо в строку вставлять иконки и головы игроков:

![](images/text_effects.png)

```dscript_green
text_effects:
    type: task
    script:
    - narrate "<&shadow_color[#ff4d6d]>Red shadow"
    - narrate "<&shadow_gradient[from=#51a2ff;to=#FFF085]>Shadow with a gradient"
    - narrate "<&dual_gradient[from=#51a2ff;to=#FFF085;s_from=#FFF085;s_to=#51a2ff]>Text and shadow gradients at once"
    - narrate "Price: 5 <&sprite[minecraft:items:item/emerald]>"
    - narrate "<&head[Notch]> Notch joined the party"
```

Это работает везде, где Denizen выводит текст: в чате, названиях и лоре предметов, заголовках, голограммах.

### Цвет тени

У каждой буквы в Minecraft есть тень. Обычно она тёмная, но её цвет можно задать:

- `<&shadow_color[#ff4d6d]>` — один цвет;
- `<&shadow_gradient[from=...;to=...]>` — плавный переход;
- `<&dual_gradient[from=...;to=...;s_from=...;s_to=...]>` — сразу два перехода. `from` и `to` для текста, `s_from` и `s_to` для тени.

Каждый из них действует до следующего цвета или до конца текста. Если нужно покрасить только часть, удобнее те же теги для отдельного куска: `.shadow_color[...]`, `.shadow_gradient[...]` и `.dual_gradient[...]`:

```dscript_green
- narrate "You got a <element[Legendary Sword].shadow_gradient[from=#ff8800;to=#ffee00]>!"
```

**Прозрачность.** Если её не указать, тень рисуется на 39% непрозрачности, примерно как обычная тень Minecraft. Поэтому `<&shadow_color[#ff4d6d]>` выглядит мягче, чем можно ожидать. Чтобы тень была сплошной, допишите две цифры прозрачности: `#ff4d6dff`. Подойдут и `with_alpha` у цвета, и четыре числа вроде `co@255,77,109,255`. Ноль убирает тень совсем: `<&shadow_color[<color[#51a2ff].with_alpha[0]>]>`.

В градиенте тени прозрачность тоже меняется плавно, так что тень может «растворяться» к концу строки:

```dscript_green
- narrate "<element[This shadow fades out as it goes].shadow_gradient[from=co@255,0,0,200;to=co@255,0,0,20]>"
```

**Где тень заканчивается.** `<&shadow_color[...]>` работает как код цвета: до следующего цвета или до `<&r>`. А `.shadow_color[...]` действует только на свой кусок и наружу не протекает.

### Иконки в тексте

`<&sprite[...]>` вставляет картинку из игры. В скобках — набор текстур и путь к картинке:

- `<&sprite[minecraft:items:item/emerald]>` — предмет;
- `<&sprite[minecraft:blocks:block/stone]>` — блок.

Иконки из вашего [ресурс-пака](/guides/non-denizen/resource-packs) тоже работают.

Если набор не указан, берётся `minecraft:blocks`, поэтому для блоков хватит короткой записи: `<&sprite[block/stone]>`. Для предметов набор нужен всегда: `minecraft:items:item/emerald`. Путь пишется без `textures/` и без `.png`. Картинка из своего пака указывается со своим пространством имён после набора: `<&sprite[minecraft:items:mypack:item/ruby]>`.

### Головы игроков

`<&head[Notch]>` показывает лицо игрока по нику. Ещё сюда можно передать UUID, `<player.skin_blob>` или текстуру в base64.

Восклицательный знак перед ником, `<&head[!Notch]>`, убирает внешний слой скина — шапки, очки и волосы поверх головы.

Скин по нику ищет сам клиент игрока, поэтому серверу доступ в интернет для этого не нужен. Ник длиннее 16 символов или то, что не похоже ни на ник, ни на UUID, ни на скин, превратится в голову Стива, а в отладке появится ошибка. Это защита: слишком длинный текст в чате отключил бы каждого, кто его увидит <span class="parens">(подробнее ниже)</span>.

Головы и иконки можно ставить и внутрь градиента. Они появятся один раз, а не на каждой букве.

Например, красивое сообщение о входе:

```dscript_green
join_message:
    type: world
    events:
        on player joins:
        - determine "<&head[<player.skin_blob>]> <&[emphasis]><player.name> <&[base]>joined the game"
```

### Клики без команд

Обычно текст в чате делают кликабельным через команду: нажали — игрок её выполнил. В DenizenM клик может отправить серверу своё событие, и никакой команды для этого не нужно:

```dscript_green
shop_link:
    type: task
    script:
    - narrate "<element[<&a><&lb>Buy a sword<&rb>].on_click[shop:buy iron_sword].type[CUSTOM]>"

shop_click:
    type: world
    events:
        on player custom click id:shop:buy:
        - choose <context.payload>:
            - case iron_sword:
                - give iron_sword
```

В `on_click` сначала идёт имя клика в виде `группа:действие`, а после пробела — любой текст. Событие получит их в `<context.id>` и `<context.payload>`.

Такие клики не нужно регистрировать, поэтому они переживают перезапуск сервера. Их можно положить в книгу или в лор предмета, и они продолжат работать.

Но помните: изменённый клиент может прислать любое имя и любой текст. Проверяйте `<context.payload>` так же, как [аргументы команды](/guides/basics/player-commands), и не продавайте игроку то, что просто написано в клике.

Несколько мелочей:

- Имя клика приводится к нижнему регистру: `Shop:Buy` придёт как `shop:buy`.
- Всегда пишите группу. Без неё имя получит группу `minecraft:`, и `on_click[buy ...]` придёт как `minecraft:buy`.
- Имя от текста отделяет только первый пробел, остальные пробелы остаются в тексте.
- Если текста нет, `<context.payload>` ничего не вернёт, поэтому читайте его с запасным значением: `<context.payload||>`.
- В переключателе можно писать шаблон: `on player custom click id:shop:*` поймает все клики группы `shop`.

### Если текст выглядит не так

Чтобы увидеть, что именно получит игрок, выведите текст через `to_raw_json`:

```dscript_green
- narrate "<element[Hello].shadow_color[#ff0000].to_raw_json>"
```

Там видно каждый кусок, его цвет и тень. Тень записана одним числом: `1694433280` — это красный на 39%, а `-65536` — сплошной красный.

**Огромный текст отключает игрока.** Одна строка внутри сообщения не может быть длиннее 65 535 байт — это ограничение самой игры. Если его превысить, сообщение не отправится, а игрок, которому оно было адресовано, вылетит с сервера. Чаще всего так бывает с `/ex narrate` огромного списка, например всех блоков области. Большие данные выводите в консоль или в файл через `log` либо обрезайте: `<[list].first[50]>`.

### Техническая документация

- [Тег &shadow_color](https://denizenm-meta.middlexen.dev/Docs/Tags/%26shadow_color)
- [Тег &sprite](https://denizenm-meta.middlexen.dev/Docs/Tags/%26sprite)
- [Тег &head](https://denizenm-meta.middlexen.dev/Docs/Tags/%26head)
- [Событие player custom click](https://denizenm-meta.middlexen.dev/Docs/Events/player%20custom%20click)

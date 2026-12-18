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

Тень можно сделать прозрачнее или убрать совсем, если добавить к цвету прозрачность от 0 до 255: `<&shadow_color[<color[#51a2ff].with_alpha[0]>]>`.

### Иконки в тексте

`<&sprite[...]>` вставляет картинку из игры. В скобках — набор текстур и путь к картинке:

- `<&sprite[minecraft:items:item/emerald]>` — предмет;
- `<&sprite[minecraft:blocks:block/stone]>` — блок.

Иконки из вашего [ресурс-пака](/guides/non-denizen/resource-packs) тоже работают.

### Головы игроков

`<&head[Notch]>` показывает лицо игрока по нику. Ещё сюда можно передать UUID, `<player.skin_blob>` или текстуру в base64.

Восклицательный знак перед ником, `<&head[!Notch]>`, убирает внешний слой скина — шапки, очки и волосы поверх головы.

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

### Техническая документация

- [Тег &shadow_color](https://denizenm-meta.middlexen.dev/Docs/Tags/%26shadow_color)
- [Тег &sprite](https://denizenm-meta.middlexen.dev/Docs/Tags/%26sprite)
- [Тег &head](https://denizenm-meta.middlexen.dev/Docs/Tags/%26head)
- [Событие player custom click](https://denizenm-meta.middlexen.dev/Docs/Events/player%20custom%20click)

Карты и вложенные ключи (Submapping)
------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что такое карта

Список хранит значения по порядку: первое, второе, третье. **Карта** (`MapTag`) хранит их по именам. Имя называется *ключом*, и по нему вы достаёте значение.

Карты удобны, когда у одной вещи несколько свойств. Сравните:

```dscript_yellow
- define sword_name Excalibur
- define sword_damage 12
- define sword_price 500
```

```dscript_green
- definemap sword name:Excalibur damage:12 price:500
- narrate "<[sword.name]> costs <[sword.price]> coins"
```

Во втором случае всё о мече лежит в одном определении. Его можно целиком передать в другой скрипт, сохранить во флаг или положить в список рядом с другими мечами.

### Создать карту: `definemap`

Короткую карту пишут в одну строку, как выше. Если данных больше, их удобнее расписать столбиком:

```dscript_green
- definemap kit:
    title: Starter Kit
    cost:
        coins: 50
        gems: 2
    items:
    - stone_sword
    - bread
```

Внутри карты может лежать что угодно, в том числе список <span class="parens">(`items`)</span> и другая карта <span class="parens">(`cost`)</span>. Карту внутри карты и называют *вложенной*.

### Прочитать: точка или `get`

Точка в имени определения означает «зайти внутрь»:

```dscript_green
# 2
- narrate <[kit.cost.gems]>
# bread
- narrate <[kit.items].get[2]>
# Вся карта cost: map@[coins=50;gems=2]
- narrate <[kit.cost]>
```

То же самое можно сделать тегом `.get[]`: `<[kit].get[title]>` и `<[kit.title]>` вернут одно и то же. Точка короче, и обычно пишут её. `get` нужен, когда карта пришла не из определения, например `<context.some_map.get[title]>`.

Если имя ключа лежит в другом определении, подставьте его тегом. Работают обе записи:

```dscript_green
- define key title
- narrate <[kit.<[key]>]>
- narrate <[kit].get[<[key]>]>
```

Если ключа нет, тег выдаст ошибку. Когда это нормальная ситуация, поставьте запасное значение: `<[kit.discount].if_null[0]>`.

### Изменить отдельный ключ

С точкой работает и обычный `define`. Карту создавать заранее не нужно, она появится сама:

```dscript_green
- define stats.kills 10
- define stats.deaths 3
- define stats.kills:++
# map@[kills=11;deaths=3]
- narrate <[stats]>
# Удалить один ключ
- define stats.deaths:!
```

[Действия с данными](/guides/basics/definitions) работают с ключами так же, как с обычными определениями: `:++`, `:+:`, `:->:` и остальные.

Есть и тег `.with[ключ].as[значение]`. Он не меняет карту, а возвращает *копию* с изменением. Это удобно, чтобы передать изменённый вариант дальше, не трогая оригинал:

```dscript_green
- define cheap_sword <[sword].with[price].as[100]>
```

### То же самое во флагах

[Флаги](/guides/basics/flags) понимают точку точно так же. Вот дома игроков, где у каждого игрока их может быть сколько угодно:

```dscript_green
home_task:
    type: task
    definitions: action|name
    script:
    - choose <[action]>:
        - case set:
            - flag <player> homes.<[name].escaped>:<player.location>
            - narrate "<&[base]>Home <&[emphasis]><[name]> <&[base]>saved."
        - case go:
            - if !<player.has_flag[homes.<[name].escaped>]>:
                - narrate "<&[error]>You have no home with that name."
                - stop
            - teleport <player> <player.flag[homes.<[name].escaped>]>
        - case list:
            - define names <player.flag[homes].keys.parse[unescaped].if_null[<list>]>
            - if <[names].is_empty>:
                - narrate "<&[error]>You have no homes yet."
                - stop
            - narrate "<&[base]>Your homes: <&[emphasis]><[names].formatted>"
```

Каждый дом — отдельный ключ внутри одного флага `homes`. Поэтому список всех домов получается сам собой: это ключи карты, `<player.flag[homes].keys>`.

Если бы дома лежали в отдельных флагах `home_base`, `home_farm` и так далее, получить их список было бы намного труднее.

Зачем здесь `.escaped`, разобрано на [странице про команды](/guides/basics/player-commands): без него точка в названии дома превратилась бы в ещё один уровень.

### Пройтись по карте

`foreach` умеет отдавать и ключ, и значение:

```dscript_green
- definemap prices apple:5 sword:120 bread:8
- foreach <[prices]> key:item as:price:
    - narrate "<[item]> costs <[price]>"
```

Ещё несколько полезных тегов:

| Тег | Что вернёт |
|---|---|
| `<[kit].keys>` | Список ключей верхнего уровня |
| `<[sword].values>` | Список значений |
| `<[kit].deep_keys>` | Все ключи вместе с вложенными: `title`, `cost.coins`, `cost.gems`, `items` |
| `<[kit].contains[title]>` | Есть ли такой ключ |
| `<[kit].size>` | Сколько ключей |
| `<[a].include[<[b]>]>` | Две карты вместе; при совпадении ключей побеждает вторая |

### Список карт

Список, где каждый элемент — карта, подходит почти для любых данных: товаров магазина, заданий, участников арены.

```dscript_green
- definemap item name:sword price:120
- define shop:->:<[item]>
- definemap item name:bread price:8
- define shop:->:<[item]>
- define sorted <[shop].sort_by_number[get[price]]>
- foreach <[sorted]> as:item:
    - narrate "<[item.name]> - <[item.price]> coins"
```

Про сортировку и отбор таких списков — на странице [Списки без циклов](/guides/advanced/list-filters).

### На чём легко споткнуться

#### Запись в корень стирает всё внутри

```dscript_red
- define data.name Steve
- define data.level 5
- define data hello
# Ошибка: ключа name больше нет, data теперь просто текст
- narrate <[data.name]>
```

Карта `data` целиком заменена словом `hello`. С флагами то же самое: `- flag <player> homes:x` сотрёт все дома. Иногда это как раз то, что нужно: `- flag <player> homes:!` удаляет всё вместе с вложенным одной командой.

#### Пустая карта остаётся

Если удалить из флага последний ключ, сам флаг не исчезнет. В нём останется пустая карта, и `<player.has_flag[homes]>` по-прежнему вернёт `true`. Поэтому, чтобы узнать, есть ли у игрока дома, проверяйте не флаг, а число ключей — как в примере выше.

#### Срок действия пропадает при записи внутрь

```dscript_red
- flag <player> quest:<map[target=zombie;amount=0]> expire:1d
# После этой строки флаг quest стал бессрочным
- flag <player> quest.amount:++
```

Любая запись во вложенный ключ снимает [срок действия](/guides/basics/flags) с внешнего флага. Если срок важен, держите его в отдельном флаге, например `quest_active`, и не пишите внутрь него.

#### Точка в ключе — это новый уровень

`- define scores.1.5 x` создаст не ключ `1.5`, а ключ `1`, внутри которого ключ `5`. Если имя ключа приходит от игрока или может содержать точку, пропускайте его через `.escaped`.

### Точка или теги — что быстрее

Оба способа стоят доли микросекунды, и выбирать по скорости между ними не нужно. Пишите то, что понятнее: точку — для чтения и изменения отдельных ключей, `definemap` — чтобы создать карту целиком, `.with` — когда нужна изменённая копия.

> **В DenizenM:** если значения для карты считаются долго, поставьте `~` перед командой: `- ~definemap stats:`. Карта посчитается в другом потоке и не будет тормозить сервер, а скрипт её дождётся. Пример есть на странице [Асинхронные скрипты](/guides/denizenm/async).

### Техническая документация

- [Тип MapTag](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/maptag)
- [Теги MapTag](https://denizenm-meta.middlexen.dev/Docs/Tags/maptag)
- [Команда definemap](https://denizenm-meta.middlexen.dev/Docs/Commands/definemap)

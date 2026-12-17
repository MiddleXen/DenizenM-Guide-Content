Списки без циклов: фильтры и сортировка
---------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем это нужно

Допустим, нужно выбрать из списка числа больше четырёх. С [циклом](/guides/basics/loops) это выглядит так:

```dscript_yellow
- define numbers <list[5|2|8|1|9]>
- define big <list>
- foreach <[numbers]> as:number:
    - if <[number]> > 4:
        - define big:->:<[number]>
- narrate <[big].formatted>
```

А так — с фильтром:

```dscript_green
- define numbers <list[5|2|8|1|9]>
- define big <[numbers].filter_tag[<[filter_value].is_more_than[4]>]>
- narrate <[big].formatted>
```

Оба варианта выведут `5, 8, and 9`. Второй короче, и сразу видно, что он делает: «оставить те, что больше четырёх».

А ещё он быстрее, и чем длиннее список, тем заметнее. На списке из 50 000 чисел похожий пример <span class="parens">(отобрать и умножить на два)</span> на тестовом сервере занял с `foreach` около 300 мс, а с тегами — около 8 мс. На десятке элементов разницы вы не заметите, там выбирайте то, что легче читать.

### Отобрать: `filter_tag`

`filter_tag` проходит по списку и для каждого элемента вычисляет тег в скобках. Вернулось `true` — элемент остаётся, нет — выбрасывается. Текущий элемент лежит в определении `<[filter_value]>`.

```dscript_green
- define low <server.online_players.filter_tag[<[filter_value].health.is_less_than[10]>]>
- narrate "Players in danger: <[low].parse_tag[<[parse_value].name>].formatted>"
```

Внутри скобок доступны и остальные определения скрипта:

```dscript_green
- define min 4
- define big <[numbers].filter_tag[<[filter_value].is_more_than[<[min]>]>]>
```

Исходный список не меняется. `filter_tag` возвращает новый, и его нужно сохранить в определение или сразу использовать.

### Преобразовать: `parse_tag`

`parse_tag` ничего не выбрасывает, а заменяет каждый элемент на то, что вернул тег. Элемент здесь называется `<[parse_value]>`.

```dscript_green
- define names <server.online_players.parse_tag[<[parse_value].name>]>
- narrate "Online: <[names].formatted>"
```

Был список игроков — стал список имён. В скобках можно писать не только один тег, но и текст вокруг него:

```dscript_green
- define lines <server.online_players.parse_tag[<[parse_value].name>: <[parse_value].health.round> HP]>
- narrate <[lines].separated_by[<n>]>
```

### Короткая запись: `filter` и `parse`

У обоих тегов есть короткие версии. В них пишут не тег целиком, а только его продолжение, без `<[parse_value]>` и угловых скобок:

| Полная запись | Короткая |
|---|---|
| `.parse_tag[<[parse_value].name>]` | `.parse[name]` |
| `.filter_tag[<[filter_value].is_more_than[4]>]` | `.filter[is_more_than[4]]` |

Короткая удобна для простых случаев вроде `.parse[name]`. Но элемент в ней может стоять только в начале: ни добавить текст вокруг, ни передать его в другой тег нельзя. Поэтому, когда условие становится хоть немного сложнее, пишите полную.

### Отсортировать

```dscript_green
- define numbers <list[5|10|8|1|9]>
# 1, 5, 8, 9, and 10
- narrate <[numbers].numerical.formatted>
# 10, 9, 8, 5, and 1
- narrate <[numbers].numerical.reverse.formatted>
```

`numerical` сортирует сами числа. Если же в списке игроки или предметы, нужно объяснить, *по какому* числу их сравнивать. Для этого есть `sort_by_number`, и в скобках у него короткая запись, как у `parse`:

```dscript_green
- define by_level <server.online_players.sort_by_number[xp_level]>
```

Порядок всегда от меньшего к большему, для обратного добавьте `.reverse`. Для сортировки по тексту есть `sort_by_value`.

Если нужен не весь порядок, а только один самый большой или маленький элемент, берите `highest` и `lowest`: `<server.online_players.highest[xp_level]>`.

### Всё вместе: таблица лидеров

Монеты хранятся во флаге `coins`, нужно вывести десять самых богатых игроков, включая тех, кто сейчас не на сервере:

```dscript_green
top_command:
    type: command
    name: top
    description: Shows the richest players.
    usage: /top
    permission: dscript.top
    script:
    - define top <server.players_flagged[coins].sort_by_number[flag[coins]].reverse.first[10]>
    - if <[top].is_empty>:
        - narrate "<&[error]>Nobody has any coins yet."
        - stop
    - narrate "<&[base]>Richest players:"
    - foreach <[top]> as:target:
        - narrate "<&[base]><[loop_index]>. <&[emphasis]><[target].name><&[base]> - <[target].flag[coins]>"
```

Длинный тег читается слева направо, как список действий: взять всех игроков с флагом `coins`, отсортировать по нему, перевернуть, чтобы богатые оказались первыми, и оставить десять.

Заметьте, что вывод всё равно сделан через `foreach`. Теги готовят данные, а цикл выполняет команды, и вместе они работают лучше всего.

### С картами то же самое

У [карт](/guides/advanced/submapping) есть свой `filter_tag`. В нём доступны и ключ, и значение: `<[filter_key]>` и `<[filter_value]>`. Вместо `parse_tag` — `parse_value_tag`, он меняет значения, а ключи оставляет.

```dscript_green
- define prices <map[apple=5;sword=120;bread=8]>
# apple и bread
- define cheap <[prices].filter_tag[<[filter_value].is_less_than[10]>]>
# Всё вдвое дороже
- define doubled <[prices].parse_value_tag[<[parse_value].mul[2]>]>
```

### Когда лучше `foreach`

- Для каждого элемента нужно **выполнить команды**: выдать предмет, телепортировать, подождать. Теги этого не умеют.
- Нужно **остановиться посередине** через `foreach stop`.
- Тег получается таким длинным, что вы сами перечитываете его дважды. Через месяц разобрать его будет ещё труднее. Разбейте его на несколько `define` или вернитесь к циклу.

### Частые ошибки

- **Ошибка внутри `filter_tag` выглядит как пустой список.** Если тег в скобках не сработал, он не вернул `true`, и элемент выброшен. Получили пустой список там, где не ждали, — посмотрите отладку, там будет сообщение о теге.
- **`filter_value` вместо `parse_value`.** У каждого тега своё имя элемента, перепутать их при копировании очень легко.
- **`sort_by_number` без скобок.** Для списка обычных чисел нужен `numerical`.

> **В DenizenM:** если список по-настоящему большой, обработку можно вынести из основного потока сервера: `- ~define result <[huge].filter_tag[...]>`. Подробнее о `~define` и о том, когда он себя не оправдывает, — на странице [Определения](/guides/basics/definitions).

### Техническая документация

- [ListTag.filter_tag](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.filter_tag)
- [ListTag.parse_tag](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.parse_tag)
- [ListTag.numerical](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.numerical)
- [ListTag.sort_by_number](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.sort_by_number)
- [ListTag.sort_by_value](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.sort_by_value)
- [ListTag.highest](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.highest)
- [ListTag.lowest](https://denizenm-meta.middlexen.dev/Docs/Tags/listtag.lowest)

Результат команды: аргумент save
--------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем это нужно

Большинство команд просто что-то делают: `narrate` пишет в чат, `heal` лечит. Но некоторые команды **создают** что-то новое. `spawn` создаёт сущность, `run` создаёт очередь, `drop` создаёт предмет на земле.

И тут возникает вопрос: как потом достучаться до того, что команда создала? Допустим, вы заспавнили волка и хотите дать ему имя. Обычные теги про этого волка ничего не знают: на сервере могут быть сотни других волков, и `<player>` на него тоже не указывает.

Для этого есть аргумент `save:`. Он сохраняет результат команды под выбранным вами именем, а тег `<entry[...]>` потом достаёт его обратно.

### Как это работает

```dscript_green
pet_wolf:
    type: task
    script:
    - spawn wolf <player.location.forward_flat[3]> save:pet
    - define wolf <entry[pet].spawned_entity>
    - adjust <[wolf]> "custom_name:<player.name>'s pet"
    - adjust <[wolf]> custom_name_visible:true
    - narrate "<&a>Meet your new pet!"
```

Разберём по строкам:

1. `spawn wolf ... save:pet` создаёт волка в трёх блоках перед игроком и запоминает результат под именем `pet`. Имя может быть любым, как и у определений.
2. `<entry[pet].spawned_entity>` достаёт из сохранённого результата заспавненную сущность. `pet` — ваше имя, `spawned_entity` — ключ, который знает команда `spawn`.
3. Дальше это обычный объект `EntityTag`, и с ним можно делать всё что угодно. Здесь мы даём волку имя и включаем его показ над головой.

Запустите `/ex run pet_wolf`:

![](images/save_pet_wolf.png)

Обратите внимание на вторую строку: результат сразу кладётся в определение `wolf`. Так делать не обязательно, можно писать `<entry[pet].spawned_entity>` в каждой строке. Но с определением короче, и сразу видно, что за объект у вас в руках. Это полезная привычка.

### Где узнать, что сохраняет команда

У каждой команды свои ключи, а у большинства команд их нет вовсе: `narrate` или `heal` сохранять нечего. Список ключей есть на странице команды в [мета-документации](https://denizenm-meta.middlexen.dev/Docs/Commands/spawn), в разделе **Tags**. Нужные строки выглядят так:

```text
<entry[saveName].spawned_entities> returns a list of entities that were spawned.
<entry[saveName].spawned_entity> returns the entity that was spawned (if you only spawned one).
```

Вместо `saveName` подставляете своё имя из `save:`, остальное пишете как есть.

Самые полезные для начала:

| Команда | Ключ | Что внутри |
|---|---|---|
| `spawn` | `spawned_entity` / `spawned_entities` | заспавненная сущность / список сущностей |
| `drop` | `dropped_entity` / `dropped_entities` | выброшенный предмет на земле / список |
| `give` | `leftover_items` | предметы, которые не влезли в инвентарь |
| `run` | `created_queue` | запущенная очередь |
| `shoot` | `shot_entity` | выпущенный снаряд |
| `create` | `created_npc` | созданный NPC <span class="parens">(нужен Citizens)</span> |
| `webget` | `result`, `failed`, `status` | ответ сайта, признак ошибки, HTTP-код |

### Пример: не влезло в инвентарь

Выдаём игроку много алмазов и сообщаем, влезло ли всё:

```dscript_green
big_gift:
    type: task
    script:
    - give diamond quantity:3000 save:gift
    - if <entry[gift].leftover_items.is_empty>:
        - narrate "<&a>Everything fit in your inventory!"
    - else:
        - narrate "<&e>Your inventory is full, the rest is on the ground."
```

Здесь `leftover_items` — список предметов, которые `give` не смог положить. Если он пуст, всё влезло.

Сам остаток бросать на землю не нужно: `give` делает это сам, по умолчанию всё, что не влезло, падает под ноги игроку. Если этого не хочется, добавьте к команде `ignore_leftovers`. Тогда на землю ничего не упадёт, а что делать с остатком, решаете вы, например сохранить его во флаг и выдать позже. Список в `leftover_items` есть в обоих случаях.

![](images/save_big_gift.png)

### Результат запущенного скрипта

С `run` ключ `created_queue` даёт саму запущенную очередь. Чаще всего из неё достают значение, которое скрипт вернул через `determine`:

```dscript_green
roll_dice:
    type: task
    script:
    - determine <util.random.int[1].to[6]>

dice_game:
    type: task
    script:
    - ~run roll_dice save:roll
    - narrate "<&a>You rolled <entry[roll].created_queue.determination.first>!"
```

`determination` — это список всего, что очередь вернула, поэтому берём `.first`.

Не забывайте про `~` перед `run`. Здесь `roll_dice` отрабатывает мгновенно, но стоит добавить в него `wait`, и без `~` вы прочитаете результат раньше, чем скрипт его вернёт. Подробнее об этом на странице [Запуск скриптов](/guides/basics/run-options).

![](images/save_dice_roll.png)

<span class="parens">(Для таких вычислений обычно удобнее [процедура](/guides/basics/procedures): её результат читается прямо тегом, без `save:` и `~`. Но если скрипт должен ещё и что-то делать в мире, остаётся `run`.)</span>

### Сколько живёт сохранённый результат

Сохранённое принадлежит **очереди**, в которой выполнилась команда. Отсюда три правила.

**`wait` результат не стирает.** Скрипт может ждать сколько угодно: пока он не закончил работу, сохранённое никуда не денется. Здесь волк заспавнен, через 5 секунд мы находим его через тот же `<entry[pet]>` и убираем:

```dscript_green
temp_pet:
    type: task
    script:
    - spawn wolf <player.location.forward_flat[3]> save:pet
    - narrate "<&e>This wolf will disappear in 5 seconds..."
    - wait 5s
    - remove <entry[pet].spawned_entity>
    - narrate "<&e>Gone!"
```

**Другой очереди он не виден.** Если сохранили в одном скрипте и сделали `run` другого, во втором `<entry[pet]>` не сработает. В консоли будет ошибка `Invalid saved entry ID 'pet.spawned_entity'`. Нужное передайте через определение (`def.pet:<entry[pet].spawned_entity>`) или используйте `inject`: он работает в той же очереди.

**Повторный `save:` с тем же именем перезаписывает старый.** В цикле это нормально, если результат сразу забрать:

```dscript_green
three_pets:
    type: task
    script:
    - define pets <list>
    - repeat 3:
        - spawn wolf <player.location.forward_flat[3]> save:pet
        - define pets:->:<entry[pet].spawned_entity>
    - narrate "<&a>Spawned <[pets].size> wolves."
```

На каждом круге `pet` указывает на нового волка, и мы тут же добавляем его в список `pets`. После цикла все три волка лежат в списке.

Строчка `define pets <list>` здесь не обязательна. Если определения `pets` ещё нет, `define pets:->:...` само создаст список и положит в него первый элемент. Пустой список в начале просто делает скрипт понятнее: сразу видно, что `pets` будет списком.

### Не делайте имя динамическим

Частая ошибка — давать сохранению имя из тега, чтобы «каждый раз было своё»:

```dscript_red
three_pets:
    type: task
    script:
    - repeat 3:
        - spawn wolf <player.location.forward_flat[3]> save:pet_<[value]>
    - narrate "First wolf: <entry[pet_1].spawned_entity>"
```

Формально это сработает, но читать и чинить такой скрипт тяжело. Имя сохранения должно быть таким же постоянным, как имя определения. Если результатов несколько, складывайте их в список, как в примере выше.

### Когда без `~` не обойтись

Некоторые команды выдают результат не сразу, а когда закончат работу. Прежде всего это `webget`: ответ от сайта приходит не мгновенно. Такие команды нужно ждать через `~`, иначе сохранённого результата ещё не будет:

```dscript_blue
- ~webget https://example.com save:page
- if <entry[page].failed>:
    - narrate "<&c>The site didn't answer."
- else:
    - narrate "Got <entry[page].result.length> characters back."
```

Если в описании ключа в мете написано что-то вроде «Only works when you ~wait for the command», это как раз тот случай.

### Частые ошибки

- **Опечатка в ключе.** `<entry[pet].spawned_entitys>` просто не сработает. Сверяйтесь с разделом Tags в мете.
- **Читаете сохранение в другой очереди.** После `run` оно остаётся в старой очереди, см. выше.
- **Забыли `~`** у `run`, `webget` и других команд, которые заканчивают работу не сразу.
- **`save:` у команды, которой нечего сохранять.** `- narrate "hi" save:x` ошибки не даст, но и прочитать из `<entry[x]>` будет нечего.
- **Динамические имена** вроде `save:pet_<[value]>`. Используйте постоянное имя и список.

> **В DenizenM:** `save:` работает и с асинхронным запуском. После `- ~run heavy_task async save:result` результат читается так же: `<entry[result].created_queue.determination.first>`. Скрипт при этом считался в отдельном потоке и не нагружал сервер. Это возможность только DenizenM.

### Техническая документация

Новичкам эти ссылки сейчас не нужны, лучше идите дальше по руководству. Вернитесь к ним позже.

- [Аргумент save](https://denizenm-meta.middlexen.dev/Docs/Languages/the%20save%20argument)
- [Команда spawn](https://denizenm-meta.middlexen.dev/Docs/Commands/spawn)
- [Команда give](https://denizenm-meta.middlexen.dev/Docs/Commands/give)
- [Команда webget](https://denizenm-meta.middlexen.dev/Docs/Commands/webget)

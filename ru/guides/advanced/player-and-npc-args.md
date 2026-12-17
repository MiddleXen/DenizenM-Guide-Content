Аргументы player и npc
----------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Зачем это нужно

Когда игрок ломает блок или вводит команду, скрипт знает, кто это сделал: `<player>` возвращает этого игрока, `narrate` пишет ему, `give` выдаёт предмет ему. Такого игрока называют *привязанным*. Он хранится в [очереди](/guides/basics/queues) и доступен всем её командам.

Но нужный игрок не всегда тот, кто привязан:

- игрок погиб, а наградить надо убийцу;
- один игрок пишет команду, а предмет должен получить другой;
- скрипт сработал по таймеру, и игрока в нём нет вообще.

Для этого у любой команды есть аргумент `player:`. Он подменяет привязанного игрока на одну строку.

### Аргумент `player:`

Награда за убийство другого игрока:

```dscript_green
kill_reward:
    type: world
    events:
        after player dies by:player:
        - narrate "<&[base]>You were killed by <&[emphasis]><context.damager.name><&[base]>."
        - give gold_nugget player:<context.damager>
        - narrate "<&[base]>You got a nugget for the kill." player:<context.damager>
```

В событии смерти привязан погибший, поэтому первый `narrate` пишет ему. В двух следующих строках указан `player:`, и они работают уже с убийцей.

Важно помнить три вещи:

- **Подмена действует на одну строку.** На следующей строке `<player>` — снова погибший.
- **Подменяются и теги.** В строке с `player:<context.damager>` тег `<player.name>` вернёт имя убийцы, и неважно, стоит тег до аргумента или после него.
- **Это нужно не всем командам.** `player:` имеет смысл там, где команда сама берёт привязанного игрока: `give`, `narrate`, `title`, `actionbar`. Если игрок в команде указан прямо, как в `- teleport <player> ...` или `- flag <player> ...`, просто напишите нужного на его месте. На `player:` в `define` и `flag` Denizen даже выдаст ошибку с такой подсказкой.

#### Оба игрока в одной строке

Раз `player:` подменяет и теги, прежний игрок в этой строке недоступен. Если нужны оба, сохраните первого в определение:

```dscript_red
gift_bad:
    type: task
    definitions: target
    script:
    - give diamond player:<[target]>
    # Получатель увидит здесь своё же имя
    - narrate "<player.name> sent you a diamond!" player:<[target]>
```

```dscript_green
gift_good:
    type: task
    definitions: target
    script:
    - define sender <player>
    - give diamond player:<[target]>
    - narrate "<[sender].name> sent you a diamond!" player:<[target]>
```

### Запуск скрипта от имени другого игрока

Чаще всего `player:` нужен вместе с `run`. Новая очередь получает указанного игрока, и внутри неё `<player>` — это он:

```dscript_green
heal_task:
    type: task
    script:
    - heal
    - narrate "<&[base]>You have been healed, <player.name>!"

heal_everyone:
    type: task
    script:
    - foreach <server.online_players> as:target:
        - run heal_task player:<[target]>
```

`heal_task` ничего не знает о том, кто его запустил, и работает с любым игроком. Без `player:` скрипт, запущенный через `run`, получает того же игрока, что был у запустившего.

Так удобно и проверять скрипты из консоли сервера. Там привязанного игрока нет, поэтому его указывают явно: `ex run heal_task player:<server.match_player[Steve]>`.

### Сменить игрока надолго: `__player`

Если с другим игроком нужно выполнить не одну строку, а целый блок, писать `player:` в каждой утомительно. Для этого есть особое определение `__player`, с двумя подчёркиваниями. Записав в него игрока, вы меняете привязанного игрока у всей очереди.

Удобнее всего это в `foreach`:

```dscript_green
daily_bonus:
    type: world
    events:
        on system time 12:00:
        - foreach <server.online_players> as:__player:
            - flag <player> coins:+:50
            - give bread
            - narrate "<&[base]>Daily bonus! You have <&[emphasis]><player.flag[coins]> <&[base]>coins."
```

По времени срабатывает событие без игрока, но внутри цикла `<player>` — это очередной игрок из списка, и все команды работают с ним.

То же самое можно сделать обычным `define`: `- define __player <[target]>`. Только не забывайте, что назад само ничего не вернётся: прежний игрок останется подменённым до конца скрипта. Если он ещё понадобится, сохраните его заранее.

### Сообщение сразу многим

Для рассылки цикл не нужен, у `narrate` есть аргумент `targets:`. Но он не меняет привязанного игрока, и на этом легко попасться:

```dscript_red
- narrate "Hello, <player.name>!" targets:<server.online_players>
```

Такое сообщение *все* увидят с одним и тем же именем — привязанного игрока. Чтобы каждый увидел своё, добавьте `per_player`:

```dscript_green
- narrate "Hello, <player.name>!" targets:<server.online_players> per_player
```

### Аргумент `npc:`

С NPC из [Citizens](/guides/background/denizen-citizens) всё точно так же: есть привязанный NPC, тег `<npc>`, аргумент `npc:` и определение `__npc`. Некоторые команды, например `sit` или `walk`, по умолчанию управляют привязанным NPC, и аргумент позволяет выбрать другого:

```dscript_blue
- sit npc:<[some_npc]>
```

### Если что-то пошло не так

- **`... is an invalid player!`** — в `player:` попало не то: ник вместо игрока, опечатка или пустое определение. Ник нужно сначала превратить в игрока тегом `<server.match_player[ник]>`. Учтите, что `run` при этом всё равно запустится, просто без игрока.
- **`Missing player for player tag.`** — скрипт использует `<player>`, а игрока в очереди нет. Обычно так бывает в событиях сервера, в `delta time` и при запуске из консоли.

### Техническая документация

- [Аргументы player и npc](https://denizenm-meta.middlexen.dev/Docs/Languages/the%20player%20and%20npc%20arguments)
- [Команда narrate](https://denizenm-meta.middlexen.dev/Docs/Commands/narrate)
- [Команда run](https://denizenm-meta.middlexen.dev/Docs/Commands/run)

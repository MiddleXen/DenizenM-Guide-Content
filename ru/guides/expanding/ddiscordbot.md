Denizen и Discord: dDiscordBot
------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Введение

**dDiscordBot** — плагин-аддон для Denizen, добавляющий команды, события и теги для работы с Discord API. С его помощью можно написать полноценного Discord-бота прямо на скриптах Denizen.

### Что он умеет?

В отличие от универсальных библиотек вроде [Discord.Net](https://github.com/discord-net/Discord.Net) или [JDA](https://github.com/DV8FromTheWorld/JDA), dDiscordBot заточен под интеграцию Minecraft-сервера с Discord:

- Отправка, получение и ответы на сообщения (включая файлы, embed-блоки и кнопки)
- Слэш-команды (`/command`)
- Управление ролями и многое другое

### Для чего это нужно?

Самые частые задачи: привязка аккаунтов Discord и Minecraft, мост чата между игрой и Discord, публикация объявлений и просмотр статистики сервера из Discord.

### Создание бота

Создать бота можно по любому базовому гайду, например [этому](https://discordpy.readthedocs.io/en/stable/discord.html).

Обязательно включите на странице бота `Server Members Intent` и `Message Content Intent`. Для ссылки приглашения на вкладке OAuth2 отметьте `bot` и `applications.commands` (или подставьте свой client ID в `https://discord.com/oauth2/authorize?scope=bot%20applications.commands&permissions=0&client_id=1234`).

### Установка на сервер

dDiscordBot устанавливается отдельным jar-файлом в папку `plugins`: [Скачать dDiscordBot](https://ci.citizensnpcs.co/job/dDiscordBot/). После установки перезапустите сервер.

### Подключение бота

Для подключения используется команда [`discordconnect`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordconnect).

Токен бота хранится безопасно в файле `plugins/Denizen/secrets.secret`, например `discord_bot_token: 123.abc`, и читается через тег `<secret[discord_bot_token]>`.

Обычно подключение выполняют один раз при запуске сервера через событие [`server start`](https://denizenm-meta.middlexen.dev/Docs/Events/server%20start) с [waitable-префиксом `~`](https://denizenm-meta.middlexen.dev/Docs/Languages/waitable):

```dscript_green
connect_to_discord:
    type: world
    events:
        after server start:
        - ~discordconnect id:mybot token:<secret[discord_bot_token]>
```

### Отправка сообщений

Команда [`discordmessage`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordmessage) принимает аргумент `channel:` — объект [`DiscordChannelTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordChannelTag) или ID канала ([как найти ID в Discord](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)). Удобно сохранить канал в серверный флаг: `/ex flag server discord_botspam:<discord[mybot].group[Denizen].channel[bot-spam]>`.

```dscript_green
send_a_message:
    type: task
    script:
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> "Hello, world!"
```

#### Оформленные сообщения: Embeds

![](images/discord_embed.png)

Embed создаётся тегом [`discord_embed`](https://denizenm-meta.middlexen.dev/Docs/Tags/discord_embed) ([`DiscordEmbedTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordEmbedTag)) с помощью [`with[key].as[value]`](https://denizenm-meta.middlexen.dev/Docs/Tags/discordembedtag.with.as), [`with_map`](https://denizenm-meta.middlexen.dev/Docs/Tags/discordembedtag.with_map) или [`definemap`](https://denizenm-meta.middlexen.dev/Docs/Commands/definemap):

```dscript_green
send_an_embed:
    type: task
    script:
    - define embed <discord_embed.with_map[title=Example Bot;description=Wow! This bot sure is a bot;timestamp=<util.time_now>;color=#00FFFF]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> <[embed]>
```

Для переноса строки используйте тег `<n>`.

### Автоматические ответы и мост чата

Событие [`discord message received`](https://denizenm-meta.middlexen.dev/Docs/Events/discord%20message%20received) реагирует на сообщения в Discord:

```dscript_green
ping_pong:
    type: world
    events:
        after discord message received:
        - if <context.new_message.text.contains_text[ping]>:
            - ~discordmessage id:mybot reply:<context.new_message> Pong!
            # или: - ~discordmessage id:mybot channel:<context.new_message.channel> Pong!
```

![](images/acikek_pingpong.png)

#### Пример: мост чата

Из Minecraft в Discord через [`player chats`](https://denizenm-meta.middlexen.dev/Docs/Events/player%20chats) (в Discord используется [Markdown](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-)):

```dscript_green
chat_bridge:
    type: world
    events:
        after player chats:
        - define message "**<player.name>**: <context.message>"
        - ~discordmessage id:mybot channel:<server.flag[discord_chatrelay]> <[message]>
```

Из Discord в Minecraft (объект [`DiscordMessageTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordMessageTag)):

```dscript_blue
chat_bridge:
    type: world
    events:
        # Замените '12345' на реальный ID вашего канала.
        after discord message received channel:12345:
        - announce "[<blue>Discord<&r>] <&lt><context.new_message.author.name><&gt> <context.new_message.text>"
```

### Слэш-команды (Slash Commands)

![](images/discord_slashcommands.png)

Слэш-команду нужно зарегистрировать **один раз** через [`discordcommand`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordcommand). Для тестов указывайте `group:` (регистрация глобальной команды может занимать до часа).

```dscript_blue
create_lastlogin:
    type: task
    script:
    - definemap options:
        1:
            type: string
            name: player
            description: The Minecraft player's name
            required: true

    - ~discordcommand id:mybot create name:lastlogin "description:Displays a player's last login time." "group:<discord[mybot].group[My server]>" options:<[options]>
```

Обработка выполняется через событие [`discord slash command`](https://denizenm-meta.middlexen.dev/Docs/Events/discord%20slash%20command) и команду [`discordinteraction`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordinteraction) (на взаимодействие нужно ответить или сделать `defer` в течение 5 секунд; подробнее об ограничениях [здесь](https://gist.github.com/MinnDevelopment/b883b078fdb69d0e568249cc8bf37fe9)):

#### Пример: команда `/lastlogin`

```dscript_green
lastlogin:
    type: world
    events:
        on discord slash command name:lastlogin:
        - ~discordinteraction defer interaction:<context.interaction>
        - ~discordinteraction reply interaction:<context.interaction> "Hello, world!"
```

![](images/lastlogin_helloworld.png)

Полноценный вариант с проверкой пользовательского ввода (см. [Частые ошибки: Не доверяйте игрокам](/guides/troubleshooting/common-mistakes#не-доверяйте-игрокам)), [`is_online`](https://denizenm-meta.middlexen.dev/Docs/Tags/playertag.is_online), [`last_played_time`](https://denizenm-meta.middlexen.dev/Docs/Tags/playertag.last_played_time) ([`TimeTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/timetag), [`format_discord`](https://denizenm-meta.middlexen.dev/Docs/Tags/timetag.format_discord), [`format`](https://denizenm-meta.middlexen.dev/Docs/Tags/timetag.format)):

```dscript_green
lastlogin:
    type: world
    events:
        on discord slash command name:lastlogin:
        - ~discordinteraction defer interaction:<context.interaction>

        - define player <server.match_offline_player[<context.options.get[player].if_null[<empty>]>].if_null[null]>

        - if <[player]> == null:
            - ~discordinteraction reply interaction:<context.interaction> "That name is invalid, or that player has never joined!"
            - stop

        - if <[player].is_online>:
            - ~discordinteraction reply interaction:<context.interaction> "**<[player].name>** is online!"
        - else:
            - define message "**<[player].name>** was last seen: <[player].last_played_time.format_discord>"
            - ~discordinteraction reply interaction:<context.interaction> <[message]>
```

![](images/acikek_lastlogin.gif)

### Компоненты: кнопки и выпадающие списки

Кнопки ([`DiscordButtonTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordButtonTag), [`<discord_button>`](https://denizenm-meta.middlexen.dev/Docs/tags/discord_button), [свойства](https://denizenm-meta.middlexen.dev/Docs/Tags/discordbuttontag.with.as)) и списки ([`DiscordSelectionTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordSelectionTag), [свойства](https://denizenm-meta.middlexen.dev/Docs/Tags/discordselectiontag.with.as)) прикрепляются через аргумент `rows:`.

#### Кнопки

```dscript_green
buttons:
    type: task
    script:
    - define click_me <discord_button.with[id].as[click_me].with[label].as[Click me!].with[style].as[success]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> rows:<[click_me]> Buttons!
```

Несколько рядов кнопок:

```dscript_green
buttons:
    type: task
    script:
    - definemap buttons:
        1:
            1: <discord_button.with[id].as[first].with[label].as[Click me!].with[style].as[primary]>
            2: <discord_button.with[id].as[second].with[label].as[No, click me!].with[style].as[secondary]>
        2:
            1: <discord_button.with[id].as[secondrow_first].with[label].as[This row's better!].with[style].as[danger]>
            2: <discord_button.with[id].as[https://denizenscript.com].with[label].as[This column's best!].with[style].as[link]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> rows:<[buttons]> Buttons!
```

Обработка нажатия кнопки:

```dscript_green
click_me:
    type: world
    events:
        on discord button clicked id:click_me:
        - ~discordinteraction defer interaction:<context.interaction>
        - ~discordinteraction reply interaction:<context.interaction> "Hello, <context.interaction.user.name>!"
```

![](images/button_reply.png)

#### Выпадающие списки (Selection Menus)

```dscript_green
selection_menu:
    type: task
    script:
    - definemap options:
        1:
            label: Good
            value: mood_good
            description: I'm doing well.
            emoji: 🙂
        2:
            label: Better
            value: mood_better
            description: I'm doing wonderfully!
            emoji: 😃
        3:
            label: Best
            value: mood_best
            description: I'm on top of the world!
            emoji: 🤩

    - define menu <discord_selection.with[id].as[mood_menu].with[options].as[<[options]>]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> rows:<[menu]> "How are you today?"

mood_menu:
    type: world
    events:
        on discord selection used id:mood_menu:
        - ~discordinteraction defer interaction:<context.interaction>

        - choose <context.option.get[value]>:
            - case mood_good:
                - define message "I'm glad."
            - case mood_better:
                - define message "Wow, that's great!"
            - case mood_best:
                - define message "Downright incredible!"

        - ~discordinteraction reply interaction:<context.interaction> <[message]>
```

![](images/selection_menu.gif)

### Что попробовать дальше

См. раздел [Для чего это нужно?](#для-чего-это-нужно) — можно объединить кнопки со списками, делать приватные (ephemeral) ответы или команду информации об игроке.

### Частые проблемы

- Проверьте, что у бота включён `Server Members Intent`.
- Убедитесь, что у бота есть права на просмотр и отправку сообщений в канале.
- Ошибка `50001: Missing Access` при создании слэш-команд означает, что бот был добавлен без `applications.commands`.
- Следите за консолью и см. страницу [Поиск и исправление ошибок](/guides/first-steps/problem-solving).

### Техническая документация

- [Команды dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Commands/discor)
- [Теги dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Tags/discor)
- [События dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Events/discord)
- [GitHub dDiscordBot](https://github.com/DenizenScript/dDiscordBot)
- [Документация Discord API](https://discord.com/developers/docs/reference)

Denizen и Discord: dDiscordBot
------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Что это

dDiscordBot — **дополнительный плагин** для Denizen. Он добавляет команды, события и теги для работы с Discord. Проще говоря, с ним можно сделать полноценного Discord-бота прямо на Denizen!

### Что он умеет

Для Discord API есть много библиотек на разных языках, например [Discord.Net](https://github.com/discord-net/Discord.Net) или [JDA](https://github.com/DV8FromTheWorld/JDA). Они стараются покрыть **весь** Discord API.

Denizen же сделан для серверов Minecraft. Поэтому dDiscordBot даёт прежде всего то, что пригодится серверу Minecraft для связи с Discord. Например:

- отправлять сообщения, получать их и отвечать на них;
  - прикреплять файлы, встраиваемые блоки (embed) и кнопки;
- создавать слэш-команды и отвечать на них;
- управлять ролями;

...и многое другое.

### Зачем он нужен

У многих серверов Minecraft есть сообщество в Discord. Это место для общения вне игры, и людям в Discord часто хочется взаимодействовать с теми, кто сейчас в игре, и наоборот.

Чаще всего делают привязку аккаунтов, которая подтверждает, что пользователь Discord — это такой-то игрок на сервере, и мост чата между Discord и Minecraft. А ещё можно пересылать объявления, проводить события сразу на обеих площадках или давать пользователям Discord узнавать что-то о сервере.

### Создаём бота

Как создать аккаунт бота, рассказано во многих инструкциях, например [в этой](https://discordpy.readthedocs.io/en/stable/discord.html).

На странице бота обязательно включите `Server Members Intent` и `Message Content Intent`.

Чтобы получить ссылку для приглашения бота на сервер, откройте на странице разработчика вкладку «OAuth2» и отметьте `bot`. Если собираетесь делать слэш-команды, отметьте ещё `applications.commands`.

Или просто возьмите готовую ссылку: `https://discord.com/oauth2/authorize?scope=bot%20applications.commands&permissions=0&client_id=1234` и замените `1234` в конце на ID приложения вашего бота.

Права боту на странице «OAuth2» обычно лучше не выдавать: от этого в настройках ролей на вашем сервере Discord появляется беспорядок. Выдайте их потом обычной ролью.

### Ставим на сервер

Раз dDiscordBot — дополнительный плагин, его нет в самом jar-файле Denizen. У него свой jar, который нужно скачать и положить в папку `plugins`. [Скачать можно здесь.](https://ci.citizensnpcs.co/job/dDiscordBot/)

После первой установки сервер нужно перезапустить. После этого у вас появятся команды, теги и события для Discord.

> **В DenizenM:** dDiscordBot собирается для обычного Denizen. Если с DenizenM что-то из него не заработает, напишите нам в [нашем Discord](https://discord.gg/F2nftfP3nq).

### Входим в аккаунт бота

Итак, бот создан на странице приложений Discord, добавлен на ваш сервер Discord, а dDiscordBot стоит на сервере Minecraft. Осталось войти в аккаунт бота с сервера Minecraft.

Для этого есть [команда `discordconnect`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordconnect).

Из соображений безопасности токен передаётся через SecretTag: его кладут в файл `plugins/Denizen/secrets.secret`. Добавьте туда строку вроде `discord_bot_token: 123.abc`, заменив `123.abc` на токен со страницы приложения.

<span class="parens">Токен — это пароль бота. Не показывайте его никому, не выкладывайте в скриптах и не вставляйте в чат. Если он всё-таки утёк, сразу сгенерируйте новый на странице приложения.</span>

У `discordconnect` есть аргумент `id`. Это любое имя, которое вам удобно, например `mybot`, `ticketbot` или `relay`. Оно нужно, чтобы различать ботов, если их на сервере несколько. Почти все команды для Discord требуют этот аргумент, просто каждый раз пишите тот же самый.

Подключаться и отключаться можно когда угодно, но *нужно* это сделать всего один раз — обычно сразу после запуска сервера, в [событии `server start`](https://denizenm-meta.middlexen.dev/Docs/Events/server%20start). И не забудьте [ждать её через `~`](https://denizenm-meta.middlexen.dev/Docs/Languages/waitable), как и все остальные команды для Discord.

```dscript_green
connect_to_discord:
    type: world
    events:
        after server start:
        - ~discordconnect id:mybot token:<secret[discord_bot_token]>
```

### Отправляем сообщение

Теперь можно отправить первое сообщение. У [команды `discordmessage`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordmessage) есть аргумент `channel` — канал Discord, куда бот напишет. Конечно, у бота должно быть право видеть этот канал и писать в него. В `channel` можно передать [объект канала](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordChannelTag), если он у вас есть, или просто ID канала. Как увидеть ID в Discord, [рассказано здесь](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

Если канал или сервер понадобится часто, сохраните его во флаг. Например, прямо в игре: `/ex flag server discord_botspam:<discord[mybot].group[Denizen].channel[bot-spam]>`, подставив свои названия. Посмотрите в отладку, правильно ли всё заполнилось, а проверить можно командой `/ex narrate <server.flag[discord_botspam].name>`.

Вот как отправка сообщения выглядит в простом task-скрипте:

```dscript_green
send_a_message:
    type: task
    script:
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> "Hello, world!"
```

#### Сообщения покрасивее: embed

Если вы общались с ботами в Discord <span class="parens">(надеемся, что да, раз делаете своего!)</span>, то знаете, что они часто отвечают не простым текстом, а оформленными блоками. Такие блоки называются embed.

![](images/discord_embed.png)

В Denizen за них отвечает [объект DiscordEmbedTag](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordEmbedTag). Отправляется он той же командой `discordmessage`, только вместо текста сообщения передаётся embed.

`DiscordEmbedTag` — по сути обёртка над картой с данными. Проще всего создать его [тегом `discord_embed`](https://denizenm-meta.middlexen.dev/Docs/Tags/discord_embed) и заполнить через [`DiscordEmbedTag.with[ключ].as[значение]`](https://denizenm-meta.middlexen.dev/Docs/Tags/discordembedtag.with.as) или [`DiscordEmbedTag.with_map`](https://denizenm-meta.middlexen.dev/Docs/Tags/discordembedtag.with_map).

Ключей у embed много, все они перечислены в документации объекта. Чаще всего нужны заголовок и описание.

Простой embed можно собрать прямо в строке через `with_map`. Если данных больше, особенно с тегами, надёжнее `with[...].as[...]` или [команда `definemap`](https://denizenm-meta.middlexen.dev/Docs/Commands/definemap): так ничего не разберётся неправильно.

Простой пример в одну строку:

```dscript_green
send_an_embed:
    type: task
    script:
    - define embed <discord_embed.with_map[title=Example Bot;description=Wow! This bot sure is a bot;timestamp=<util.time_now>;color=#00FFFF]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> <[embed]>
```

Тег `<n>` делает перенос строки в любом сообщении или embed.

### Автоматические ответы

Теперь пусть бот отвечает сам! [Событие `discord message received`](https://denizenm-meta.middlexen.dev/Docs/Events/discord%20message%20received) срабатывает, когда кто-то пишет сообщение, и по его тексту можно что-нибудь сделать. Например, ответить в тот же канал. Вот бот, который отвечает «Pong!», если в сообщении есть «ping»:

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

#### На практике: мост чата

Теперь у вас есть всё, чтобы сделать мост чата. Простой мост состоит из двух частей:

- игрок пишет в чат Minecraft — сообщение уходит в канал Discord;
- пользователь пишет в этот канал Discord — сообщение видят все игроки на сервере.

Начнём с первой части. Здесь поможет [событие `player chats`](https://denizenm-meta.middlexen.dev/Docs/Events/player%20chats), а дальше — та же команда `discordmessage`, что и в первом примере. Не забудьте добавить ник игрока, иначе в Discord не поймут, кто пишет.

Учтите, что текст в Discord оформляется через [Markdown](https://support.discord.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-). Теги оформления Minecraft вроде `<bold>` там не работают.

```dscript_green
chat_bridge:
    type: world
    events:
        after player chats:
        - define message "**<player.name>**: <context.message>"
        - ~discordmessage id:mybot channel:<server.flag[discord_chatrelay]> <[message]>
```

Отлично! Теперь вторая часть. Снова пригодится событие `discord message received`, только пересылать нужно сообщения из одного определённого канала. Для этого у события есть переключатель `channel`. А раз сообщение покажется в Minecraft, оформлять его нужно тегами Minecraft, а не Markdown.

Полученный [объект `DiscordMessageTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordMessageTag) — это не только текст: у него можно узнать автора, канал, ID и многое другое.

```dscript_blue
chat_bridge:
    type: world
    events:
        # Вместо '12345' подставьте скопированный ID канала.
        # К сожалению, теги вроде server.flag пока не работают в строке события.
        after discord message received channel:12345:
        # например: [Discord] <acikek> Hello!
        - announce "[<blue>Discord<&r>] <&lt><context.new_message.author.name><&gt> <context.new_message.text>"
```

### Слэш-команды

Слэш-команды — способ попросить бота что-то сделать. Они встроены в сам Discord, поэтому подсказка по команде видна прямо при вводе. Начните сообщение с `/` — и увидите список. Попробуйте!

![](images/discord_slashcommands.png)

С dDiscordBot можно делать свои слэш-команды. Вместе с кнопками и меню выбора они относятся к так называемым взаимодействиям (interactions).

**Слэш-команду достаточно создать один раз.** Если создать команду с тем же именем снова, существующая просто обновится.

Когда кто-то использует слэш-команду, ответить нужно в течение 5 секунд. Но это не значит, что за 5 секунд нужно успеть написать ответ. Если нужно больше времени, запрос можно *отложить* (defer), то есть подтвердить, а ответить позже.

Подробнее об ограничениях слэш-команд [можно почитать здесь](https://gist.github.com/MinnDevelopment/b883b078fdb69d0e568249cc8bf37fe9).

#### На практике: когда игрок был в сети

Сделаем слэш-команду, которая показывает, когда игрок последний раз заходил на сервер, а если он сейчас в игре — так и говорит.

Сначала команду нужно создать. Это делает [команда `discordcommand`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordcommand) с аргументом `create`. Ник игрока мы хотим получать от пользователя. Такой ввод называется параметром (option), и его нужно указать при создании команды.

Аргумент `group` делает команду доступной только на одном сервере Discord. Для проверки это очень удобно, даже если потом команда будет общей. **Глобальная команда может регистрироваться до часа!**

Аргумент `options` — карта карт определённого формата. Формат описан на [странице команды в документации](https://denizenm-meta.middlexen.dev/Docs/Commands/discordcommand). Удобнее всего задавать его командой `definemap`.

Аргумент `name` обязателен, `description` — нет, но пользователям с ним понятнее. Соберём всё в task-скрипт:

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

Когда команда создана, её использование ловит [событие `discord slash command`](https://denizenm-meta.middlexen.dev/Docs/Events/discord%20slash%20command). Укажите имя команды в переключателе `name`.

Слэш-команды, кнопки и меню выбора — это взаимодействия, и, как сказано выше, на них нужно ответить. Для этого есть [команда `discordinteraction`](https://denizenm-meta.middlexen.dev/Docs/Commands/discordinteraction) с обязательным аргументом `interaction`. Аргумент `id` ей **не** нужен: во всех трёх событиях есть `<context.interaction>`, и бот в нём уже указан.

Хорошая привычка — откладывать ответ, даже если он будет быстрым. `defer` подтверждает запрос, `reply` отвечает сообщением. Для начала просто проверим, что всё работает:

```dscript_green
lastlogin:
    type: world
    events:
        on discord slash command name:lastlogin:
        - ~discordinteraction defer interaction:<context.interaction>
        - ~discordinteraction reply interaction:<context.interaction> "Hello, world!"
```

![](images/lastlogin_helloworld.png)

Дальше нужно разобраться с параметром. Мы сделали `player` обязательным (`required`), поэтому обычный клиент Discord не даст отправить команду без него.

Тег `<context.options>` в событии `discord slash command` возвращает карту: имя параметра и то, что ввёл пользователь.

Ник берём через `<context.options.get[player]>` и передаём в `<server.match_offline_player[...]>`, чтобы найти самого игрока.

Как сказано на странице [Частые ошибки](/guides/troubleshooting/common-mistakes) в разделе «Не доверяйте игрокам», вводу пользователя верить нельзя. Даже здесь пользователь может ввести ник несуществующего игрока, что-то совсем не похожее на ник, пустую строку или как-то обойти обязательность параметра и не ввести ничего. Поэтому проверяйте всё до последнего и на каждый неудачный случай отвечайте простым отказом.

Потом проверяем, в игре ли игрок, — [тегом `PlayerTag.is_online`](https://denizenm-meta.middlexen.dev/Docs/Tags/playertag.is_online). Если да, так и говорим. Если нет, берём [тег `PlayerTag.last_played_time`](https://denizenm-meta.middlexen.dev/Docs/Tags/playertag.last_played_time) и оформляем полученный [`TimeTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/timetag). [Тег `TimeTag.format_discord`](https://denizenm-meta.middlexen.dev/Docs/Tags/timetag.format_discord) покажет время в формате самого Discord, у каждого в его часовом поясе. А через [`TimeTag.format[...]`](https://denizenm-meta.middlexen.dev/Docs/Tags/timetag.format) можно задать свой формат.

И обязательно пишите в ответе ник игрока! `<server.match_offline_player[...]>` возвращает *самое похожее* совпадение, так что при опечатке найдётся не тот игрок, которого имели в виду.

Готовый скрипт:

```dscript_green
lastlogin:
    type: world
    events:
        on discord slash command name:lastlogin:
        - ~discordinteraction defer interaction:<context.interaction>

        # Пустой ввод в match_offline_player гарантированно вернёт null.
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

<span class="parens">На этой анимации вместо format_discord использован формат `<[player].last_played_time.format[LLLL dd, yyyy 'at' hh:mm a]>`.</span>

### Кнопки и меню: компоненты

Остальные взаимодействия — кнопки и меню выбора — называются *компонентами*. Их можно прикрепить и к ответу на взаимодействие, и к обычному сообщению (аргументом `rows`). Когда ими пользуются, приходит новое взаимодействие.

Кнопку, [`DiscordButtonTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordButtonTag), создают тегом [`<discord_button>`](https://denizenm-meta.middlexen.dev/Docs/Tags/discord_button) и заполняют через `with`, как и embed. С меню, [`DiscordSelectionTag`](https://denizenm-meta.middlexen.dev/Docs/ObjectTypes/DiscordSelectionTag), всё так же.

Какие свойства есть у кнопки, смотрите [здесь](https://denizenm-meta.middlexen.dev/Docs/Tags/discordbuttontag.with.as), а у меню — [здесь](https://denizenm-meta.middlexen.dev/Docs/Tags/discordselectiontag.with.as).

Аргумент `rows` — список списков. Внешний список — это строки, а внутренние — компоненты в каждой строке, как столбцы в таблице. Такую вложенность удобно задавать через `definemap`. Одну кнопку можно передать прямо так, без списков. Аргумент есть и у `discordinteraction`, и у `discordmessage`. Компоненты разных видов можно смешивать в строках как угодно. Но текст сообщения всё равно обязателен!

#### Кнопки

Сообщение с одной кнопкой:

```dscript_green
buttons:
    type: task
    script:
    - define click_me <discord_button.with[id].as[click_me].with[label].as[Click me!].with[style].as[success]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> rows:<[click_me]> Buttons!
```

С несколькими кнопками:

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
            2: <discord_button.with[id].as[https://denizenm-meta.middlexen.dev].with[label].as[This column's best!].with[style].as[link]>
    - ~discordmessage id:mybot channel:<server.flag[discord_botspam]> rows:<[buttons]> Buttons!
```

ID у каждой кнопки должен быть свой: по нему вы будете их различать. Это видно в событии `discord button clicked` — у него есть переключатель `id`, как `name` у события слэш-команды. Исключение — кнопка-ссылка: у неё в ID пишется адрес, который откроется по нажатию.

Ответ на нажатие кнопки из первого примера:

```dscript_green
click_me:
    type: world
    events:
        on discord button clicked id:click_me:
        - ~discordinteraction defer interaction:<context.interaction>
        - ~discordinteraction reply interaction:<context.interaction> "Hello, <context.interaction.user.name>!"
```

![](images/button_reply.png)

#### Меню выбора

Меню выбора — что-то среднее между кнопками и параметрами команды.

Варианты задаются списком карт, и у каждой могут быть ключи `label`, `value`, `description` и `emoji`.

Эмодзи не обязателен. Если он нужен, проще всего отправить его в Discord с `\` впереди, например `\:smile:`. Discord покажет его в «сыром» виде, и его можно скопировать в скрипт.

Как работает меню, лучше всего видно на примере:

```dscript_green
selection_menu:
    type: task
    script:
    # Похоже на параметры команды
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

### Что ещё попробовать

На этой странице два небольших проекта и основы компонентов. За идеями загляните в раздел «Зачем он нужен» в начале страницы. А если хочется задачку посложнее, попробуйте:

- смешать в одном сообщении разные компоненты;
- ответить на взаимодействие так, чтобы ответ видел только тот, кто нажал (подсказка: документация!);
- сделать команду «информация об игроке».

Фантазируйте! Discord — ещё одна площадка со своими особенностями и возможностями для творчества.

### Если что-то пошло не так

Вот частые проблемы при проверке бота и как их решить.

- Прежде всего, если что-то не работает, ещё раз убедитесь, что на странице бота включён `Server Members Intent`. Без него ломается очень многое.
- Проверьте, что у бота есть права на то, что вы от него хотите. Он должен видеть канал, читать в нём сообщения и иметь право писать туда. Пока вы проверяете бота, прав лучше дать побольше. А когда бот пойдёт в работу, оставьте только нужные.
- Если слэш-команды не регистрируются, а в консоли ошибка `50001: Missing Access`, скорее всего, при добавлении бота на сервер не был отмечен `applications.commands`.
- Как и с любыми проблемами в Denizen, смотрите в консоль: отладка подробно показывает, что именно пошло не так.
- Если застряли, спросите в [нашем Discord](https://discord.gg/F2nftfP3nq). Пригодится и общая страница [Как решать проблемы](/guides/first-steps/problem-solving).

### Техническая документация

- [Команды dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Commands/discor)
- [Теги dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Tags/discor)
- [События dDiscordBot](https://denizenm-meta.middlexen.dev/Docs/Events/discord)
- [Справочник Discord API](https://discord.com/developers/docs/reference)

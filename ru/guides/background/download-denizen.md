Как скачать Denizen?
--------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Требования

Это руководство написано для DenizenM — сборки Denizen для серверов Paper. Чтобы ей пользоваться, нужно две вещи.

Первое — сервер Paper. Подойдёт сам Paper или его форк, например Purpur. Ванильный сервер, Forge, Fabric и даже Spigot не подойдут: DenizenM работает только на Paper.

Второе — свежая версия Minecraft. DenizenM поддерживает Paper `1.21.11`, `26.1.2`, `26.2`, `26.3` и `26.4`. Версии ниже `1.21.11` не поддерживаются. Список меняется с новыми выпусками, актуальный всегда есть в описании проекта на [GitHub](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).

Для сервера также нужна Java подходящей версии: для `1.21.11` — Java 21, для версий `26.x` — Java 25. Как её установить, рассказано на странице про [тестовый сервер](/guides/first-steps/local-test-server).

### Где скачать

Все сборки DenizenM выкладываются на GitHub, на странице релизов:

[Скачать DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1/releases)

Откройте самый верхний релиз — он самый свежий. Внизу, в разделе «Assets», лежит файл вроде `Denizen-1.3.5-b7316M-DEV.jar`. Его и нужно скачать и положить в папку `plugins` вашего сервера. Несмотря на `DEV` в названии, это обычная сборка для работы.

Обновляйтесь регулярно: в новых сборках исправляют ошибки, и если вы просите помощи со скриптом, первым делом вас спросят, какая у вас версия. Узнать её можно командой `/version Denizen`.

### Дополнения

Многие скрипты работают с NPC, для этого нужен плагин [Citizens](https://ci.citizensnpcs.co/job/Citizens2/). Он не обязателен, но разделы про NPC без него не пройти.

С DenizenM также сразу работают дополнения [Denizen Utilities](https://modrinth.com/plugin/denizen-utilities) и [Denizen Reflect](https://modrinth.com/plugin/denizen-reflect). Для этого руководства они не нужны.

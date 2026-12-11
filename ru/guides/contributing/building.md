Сборка Denizen из исходников
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Необходимые инструменты

- Git <span class="parens">(например, [GitHub Desktop](https://desktop.github.com/) или пакет вашего дистрибутива в Linux)</span>.
- JDK 25.
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) — редактор для Java, который сам разберётся с зависимостями Maven.

DenizenM состоит из двух репозиториев: ядра [DenizenM-Core](https://github.com/Energobro/DenizenM-Core) и самого плагина [DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1). Собирать нужно в таком порядке: сначала ядро, потом плагин.

### Сборка ядра

1. Клонируйте [DenizenM-Core](https://github.com/Energobro/DenizenM-Core).
2. Выполните в его папке `mvn install` <span class="parens">(или запустите `install` во вкладке Maven в IntelliJ)</span>.

Ядро установится в ваш локальный репозиторий Maven. Плагин берёт ядро именно оттуда, а не из официального DenizenCore, поэтому без этого шага плагин не соберётся.

### Серверные jar-файлы

Плагин содержит отдельные модули под каждую версию Minecraft, и каждому нужен свой серверный jar в локальном репозитории Maven:

- модулям `v1_21`, `v26_1` и `v26_2` нужны remapped-jar'ы Spigot этих версий, собранные через [BuildTools](https://www.spigotmc.org/wiki/buildtools/);
- модулям `v26_3` и `v26_4` нужны серверные jar'ы Paper (`io.papermc.paper:paper-server` версий 26.3 и 26.4), установленные в локальный репозиторий Maven из пропатченного серверного jar'а Paper.

Подробности всегда есть в разделе «Building» в [README плагина](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1#building).

### Сборка плагина

1. Клонируйте [DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).
2. Откройте папку в IntelliJ IDEA.
3. Во вкладке Maven выберите корневой проект и запустите сборку <span class="parens">(или выполните `mvn package` в консоли)</span>.

Готовый `.jar` появится в папке `target`. Его можно сразу положить в `plugins` тестового сервера. После правок просто повторите шаг 3.

Сборка Denizen из исходников
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Необходимые инструменты

- Git (например, [GitHub Desktop](https://desktop.github.com/) или системный пакет в Linux).
- [IntelliJ IDEA](https://www.jetbrains.com/idea/) для работы с Java и Maven.

### Сборка Spigot

Для сборки Denizen требуются локально собранные версии Spigot из [README проекта](https://github.com/DenizenScript/Denizen#readme) с помощью [BuildTools](https://www.spigotmc.org/wiki/buildtools/), например: `java -jar BuildTools.jar --rev 1.21.1 --remapped`.

### Сборка Denizen

1. Клонируйте репозиторий: https://github.com/DenizenScript/Denizen
2. Откройте проект в IntelliJ IDEA.
3. Во вкладке Maven выберите `denizen-parent` и запустите сборку.

Готовый `.jar` появится в папке `target` — его можно сразу скопировать в `plugins` тестового сервера.

FAQ для программистов
---------------------

Ответы на вопросы, которые часто возникают у разработчиков, приходящих в Denizen из других языков.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### На какой язык похож Denizen?

На C/C#/Java/JavaScript он **не** похож. Визуально отступами он напоминает Python, а по логике работы ближе всего к командным языкам вроде **Bash** или **PowerShell**.

Вместо функционального синтаксиса `SomeFunction(arg1, arg2)` Denizen использует синтаксис «Команда + Теги»: строка начинается с команды, за ней через пробел идут аргументы, а подстановки в угловых скобках `<>` вычисляются на лету (например, `- narrate "hello there!" targets:<[players]>`).

### Является ли Denizen ООП-языком?

Коротко: **нет**. Denizen основан на объектах (`PlayerTag`, `ItemTag`, `LocationTag` и др.), но не является классическим ООП-языком вроде Java — он рассчитан на короткий и прямой императивный код, где сложная задача решается в пару строк без лишнего бойлерплейта.

### Denizen с открытым исходным кодом?

Да, Denizen полностью открыт. Исходники основных проектов:
- [Denizen (Spigot)](https://github.com/DenizenScript/Denizen)
- [Denizen-Core](https://github.com/DenizenScript/Denizen-Core)
- [DenizenMetaBot](https://github.com/DenizenScript/DenizenMetaBot)
- [Расширение VS Code](https://github.com/DenizenScript/DenizenVSCode)

### Можно ли сделать Pull Request?

Да! Перед созданием PR рекомендуется обсудить идею в [Discord](https://discord.gg/F2nftfP3nq), чтобы убедиться, что нужной функции ещё нет и реализация соответствует архитектуре проекта.

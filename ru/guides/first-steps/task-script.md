Ваш первый Task-скрипт
----------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Основы Task-скриптов

Task-скрипт — это самостоятельный скрипт, который можно запустить из игры через [команду /ex](/guides/first-steps/ex-command) или из другого скрипта с помощью команды `run`.

Он последовательно выполняет все указанные в нём команды Denizen и может запускать другие task-скрипты, позволяя строить сложную логику и цепочки действий.

### Синтаксис Task-скрипта

Пример базового task-скрипта:

```dscript_green
example_task:
    type: task
    script:
    - narrate "This is a basic task script!"
```

Этот скрипт отправит сообщение `This is a basic task script!` привязанному игроку. Если запустить его в игре командой `/ex run example_task`, привязанным игроком будете *вы*.

Обратите внимание на зелёную маркировку: такой пример можно копировать и запускать как есть. Синяя маркировка означает шаблон, в который нужно подставить свои значения; красная — пример того, как делать *не* нужно. Подробнее — на странице [Примеры скриптов](/guides/this-guide/sample-scripts).

### Создание первого Task-скрипта в VS Code

Предполагается, что вы уже [настроили VS Code](/guides/first-steps/script-editor).

#### Создание файла

Откройте папку `scripts` в VS Code.

![](images/fileopenfolder.png)
![](images/fileopenscriptsfolder.png)

Кликните правой кнопкой по папке `scripts` в проводнике и выберите «New File».

![](images/rightclicknewfile.png)

Введите любое имя файла с обязательным расширением `.dsc`.

![](images/typefilenametest.png)

#### Написание скрипта

Начнём с каркаса:

```dscript_blue
my_first_task:
    type: task
    script:
    - narrate (sometext)
```

Введите `my_first_task:` <span class="parens">(используйте подчёркивания `_` вместо пробелов и двоеточие `:` в конце)</span>, нажмите Enter и Tab для отступа в 4 пробела. Дальше редактор будет автоматически сохранять нужный уровень отступа.

#### Имена скриптов

`my_first_task` — это имя скрипта на верхнем уровне отступа <span class="parens">(без пробелов в начале строки, тогда как внутренние строки имеют отступ ровно 4 пробела)</span>. В одном файле можно держать сколько угодно разных скриптов:

```dscript_green
my_first_task:
    type: task
    script:
    - narrate "This is task number one!"

my_second_task:
    type: task
    script:
    - narrate "This is task number two!"
```

Имя *скрипта* и имя *файла* — разные вещи. Для Denizen важно имя скрипта (`my_first_task`), а имена файлов и подпапок внутри `scripts/` нужны только для вашего удобства.

#### Типы скриптов

Под именем скрипта на втором уровне отступа идёт ключ `type`, который задаёт тип контейнера (`task`, `world`, `item`, `inventory` и т.д.). Полный список типов описан на [странице контейнеров в мета-документации](https://denizenm-meta.middlexen.dev/Docs/Languages/container).

```dscript_blue
my_first_task:
    type: task
```

#### Команды скрипта

В task-скрипте список выполняемых действий находится под ключом `script:`:

```dscript_green
my_first_task:
    type: task
    script:
    - narrate "This is a valid task script!"
    - narrate "Congratulations on writing your first script!"
```

Текст в `narrate` заключён в кавычки `""`, потому что содержит пробелы. В Denizen аргументы команд разделяются пробелами: `run one two three` передаёт три аргумента, а `run "one two three"` — один.

### Готовый результат

Теперь выполните в игре `/ex reload`, чтобы загрузить новый скрипт, и запустите его командой `/ex run my_first_task`.

Если в чате появились оба сообщения — поздравляем, ваш первый скрипт работает!

![](images/runfirsttaskscript.png)

### Чуть дальше

Один task-скрипт может вызывать другой с помощью команды `run`:

```dscript_green
my_first_task:
    type: task
    script:
    - narrate "This is a valid task script!"
    - narrate "Congratulations on writing your first script!"
    - run my_second_task

my_second_task:
    type: task
    script:
    - narrate "This is your second task script!"
```

Оба контейнера могут лежать как в одном `.dsc` файле, так и в разных — для Denizen разницы нет.

### Техническая документация

- [Контейнеры Task-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/task%20script%20containers)
- [Документация команды run](https://denizenm-meta.middlexen.dev/Docs/Commands/run)

Как оформлены примеры скриптов
------------------------------

Все примеры скриптов в этом руководстве имеют цветовую маркировку: рабочий, требует доработки, учебный или плохой пример.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Рабочие скрипты (зелёный)

```dscript_green
my_good_script:
    type: task
    script:
    - narrate "This script can be dropped in!"
```

Зелёная рамка означает готовый скрипт, который можно сразу добавить на сервер и запустить как есть.

### Требуют дополнения (синий)

```dscript_blue
my_changeable_script:
    type: task
    script:
    - narrate "You'll have to fill this in"
    - wait (Put your delay here)
    - (put more commands here)
```

Синяя рамка означает шаблон или фрагмент скрипта — перед запуском нужно подставить свои значения.

### Неидеальные примеры (жёлтый)

```dscript_yellow
my_imperfect_script:
    type: task
    script:
    - narrate "ur flag is <player.flag[waffle]> unless <player.has_flag[waffle]> is false oopsie"
```

Жёлтая рамка — рабочие учебные примеры, которые намеренно упрощены и не подходят для боевого сервера без доработки.

### Плохие примеры (красный)

```dscript_red
my_bad_script:
    type: tusk
    scrapt:
    - delete system32
    - narrote 'This ain't work""
```

Красная рамка — антипримеры: они показывают ошибки, опечатки или устаревший синтаксис, так писать **не** нужно.

Добавление новых тегов, механизмов и свойств
--------------------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

Руководство для Java-разработчиков по добавлению собственных тегов, механизмов и свойств (properties) в Denizen.

### Регистрация тегов

Теги, не привязанные к отдельному свойству, регистрируются в статическом методе `registerTags` класса объекта (например, `PlayerTag`) через `tagProcessor.registerTag(...)`:

```java
tagProcessor.registerTag(ElementTag.class, "tag_name", (attribute, object) -> {
    return new ElementTag("Hello, world!");
});
```

Параметр `attribute` даёт доступ к параметрам тега (`attribute.getParam()`) и выводу ошибок (`attribute.echoError("...")`), а `object` — текущий экземпляр (`PlayerTag`).

Пример тега `uuid_uppercase`:

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    return new ElementTag(object.getUUID().toString().toUpperCase());
});
```

![](images/uuid_uppercase.png)

### Чтение параметров тега

Проверить наличие параметра можно через `attribute.hasParam()`, а получить значение — через `attribute.getParamElement()`:

```java
if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
    // ...
}
```

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    String uuid = object.getUUID().toString().toUpperCase();
    if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
        uuid = uuid + " " + uuid;
    }
    return new ElementTag(uuid);
});
```

### Мета-документация тегов

[Мета-документация](https://denizenm-meta.middlexen.dev/) автоматически парсится из специальных комментариев прямо над кодом тега:

```text
// <--[tag]
// @attribute <ObjectTag.tag_name>
// @returns ObjectTag
// @mechanism ObjectTag.mech_name
// @description
// This is the description of the tag.
// -->
```

Пример для нашего тега:

```java
// <--[tag]
// @attribute <PlayerTag.uuid_uppercase[(<repeat>)]>
// @returns ElementTag
// @description
// Returns the UUID of the player in uppercase.
// Optionally specify whether the UUID should be repeated once.
// -->
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    String uuid = object.getUUID().toString().toUpperCase();
    if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
        uuid = uuid + " " + uuid;
    }
    return new ElementTag(uuid);
});
```

Соблюдайте формат точно — на эти комментарии опирается в том числе [расширение VS Code](/guides/first-steps/script-editor).

### Создание механизмов

Механизмы обрабатываются в методе `adjust(Mechanism mechanism)` класса объекта:

```java
if (mechanism.matches("some_mechanism") && mechanism.requireBoolean()) {
    // do stuff
}
```

Пример механизма `wrap_brackets` для `ItemTag` с проверкой ошибок:

```java
if (mechanism.matches("wrap_brackets") && mechanism.requireInteger()) {
    if (getItemMeta() == null || !getItemMeta().hasDisplayName()) {
        mechanism.echoError("This item doesn't have a display name!");
        return;
    }
}
```

Как и в разделе [Чтение параметров тега](#чтение-параметров-тега), извлекаем число через `mechanism.getValue().asInt()`:

```java
if (mechanism.matches("wrap_brackets") && mechanism.requireInteger()) {
    // ...
    int amount = mechanism.getValue().asInt();
    StringBuilder spaces = new StringBuilder(amount);
    for (int i = 0; i < amount; i++) {
        spaces.append(" ");
    }
}
```

Для работы с отображаемыми именами предметов Denizen использует `NMSHandler.getItemHelper()`:

```java
if (mechanism.matches("wrap_brackets") && mechanism.requireInteger()) {
    if (getItemMeta() == null || !getItemMeta().hasDisplayName()) {
        mechanism.echoError("This item doesn't have a display name!");
        return;
    }
    int amount = mechanism.getValue().asInt();
    StringBuilder spaces = new StringBuilder(amount);
    for (int i = 0; i < amount; i++) {
        spaces.append(" ");
    }
    String newName = "[" + spaces + NMSHandler.getItemHelper().getDisplayName(item) + spaces + "]";
    NMSHandler.getItemHelper().setDisplayName(this, newName);
}
```

В игре к предмету в инвентаре механизм применяется через [`inventory`](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory).

Шаблон мета-комментария для механизма:

```text
// <--[mechanism]
// @object ObjectTag
// @name mech_name
// @input ObjectTag
// @description
// This is the description of the mechanism.
// @tags
// <ObjectTag.tag_name>
// -->
```

### Свойства (Properties)

Каждое свойство (например, [`MaterialTag.half`](https://denizenm-meta.middlexen.dev/Docs/Tags/materialtag.half) для `red_bed[half=head]`) реализуется отдельным классом с интерфейсом `Property` и регистрируется через `PropertyParser.registerProperty(...)`:

- `getPropertyString` — текущее значение свойства в строковом формате (или `null` по умолчанию)
- `getPropertyId` — имя свойства (совпадает с именем механизма)
- `describes` — статическая проверка, применимо ли свойство к данному объекту
- `getFrom` — статический фабричный метод

#### Свойства-расширения (Extension Properties)

Используются в Denizen и Depenizen для добавления новых тегов и механизмов к существующим типам объектов (`BukkitElementProperties` и др.): они реализуют `Property`, всегда возвращают `null` из `getPropertyString` и живут в отдельном модуле/проекте.

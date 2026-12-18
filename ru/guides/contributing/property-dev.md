Новые теги, механизмы и свойства
--------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

Вы уже умеете пользоваться тегами и механизмами в скриптах. На этой странице разберём, как создавать свои теги, механизмы и свойства на Java.

### Регистрация тегов

Теги, которые не относятся к свойствам, регистрируются в классе самого типа объекта, в его статическом методе `register`. Для примера откройте класс `PlayerTag` в пакете `objects`.

У каждого типа есть **обработчик тегов** — статическое поле `tagProcessor` в классе типа. Чтобы зарегистрировать тег, вызывают у него `registerTag`. Метод принимает три параметра: класс возвращаемого значения, имя тега и лямбду с двумя параметрами.

```java
tagProcessor.registerTag(ElementTag.class, "tag_name", (attribute, object) -> {
    return new ElementTag("Hello, world!");
});
```

Разберём лямбду подробнее. `attribute` — объект класса `Attribute`, в котором есть всё о текущем теге и куча вспомогательных методов. Например, параметр тега даёт `attribute.getParam()`. Если что-то пошло не так, вызывают `attribute.echoError("...")` и возвращают `null`.

`object` — просто экземпляр текущего класса. В классе `PlayerTag` это будет `PlayerTag`.

С этим знанием сделаем тег `uuid_uppercase`, который возвращает UUID игрока заглавными буквами. Пользы от него никакой, он только для тренировки. Будь от него польза, он бы уже был в Denizen.

Вернуть нужно одну строку, поэтому тип результата — ElementTag. UUID игрока даёт метод `getUUID()` у `object`. `UUID` — класс Java с методом `toString()`, а `toUpperCase()` сделает буквы заглавными.

У `ElementTag` много конструкторов, в том числе с одним параметром `String`. Им и воспользуемся.

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    return new ElementTag(object.getUUID().toString().toUpperCase());
});
```

Добавьте это в метод `register`, соберите Denizen и положите jar в папку `plugins`. Запустите сервер и введите в игре `/ex narrate <player.uuid_uppercase>` — увидите свой UUID заглавными буквами.

![](images/uuid_uppercase.png)

### Параметр тега

Поиграем с UUID ещё. Пусть тег `uuid_uppercase` принимает логический параметр: повторить ли UUID дважды через пробел.

Есть ли у тега параметр, проверяет `attribute.hasParam()`. Если есть, `getParamElement()` вернёт его как ElementTag. У `ElementTag` много методов, чтобы получить значение нужного примитивного типа. Логическое значение даёт `asBoolean()`.

Всё это укладывается в одно условие:

```java
if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
    // ...
}
```

Теперь вынесем строку UUID в переменную и, если условие выполнено, изменим её <span class="parens">(простой склейки строк здесь достаточно)</span>. А дальше, как раньше, вернём её в ElementTag.

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    String uuid = object.getUUID().toString().toUpperCase();
    if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
        uuid = uuid + " " + uuid;
    }
    return new ElementTag(uuid);
});
```

Параметр здесь необязательный, можно даже не писать `[]`. А если передать `true`, тег вернёт два UUID заглавными буквами через пробел.

### Документация тегов: мета

Тег готов и работает, но кое-чего не хватает: документации! [Сайт документации](https://denizenm-meta.middlexen.dev/) сам просматривает весь код Denizen и находит в нём особые комментарии. Это называется **мета-документацией**, потому что она лежит рядом с тем, что описывает, но не является его частью. Для тегов она выглядит так:

```text
// <--[tag]
// @attribute <ObjectTag.tag_name>
// @returns ObjectTag
// @mechanism ObjectTag.mech_name
// @description
// This is the description of the tag.
// -->
```

«Attribute» — просто другое название тега. Здесь нужно точно показать, как тегом пользоваться, поэтому если у тега есть параметр, он тоже должен быть указан. Ключ `@mechanism` не обязателен. Если он есть, значит, указанный механизм — прямая пара этого тега.

Ключ `@returns` — тип возвращаемого значения. У нас это просто `ElementTag`, ведь возвращается текст. Но иногда нужно точнее: в ElementTag бывают логические значения, целые и дробные числа. Для них тип пишут в скобках: `ElementTag(Boolean)`, `ElementTag(Number)` и `ElementTag(Decimal)`. То же со списками: список локаций обозначают как `ListTag(LocationTag)`.

Мета ставится прямо над кодом тега. Для нашего тега получится так:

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

Для среды разработки мета — всего лишь комментарий. Но на деле это очень строгий формат, и соблюдать его нужно аккуратно: метаданные автоматически читают сразу несколько сервисов. Например, если забыть скобки `()` вокруг `<repeat>` в примере выше, [редактор скриптов](/guides/first-steps/script-editor) будет подчёркивать ошибкой любой скрипт, где тег используется без параметра.

### Механизмы

Механизмы регистрируются так же, как теги: у `tagProcessor` типа, в статическом методе `register`, через `registerMechanism`. Он принимает имя механизма, можно ли использовать его в записи свойств, класс ожидаемого значения и лямбду.

Лямбда получает три параметра: `object` — изменяемый объект, `mechanism` — сам механизм со значением и вспомогательными методами, и `input` — значение, уже приведённое к нужному классу.

Сделаем для ItemTag механизм `wrap_brackets`, который принимает целое число. Он обрамляет название предмета скобками, а внутри скобок ставит столько пробелов, сколько указано:

```java
// <--[mechanism]
// @object ItemTag
// @name wrap_brackets
// @input ElementTag(Number)
// @description
// Wraps the item's display name in brackets, with the given number of spaces inside them.
// -->
tagProcessor.registerMechanism("wrap_brackets", false, ElementTag.class, (object, mechanism, input) -> {
    if (!mechanism.requireInteger()) {
        return;
    }
    int amount = input.asInt();
    if (amount < 0) {
        mechanism.echoError("The number of spaces can't be negative!");
        return;
    }
    if (object.getItemMeta() == null || !object.getItemMeta().hasDisplayName()) {
        mechanism.echoError("This item doesn't have a display name!");
        return;
    }
    String spaces = " ".repeat(amount);
    String newName = "[" + spaces + NMSHandler.itemHelper.getDisplayName(object) + spaces + "]";
    NMSHandler.itemHelper.setDisplayName(object, newName);
});
```

Разберём.

Сначала проверяется значение. `requireInteger()` проверяет, что значение — целое число. Если нет, он сам выводит ошибку и возвращает `false`, а мы просто выходим. Такие методы на `require` есть и для других типов, например `requireBoolean()` и `requireObject(...)`.

Дальше — ошибки. Старайтесь ловить любой разумно возможный неверный ввод и понятно его объяснять. Это не обязательно, но так Denizen остаётся дружелюбным к новичкам: необработанную ошибку им бывает очень трудно найти. `echoError("...")` есть и у `attribute` в тегах, и у `mechanism` в механизмах. Сам по себе он код не останавливает, поэтому сразу после него делайте `return`. В теге при этом возвращают `null` — так система тегов понимает, что тег не сработал.

**`false` во втором аргументе** значит, что механизм нельзя использовать в записи свойств, то есть внутри нотации объекта вроде `stick[wrap_brackets=2]`. Это правильно для механизмов, которые меняют существующий объект, а не описывают его.

Пора поговорить про **NMS** <span class="parens">(сокращение от `net.minecraft.server`, основного пакета сервера Minecraft)</span>. Denizen использует код NMS, когда чего-то нет в Paper API или когда код должен отличаться в разных версиях Minecraft. Названия предметов — хороший пример: они обрабатываются через особый помощник, чтобы не терялись продвинутые возможности текста вроде других шрифтов.

Доступ к инструментам NMS Denizen даёт через класс `NMSHandler` и его помощников. Нам нужен `ItemHelper` — это `NMSHandler.itemHelper`. Его методы `getDisplayName(ItemTag)` и `setDisplayName(ItemTag, String)` делают всё остальное.

Помните, что предмет в инвентаре меняют командой [`inventory`](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory), например `- inventory adjust slot:hand wrap_brackets:2`. И у предмета должно быть название <span class="parens">(для этого и нужна проверка)</span>.

У механизмов тоже есть мета, как видно выше. Вот шаблон:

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

<span class="parens">Некоторые старые типы всё ещё сопоставляют механизмы по имени в методе `adjust(Mechanism)` через `mechanism.matches("name")`. Такое встретится в старом коде, но новые механизмы делайте через `registerMechanism`.</span>

### А свойства?

Многие объекты в Denizen описываются основным типом и набором конкретных деталей. Каждая деталь, без которой нельзя точно определить объект, называется **свойством** (property).

Например, у `MaterialTag`, когда он описывает блок, есть основной тип — значение из перечисления материалов — и разные данные блока. Так, [`MaterialTag.half`](https://denizenm-meta.middlexen.dev/Docs/Tags/materialtag.half) — это «половина» у материала вроде кровати: изголовье или изножье. Изголовье кровати — это другой блок, чем изножье. В Denizen это выглядит как `red_bed[half=head]`. Читая такой материал, Denizen создаёт `MaterialTag` с типом `red_bed`, а потом применяет механизм `half` со значением `head`, и получается нужный объект. А когда у объекта вызывают `identify()`, он перебирает все свойства и добавляет их в запись.

Каждое свойство — отдельный класс. Свойству нужны имя, механизм, чтобы его задать, и способ прочитать текущее значение в том виде, который этот механизм примет. Почти всегда у него есть и тег с тем же именем.

Вот целиком современное свойство из исходников Denizen, `ItemFireworkPower`:

```java
public class ItemFireworkPower extends ItemProperty<ElementTag> {

    // <--[property]
    // @object ItemTag
    // @name firework_power
    // @input ElementTag(Number)
    // @description
    // Controls the firework's power.
    // Power primarily affects how high the firework flies, with each level of power corresponding to approximately half a second of additional flight time.
    // -->

    public static boolean describes(ItemTag item) {
        return item.getItemMeta() instanceof FireworkMeta;
    }

    @Override
    public ElementTag getPropertyValue() {
        return new ElementTag(as(FireworkMeta.class).getPower());
    }

    @Override
    public String getPropertyId() {
        return "firework_power";
    }

    @Override
    public void setPropertyValue(ElementTag value, Mechanism mechanism) {
        if (mechanism.requireInteger()) {
            editMeta(FireworkMeta.class, fireworkMeta -> fireworkMeta.setPower(value.asInt()));
        }
    }

    public static void register() {
        autoRegister("firework_power", ItemFireworkPower.class, ElementTag.class, false);
    }
}
```

Что здесь что:

- `extends ItemProperty<ElementTag>` — базовый класс для свойств предметов, в скобках тип значения. У других типов свои базовые классы, например `EntityProperty` и `MaterialProperty`.
- `describes` — подходит ли свойство этому объекту вообще. Сила фейерверка имеет смысл только у фейерверков, поэтому проверяется `FireworkMeta`.
- `getPropertyValue` — текущее значение. Если вернуть `null`, свойство не попадёт в запись объекта. Так и надо для значений по умолчанию.
- `getPropertyId` — имя свойства, оно же имя механизма и тега.
- `setPropertyValue` — что делает механизм.
- `register` — `autoRegister` сразу создаёт тег и механизм с этим именем. Последний аргумент говорит, *статичный* ли тег: зависит ли его результат только от объекта и параметра, чтобы Denizen мог вычислить его заранее. Если сомневаетесь, `false` — безопасный выбор.
- Мета `// <--[property]` описывает тег и механизм разом.

`as(...)` и `editMeta(...)` — помощники из `ItemProperty`, чтобы читать и менять данные предмета.

Чтобы свойство заработало, его нужно зарегистрировать. Регистрации лежат в классе `PropertyRegistry` в пакете `properties`:

```java
PropertyParser.registerProperty(ItemFireworkPower.class, ItemTag.class);
```

Ставьте вызов по алфавиту среди других свойств того же типа.

<span class="parens">Старые свойства реализуют интерфейс `Property` напрямую: со статическими `describes` и `getFrom`, массивом `handledMechs` и методом `adjust`. Так выглядит примерно половина свойств. Они работают, но новое свойство лучше делать на базовых классах выше.</span>

Больше примеров — в уже существующих классах свойств!

#### Расширения

Иногда проекту нужно добавить теги к типу, который описан в другом месте. Реализация Denizen для Paper так делает с типами ядра: `BukkitElementExtensions` добавляет теги к ElementTag, вызывая `ElementTag.tagProcessor.registerTag(...)` из своего статического метода `register`. Depenizen так же добавляет PlayerTag и другим типам теги для сторонних плагинов.

Такой класс-расширение:
- не хранит состояния и не является свойством, он только регистрирует теги и механизмы;
- обращается к `tagProcessor` чужого типа напрямую;
- лежит в другом проекте или пакете, чем расширяемый тип;
- вызывает свой `register` один раз при запуске плагина.

В старом коде то же самое делается «свойством-расширением»: классом, который реализует `Property`, в `describes` проверяет только тип объекта, а из `getPropertyString` всегда возвращает `null`. Такие ещё встречаются.

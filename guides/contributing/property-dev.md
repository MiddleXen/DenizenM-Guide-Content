Adding New Properties And Tools
-------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

You should already be familiar with how to use tags and mechanisms within scripts. This page will walk you through creating your own custom tags, mechanisms, and properties in Java.

### Registering Tags

Tags that don't belong to properties are registered in the class definition of the object type, specifically in its static `register` method. Take a look at the `PlayerTag` class located in the `objects` package.

Every tag type has a **tag processor**, which is defined as a static member of the type's class as `tagProcessor`. To register a tag, you'll need to call `registerTag` on this object. This method takes three parameters: the return type's class, the name of the tag, and a lambda expression that takes two parameters of its own.

```java
tagProcessor.registerTag(ElementTag.class, "tag_name", (attribute, object) -> {
    return new ElementTag("Hello, world!");
});
```

Let's explain that lambda in more detail. The `attribute` parameter is an instance of the `Attribute` class which is a general utility object that contains all information about the tag being processed and a variety of helper methods and tools to use while processing the tag. For example, you can access the parameter with `attribute.getParam()`. When things go wrong, you'll call `attribute.echoError("...")` and return null.

The `object` parameter is just the instance of the current class. This means that in the `PlayerTag` class, `object` would be a `PlayerTag`.

Using this information, let's make a tag called `uuid_uppercase` which returns the player's UUID and capitalizes every letter. This doesn't have a genuine use; it's just for demonstration and practice purposes. If it did have a use, then the author of this guide page would have already contributed it.

We want to a return a single string, so our return type will be ElementTag. Additionally, we can use the `getUUID()` method on `object` to get the player's UUID. `UUID` is a Java utility class that has a `toString()` method, so we can use that alongside `toUpperCase()` to get what we want.

The `ElementTag` class has many constructors, including one that can take a single `String`, so we'll use that.

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    return new ElementTag(object.getUUID().toString().toUpperCase());
});
```

Put this into the `register` method, build Denizen, and put the jar into your `plugins` folder. Now, if you start the server and run `/ex narrate <player.uuid_uppercase>` in-game, it'll display your UUID in uppercase.

![](images/uuid_uppercase.png)

### Taking Tag Input

Let's mess with the player's UUID a bit more. We'll be editing our `uuid_uppercase` tag to take a boolean input that represents whether the UUID should be repeated once with a space in between.

We can use the `attribute` parameter to check if the tag has input with `hasParam()`. If so, we can get the input as an element with `getParamElement()`. The `ElementTag` class has a variety of methods for returning different primitive values depending on its internal value; we can get the boolean input by calling `asBoolean()`.

The above logic can be turned into one if statement like so:

```java
if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
    // ...
}
```

We can then move our UUID string to a variable and modify it if the condition passes <span class="parens">(concatenation is fine)</span>. After that, we just return it as an element like before.

```java
tagProcessor.registerTag(ElementTag.class, "uuid_uppercase", (attribute, object) -> {
    String uuid = object.getUUID().toString().toUpperCase();
    if (attribute.hasParam() && attribute.getParamElement().asBoolean()) {
        uuid = uuid + " " + uuid;
    }
    return new ElementTag(uuid);
});
```

With this setup, the tag input is optional; you don't even need to use `[]`. If you test it and input `true`, however, it should return two uppercase UUIDs separated by a space.

### Documenting Tags: Meta Entries

We have a complete and functional tag, but there's one more thing we're missing: documentation! If you've ever wondered how the [meta documentation site](https://denizenm-meta.middlexen.dev/) works, it actually looks through all the Denizen code and finds custom comments to parse. We call this **meta documentation** because it is documentation that exists next to, but not as a direct part of, the feature it's documenting. For tags, it look like this:

```text
// <--[tag]
// @attribute <ObjectTag.tag_name>
// @returns ObjectTag
// @mechanism ObjectTag.mech_name
// @description
// This is the description of the tag.
// -->
```

Note that "attribute" is just another term for tag. Keep in mind that this needs to display exactly how the tag should be used, so if the tag takes input, you'll need to account for it. The `@mechanism` key is optional; if present, it means that the supplied mechanism is the direct counterpart to the tag.

The `@returns` key is the tag type of the returned value. In our case, it's just `ElementTag`, since we're returning a piece of text. However, you'll need to be more specific at times; ElementTags can contain booleans, integers, and decimals. For those cases, we denote the specific type in parentheses: `ElementTag(Boolean)`, `ElementTag(Number)`, and `ElementTag(Decimal)` respectively. This specification also applies to ListTags: for example, if you had a list of locations, you'd denote the type as `ListTag(LocationTag)`.

Meta entries are stuck directly above the tag code. Here's what it would look like on our tag:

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

Note that while meta-documentation is, as far as your IDE cares, just a text comment, it is in fact a very strict format that must be followed with care. This is because multiple services automatically parse and make use of this metadata. For example, if you forgot the `()` around the `<repeat>` in the above example, [the script editor](/guides/first-steps/script-editor) would display an error on any script that tried to use the tag without the parameter.

### Creating Mechanisms

Mechanisms are registered the same way as tags: on the type's `tagProcessor`, inside the static `register` method, with `registerMechanism`. It takes the mechanism's name, whether it may be used as property input, the class of the input it expects, and a lambda.

The lambda gets three parameters: `object`, the object being adjusted; `mechanism`, which holds the input and has helper methods; and `input`, the input already converted to the class you asked for.

Let's make a mechanism for ItemTag called `wrap_brackets` that takes an integer. It wraps the item's display name in brackets, with that many spaces inside them:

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

Let's go through it.

First, the input is checked. `requireInteger()` checks that the input is a whole number. If it isn't, it shows an error itself and returns `false`, so we just stop. Methods starting with `require` exist for other types as well, like `requireBoolean()` and `requireObject(...)`.

Next, the errors. Generally, try to catch reasonably possible bad input and explain it cleanly. It isn't strictly required, but it keeps Denizen friendly to new scripters: an unchecked error can be very hard for them to track down. `echoError("...")` exists both on `attribute` in tags and on `mechanism` in mechanisms. It doesn't stop the code by itself, so return right after it. In a tag you return `null`, which the tag system understands as an invalid tag.

**`false` as the second argument** means the mechanism can't be used as property input, that is, inside object notation like `stick[wrap_brackets=2]`. That's right for mechanisms that change an existing object rather than describe it.

It's time we talk about **NMS** <span class="parens">(short for `net.minecraft.server`, the core Minecraft server package)</span>. Denizen uses NMS code when the Paper API doesn't support a feature, or when code has to differ between Minecraft versions. Display names are a good example: they are handled through a special helper so advanced text features like alternate fonts survive.

Denizen gives access to NMS tools through the `NMSHandler` class and its helpers. Here we need `ItemHelper`, which is `NMSHandler.itemHelper`. Its `getDisplayName(ItemTag)` and `setDisplayName(ItemTag, String)` do the rest.

Remember that you'll need the [`inventory`](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory) command to adjust an item in your inventory, for example `- inventory adjust slot:hand wrap_brackets:2`. The item also needs a display name first <span class="parens">(that's what the error check is for)</span>.

Mechanisms have meta entries too, as you can see above. Here's the template:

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

<span class="parens">Some older types still match mechanisms by name inside an `adjust(Mechanism)` method, with `mechanism.matches("name")`. You'll see that in older code; new mechanisms should use `registerMechanism`.</span>

### Properties?

Many objects in Denizen can be described by some core type, combined with a set of specific details about that object. Each specific detail that is necessary to accurately define the identity of an object is called a **Property**.

For example, `MaterialTag`, when used to identify block types, has a core type - the Material enum value - and various specific datapoints about the block data. For example, [`MaterialTag.half`](https://denizenm-meta.middlexen.dev/Docs/Tags/materialtag.half) is the "half" value of a material like a bed - the head half, or the foot half. The head-half of a bed is a different precise block-type than the foot-half of a bed. This shows up in Denizen like `red_bed[half=head]`. When this material is read by Denizen, it creates an instance of `MaterialTag` with the material type `red_bed`, and then adjusts the `half` mechanism with a value of `head` to produce the final valid object. When `identify()` is called on the instance, it reads through all properties and includes them in the output.

Each property lives in its own class. A property needs a name, a mechanism to set it, and a way to read the current value back in a form the mechanism accepts. Almost always it also gets a tag with the same name.

Here's a complete modern property from the Denizen source, `ItemFireworkPower`:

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

What each part does:

- `extends ItemProperty<ElementTag>`: the base class for item properties, with the type of the property's value. Other types have their own base classes, such as `EntityProperty` and `MaterialProperty`.
- `describes`: whether this property applies to the given object at all. Firework power only makes sense for fireworks, so it checks for `FireworkMeta`.
- `getPropertyValue`: the current value. If it returns `null`, the property is left out of the object's notation, which is right for default or unset values.
- `getPropertyId`: the property's name, the same as the mechanism and tag names.
- `setPropertyValue`: what the mechanism does.
- `register`: `autoRegister` creates the tag and the mechanism by that name in one go. The last argument says whether the tag is *static*, meaning its result depends only on the object and its input, so Denizen may work it out in advance. When in doubt, `false` is the safe choice.
- The `// <--[property]` meta entry documents the tag and the mechanism at once.

`as(...)` and `editMeta(...)` are helpers from `ItemProperty` for reading and changing the item's meta.

For a property to be recognized, it has to be registered itself. Registrations live in the `PropertyRegistry` class in the `properties` package:

```java
PropertyParser.registerProperty(ItemFireworkPower.class, ItemTag.class);
```

Keep the call in alphabetical order with the other properties of the same type.

<span class="parens">Older properties implement the `Property` interface directly, with static `describes` and `getFrom` methods, a `handledMechs` array and an `adjust` method. About half of the properties still look like that. They work, but for a new property use the base classes above.</span>

Take a look at the existing property classes for more examples!

#### Extensions

Sometimes a project needs to add tags to a type that's defined somewhere else. The Paper implementation of Denizen does this for core types: `BukkitElementExtensions` adds tags to ElementTag by calling `ElementTag.tagProcessor.registerTag(...)` from its own static `register` method. Depenizen does the same to add plugin-specific tags to PlayerTag and other types.

An extension class like that:
- holds no state and isn't a property, it only registers tags and mechanisms;
- calls the other type's `tagProcessor` directly;
- lives in a different project or package than the type it extends;
- has its `register` method called once when the plugin starts.

Older code does the same with an "extension property": a class that implements `Property`, has no checks in `describes` other than the object type, and always returns `null` from `getPropertyString`. You'll still come across those.

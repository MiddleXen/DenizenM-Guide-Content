Fancier Sticks: Making Custom Items
-----------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why You Need This

Sooner or later you'll want items of your own: a magic wand, a sword with a story, a key to a reward chest. You could build an item like that with commands every time, giving it a name, a description and enchantments. But it's much easier to describe it once in a special script, and from then on just write its name wherever you need the item.

That kind of script is called an **item script**. It's a template: Denizen builds the item from it every time you give it, drop it, or put it in an inventory.

### Your First Item

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
```

Let's go over the keys:

- `type: item` — this is an item script.
- `material` — which regular item it's made from. This is the only required key. Here it's a blaze rod.
- `display name` — the item's name. Colour tags work just like in `narrate`.
- `lore` — the description lines under the name. It's a list, each line starting with `-`.

Save the file, run `/ex reload` and give yourself the item:

```text
/ex give magic_wand
```

![](images/item_magic_wand.png)

The two grey lines at the bottom aren't part of the item. That's technical info the game shows when advanced tooltips are turned on <span class="parens">(`F3+H`)</span>. Without them the tooltip ends at "Holds 3 charges.".

The script name now works anywhere an item is expected: `- give magic_wand`, `- drop magic_wand <player.location>`, `<item[magic_wand]>`.

<span class="parens">(In some examples you'll see colours like `<&[item]>` and `<&[lore]>`. Those are named colours from `plugins/Denizen/config.yml`. They're handy when you want to change the colour of all your items in one place, but regular `<&6>` and `<&7>` work just as well.)</span>

### Enchantments and Mechanisms

```dscript_green
ancient_sword:
    type: item
    material: iron_sword
    display name: <&b>Ancient Sword
    lore:
    - <&7>Found deep in an old ruin.
    enchantments:
    - sharpness:3
    mechanisms:
        unbreakable: true
```

- `enchantments` — a list of enchantments written as `name:level`.
- `mechanisms` — any item mechanisms. These are the same mechanisms the `adjust` command uses <span class="parens">(they have [their own page](/guides/basics/mechanisms))</span>. Here `unbreakable: true` makes the sword unbreakable.

![](images/item_ancient_sword.png)

To see which mechanisms items have, check the meta: search for `ItemTag.` in the **Mechanisms** section <span class="parens">(how to search is covered on the [finding the right tool](/guides/basics/finding-tools) page)</span>. For example, `item_model` and `custom_model_data` come in handy once you get to [resource packs](/guides/non-denizen/resource-packs) and want to give an item its own texture.

### An Item That Does Something

On its own, an item script only describes the item. To make the wand do something, you need a `world` script with an event. In events, the item is recognized simply by its script name:

```dscript_green
magic_wand_events:
    type: world
    events:
        on player right clicks block with:magic_wand:
        - ratelimit <player> 1s
        - strike <player.cursor_on[50]||<player.location.forward[10]>>
```

- `with:magic_wand` — the event only fires if the player is holding our wand, not just any blaze rod.
- `ratelimit <player> 1s` — at most once per second per player. Without it, holding the mouse button down would start a thunderstorm.
- `strike` sends lightning where the player is looking, or 10 blocks ahead if they're looking at the sky.

<span class="parens">(Despite the name, `player right clicks block` also fires when clicking the air.)</span>

If you need to check the item inside a script rather than in the event line, there are two ways. The first is to compare the item's script name:

```dscript_blue
- if <player.item_in_hand.script.name||none> == magic_wand:
    - narrate "You're holding the wand!"
```

The `||none` is required here. A regular item, like a plain blaze rod, has no script, and without a fallback the tag prints an error to the console. With `||none` it simply returns `none`, and the comparison is false.

The second way is `advanced_matches`. It understands the same things as the event line after `with:`, so it doesn't need a fallback:

```dscript_blue
- if <player.item_in_hand.advanced_matches[magic_wand]>:
    - narrate "You're holding the wand!"
```

Both work. `advanced_matches` is handier when you need to check several items at once: `advanced_matches[magic_wand|ancient_sword]`.

### Flags on Items

Items can have flags, just like players. The flag is stored in the item itself: give the wand to a friend, and the flag goes with it. Let's give the wand some charges:

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
    flags:
        charges: 3

magic_wand_events:
    type: world
    events:
        on player right clicks block with:magic_wand:
        - ratelimit <player> 1s
        - if <context.item.flag[charges]> <= 0:
            - narrate "<&c>Your wand is out of charges."
            - stop
        - inventory flag slot:hand charges:--
        - strike <player.cursor_on[50]||<player.location.forward[10]>>
        - narrate "<&e>Charges left: <player.item_in_hand.flag[charges]>"
```

- `flags:` in an item script sets the flags the item is created with. Every new wand starts with 3 charges.
- `<context.item>` is the item that was clicked with. We read the flag from it.
- `- inventory flag slot:hand charges:--` changes the flag on the held item. The regular `flag` command won't do here: the item sits in an inventory, and it has to be changed right there.
- The last line reads the flag from `<player.item_in_hand>`, because `<context.item>` is a snapshot of the item at the moment of the click and still has the old value.

![](images/item_wand_charges.png)

### Crafting

You can add a recipe to an item script, so the item can be made at a crafting table:

```dscript_green
magic_wand:
    type: item
    material: blaze_rod
    display name: <&6>Magic Wand
    lore:
    - <&7>Right click to call down lightning.
    - <&7>Holds 3 charges.
    flags:
        charges: 3
    recipes:
        1:
            type: shaped
            input:
            - air|diamond|air
            - air|blaze_rod|air
            - air|blaze_rod|air
```

- An item can have several recipes, so they're numbered: `1:`, `2:` and so on.
- `type: shaped` is a recipe with a shape, like most things in the game. There are other types too: `shapeless` <span class="parens">(no shape, just a set of items)</span>, `furnace`, `stonecutting`, `smithing` and more.
- `input` — three rows of three slots each, separated with `|`. `air` is an empty slot.

![](images/item_wand_recipe.png)

A new recipe only shows up in the recipe book after you rejoin the server. It can be crafted right away, though.

Ingredients can be your own items too: write another item script's name instead of `diamond`.

#### Furnaces and Shapeless Crafting

Recipes aren't only for the crafting table. Here's an item with two recipes at once: it can be smelted in a furnace or crafted without a shape:

```dscript_green
fire_crystal:
    type: item
    material: blaze_powder
    display name: <&c>Fire Crystal
    lore:
    - <&7>Still warm to the touch.
    recipes:
        1:
            type: furnace
            cook_time: 5s
            experience: 2
            input: magma_cream
        2:
            type: shapeless
            input: blaze_powder|redstone|glowstone_dust
```

Recipe `1` is for the furnace:

- `input` — what goes into the furnace. It's a single item, not three rows: a furnace only has one slot.
- `cook_time` — how long it takes to smelt. Without this key it's 2 seconds.
- `experience` — how much XP the player gets when taking out the result.

Put in a magma cream, and 5 seconds later take out the crystal:

![](images/item_furnace_recipe.png)

Instead of `furnace` you can write `blast` <span class="parens">(blast furnace)</span>, `smoker` or `campfire`. They take the same keys.

Recipe `2` is shapeless crafting. In `input` you list, separated with `|`, what goes on the crafting table. Where exactly the items are placed doesn't matter:

![](images/item_shapeless_recipe.png)

### Good to Know

- **Changing the script doesn't touch items already given out.** The name, lore and flags are written into the item when it's created. Change the `display name`, and new wands get the new name, while the ones players already have keep the old one.
- **Don't rename the script once players have the item.** An item remembers its script name. Rename `magic_wand` to `wand`, and the old wands stop matching `with:wand` and turn into regular blaze rods with a fancy name.
- **Vanilla recipes don't accept your item.** The wand can't be used in a vanilla recipe in place of a blaze rod. If you want that, add `allow in material recipes: true` to the script.

### Common Mistakes

- **Forgetting `/ex reload`** after an edit. The script wasn't reloaded, so `give` hands out the old version or says the item doesn't exist.
- **Indentation in `recipes` and `flags`.** These are nested keys, and they need their own indentation level. The editor extension will point out the mistake.
- **The wrong `material`.** It has to be a real material from the game: `blaze_rod`, not `blaze_stick`. You can check with `/ex give blaze_rod`.
- **Changing the flag with `flag`.** For an item in an inventory you need `inventory flag`.

### Related Technical Docs

If you want to read a lot more about custom items, here are a few technical guides you might consider...

Note: most users, especially those learning from the Denizen for the first time, should just continue on to the next guides page. These references might be of interest to later come back to after you've learned Denizen as far as this guide teaches.

- [Item script containers doc](https://denizenm-meta.middlexen.dev/Docs/Languages/item%20script%20containers) — every key and every recipe type
- [Book script containers doc](https://denizenm-meta.middlexen.dev/Docs/Languages/book%20script%20containers)
- [Inventory command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/inventory)

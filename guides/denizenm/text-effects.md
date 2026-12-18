Text Styling
------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What's New

In DenizenM you can color not only text but its shadow, and put icons and player heads right into a line:

![](images/text_effects.png)

```dscript_green
text_effects:
    type: task
    script:
    - narrate "<&shadow_color[#ff4d6d]>Red shadow"
    - narrate "<&shadow_gradient[from=#51a2ff;to=#FFF085]>Shadow with a gradient"
    - narrate "<&dual_gradient[from=#51a2ff;to=#FFF085;s_from=#FFF085;s_to=#51a2ff]>Text and shadow gradients at once"
    - narrate "Price: 5 <&sprite[minecraft:items:item/emerald]>"
    - narrate "<&head[Notch]> Notch joined the party"
```

It works anywhere Denizen shows text: chat, item names and lore, titles, holograms.

### Shadow Color

Every letter in Minecraft has a shadow. It's normally dark, but you can set its color:

- `<&shadow_color[#ff4d6d]>`: a single color;
- `<&shadow_gradient[from=...;to=...]>`: a smooth transition;
- `<&dual_gradient[from=...;to=...;s_from=...;s_to=...]>`: two transitions at once. `from` and `to` are for the text, `s_from` and `s_to` for the shadow.

Each lasts until the next color or the end of the text. To color only a part, use the same tags on that piece: `.shadow_color[...]`, `.shadow_gradient[...]` and `.dual_gradient[...]`:

```dscript_green
- narrate "You got a <element[Legendary Sword].shadow_gradient[from=#ff8800;to=#ffee00]>!"
```

You can make the shadow more transparent, or remove it, by giving the color an alpha from 0 to 255: `<&shadow_color[<color[#51a2ff].with_alpha[0]>]>`.

### Icons In Text

`<&sprite[...]>` inserts a picture from the game. The brackets take a texture atlas and a path to the picture:

- `<&sprite[minecraft:items:item/emerald]>`: an item;
- `<&sprite[minecraft:blocks:block/stone]>`: a block.

Icons from your own [resource pack](/guides/non-denizen/resource-packs) work too.

### Player Heads

`<&head[Notch]>` shows a player's face by name. It also takes a UUID, `<player.skin_blob>`, or a base64 texture.

An exclamation mark before the name, `<&head[!Notch]>`, removes the skin's outer layer: hats, glasses and hair over the head.

For example, a nice join message:

```dscript_green
join_message:
    type: world
    events:
        on player joins:
        - determine "<&head[<player.skin_blob>]> <&[emphasis]><player.name> <&[base]>joined the game"
```

### Clicks Without Commands

Text in chat is usually made clickable with a command: click it, and the player runs it. In DenizenM a click can send the server an event of its own, with no command needed:

```dscript_green
shop_link:
    type: task
    script:
    - narrate "<element[<&a><&lb>Buy a sword<&rb>].on_click[shop:buy iron_sword].type[CUSTOM]>"

shop_click:
    type: world
    events:
        on player custom click id:shop:buy:
        - choose <context.payload>:
            - case iron_sword:
                - give iron_sword
```

`on_click` takes the click's name as `group:action`, then any text after a space. The event gets them in `<context.id>` and `<context.payload>`.

These clicks don't have to be registered, so they survive a server restart. You can put them in a book or an item's lore and they'll keep working.

Just remember that a modified client can send any name and any text. Check `<context.payload>` the same way you'd check [command arguments](/guides/basics/player-commands), and don't hand a player something just because a click said so.

### Related Technical Docs

- [&shadow_color tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26shadow_color)
- [&sprite tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26sprite)
- [&head tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26head)
- [Player custom click event doc](https://denizenm-meta.middlexen.dev/Docs/Events/player%20custom%20click)

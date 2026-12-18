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

**Transparency.** If you don't give one, the shadow is drawn at 39% opacity, about like a normal Minecraft shadow. That's why `<&shadow_color[#ff4d6d]>` looks softer than you might expect. For a solid shadow, add two alpha digits: `#ff4d6dff`. `with_alpha` on a color, or four numbers like `co@255,77,109,255`, work too. Zero removes the shadow entirely: `<&shadow_color[<color[#51a2ff].with_alpha[0]>]>`.

A shadow gradient changes the alpha smoothly too, so a shadow can fade away towards the end of a line:

```dscript_green
- narrate "<element[This shadow fades out as it goes].shadow_gradient[from=co@255,0,0,200;to=co@255,0,0,20]>"
```

**Where a shadow ends.** `<&shadow_color[...]>` works like a color code: until the next color or `<&r>`. `.shadow_color[...]` only covers its own piece and never leaks past it.

### Icons In Text

`<&sprite[...]>` inserts a picture from the game. The brackets take a texture atlas and a path to the picture:

- `<&sprite[minecraft:items:item/emerald]>`: an item;
- `<&sprite[minecraft:blocks:block/stone]>`: a block.

Icons from your own [resource pack](/guides/non-denizen/resource-packs) work too.

When you leave the atlas out, `minecraft:blocks` is used, so blocks only need the short form: `<&sprite[block/stone]>`. Items always need the atlas: `minecraft:items:item/emerald`. The path goes without `textures/` and without `.png`. A picture from your own pack takes its namespace after the atlas: `<&sprite[minecraft:items:mypack:item/ruby]>`.

### Player Heads

`<&head[Notch]>` shows a player's face by name. It also takes a UUID, `<player.skin_blob>`, or a base64 texture.

An exclamation mark before the name, `<&head[!Notch]>`, removes the skin's outer layer: hats, glasses and hair over the head.

The skin for a name is looked up by the player's own client, so the server doesn't need internet access for it. A name longer than 16 characters, or anything that isn't a name, UUID or skin, becomes Steve's head, with an error in the debug. That's a safeguard: oversized text in chat would disconnect everyone who saw it <span class="parens">(more on that below)</span>.

Heads and icons can go inside a gradient too. They show up once, not once per letter.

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

A few small things:

- The click's name is lowercased: `Shop:Buy` arrives as `shop:buy`.
- Always give the group. Without one the name gets `minecraft:`, so `on_click[buy ...]` arrives as `minecraft:buy`.
- Only the first space separates the name from the text; any other spaces stay in the text.
- With no text, `<context.payload>` returns nothing, so read it with a fallback: `<context.payload||>`.
- The switch takes a pattern: `on player custom click id:shop:*` catches every click in the `shop` group.

### When Text Looks Wrong

To see exactly what a player will get, print the text with `to_raw_json`:

```dscript_green
- narrate "<element[Hello].shadow_color[#ff0000].to_raw_json>"
```

It shows every piece, with its color and shadow. The shadow is written as one number: `1694433280` is red at 39%, and `-65536` is solid red.

**Huge text disconnects the player.** A single string inside a message can't be longer than 65,535 bytes. That's a limit of the game itself. Go over it, and the message isn't sent, and the player it was meant for is kicked from the server. This happens most often with `/ex narrate` on a huge list, like every block in an area. Send large data to the console or a file with `log`, or cut it down: `<[list].first[50]>`.

### Related Technical Docs

- [&shadow_color tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26shadow_color)
- [&sprite tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26sprite)
- [&head tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/%26head)
- [Player custom click event doc](https://denizenm-meta.middlexen.dev/Docs/Events/player%20custom%20click)

Resource Packs: Custom Items, Sounds And Fonts
----------------------------------------------

A resource pack changes how the game looks and sounds for the player. Denizen can't draw a new sword or play a new tune by itself, but it can tell the client which model to show and which sound to play. This page walks through building a small pack with a custom item, a custom sound and custom font images, and using all of them from Denizen scripts.

Everything here was checked on Minecraft 1.21.11 and 26.4. Packs changed a lot in 1.21.4, so older tutorials found online often won't work anymore.

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Where The Pack Lives

Open the Resource Packs menu in your Minecraft client and click "Open Pack Folder". Create a new folder there for your pack, for example `examplepack`.

While you're working on it, keep the pack as a plain folder, not a `.zip`. Then you can edit files and press `F3 + T` in-game to reload resource packs and see the change right away. You only need a `.zip` when it's time to send the pack to players.

By the end of this page, the pack will look like this:

```text
examplepack/
├── pack.mcmeta
└── assets/
    ├── examplepack/
    │   ├── font/
    │   │   ├── examplefont.json
    │   │   └── gui.json
    │   ├── items/
    │   │   └── ubersword.json
    │   ├── models/item/
    │   │   ├── prosword.json
    │   │   └── ubersword.json
    │   ├── sounds/custom/
    │   │   ├── fanfare1.ogg
    │   │   └── fanfare2.ogg
    │   ├── sounds.json
    │   └── textures/
    │       ├── gui/custom_inventory.png
    │       ├── item/prosword.png
    │       ├── item/ubersword.png
    │       └── samplefolder/
    │           ├── sampleimage.png
    │           └── sampleimage2.png
    └── minecraft/
        └── items/
            └── wooden_sword.json
```

Every folder and file name must be lowercase, with no spaces. Stick to `a-z`, `0-9`, `_` and `-`.

### `pack.mcmeta`

This file sits at the root of the pack and tells Minecraft which versions the pack is made for.

```json
{
  "pack": {
    "description": "My Fancy Resource Pack",
    "min_format": 75,
    "max_format": 104
  }
}
```

`min_format` and `max_format` are the oldest and newest pack format the pack supports. Each Minecraft version has its own number:

| Minecraft | Resource pack format |
|---|---|
| 1.21.11 | 75 |
| 26.2 | 88 |
| 26.3 | 97.1 |
| 26.4 | 104 |

If your pack has to work on several versions, put the oldest one in `min_format` and the newest one in `max_format`. A version outside that range marks the pack as incompatible in the menu.

`description` is the text shown under the pack's name in the menu. It can be a plain string, or a text component like `{"text": "My Pack", "color": "gold"}`.

Optionally you can add `pack.png` next to it, a square picture that serves as the pack's icon.

### Your Own Namespace

Inside `assets` you can have a `minecraft` folder, which replaces vanilla files, and folders of your own, which add new ones. Put everything new into a folder of your own, like `assets/examplepack/`. Then your files never collide with vanilla ones or with other packs.

You only need the `minecraft` folder when you're changing something that already exists, like the look of a vanilla item.

### Custom Items

Since 1.21.4 an item's look is described in three steps:

1. **Item model definition** in `items/`. It decides which model to show, and can switch between models depending on the item's data.
2. **Model** in `models/`. The item's shape: a flat picture, or a 3D model.
3. **Texture** in `textures/`. The picture itself, a `.png`.

#### The Simple Way: `item_model`

The cleanest way is to give the item its own model with the `item_model` mechanism. Vanilla items stay untouched.

The definition goes in `assets/examplepack/items/ubersword.json`:

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "examplepack:item/ubersword"
  }
}
```

It refers to the model `examplepack:item/ubersword`, which is the file `assets/examplepack/models/item/ubersword.json`:

```json
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "examplepack:item/ubersword"
  }
}
```

`parent` borrows the shape of a vanilla model: `item/handheld` is held in hand like a tool, and `item/generated` is a regular flat item. `layer0` points to the texture `assets/examplepack/textures/item/ubersword.png`. A regular item texture is 16x16 pixels.

Now the Denizen side:

```dscript_green
uber_sword:
    type: item
    material: wooden_sword
    display name: <light_purple>Uber Sword
    mechanisms:
        item_model: examplepack:ubersword
```

`- give uber_sword` and you're holding your own sword:

![](images/custom_items.png)

<span class="parens">The purple sword is `uber_sword`, the golden one is `pro_sword` from the next section, and the third is a regular wooden sword for comparison.</span>

Models of your own are easiest to make in [Blockbench](https://blockbench.net/). It's free and exports straight to the `.json` format Minecraft needs.

#### Through `custom_model_data`

Sometimes you'd rather keep the vanilla item and only change its look when it has certain data. For that the item model definition can use `select` on `custom_model_data`. Since this changes a vanilla item, the file goes into the `minecraft` folder: `assets/minecraft/items/wooden_sword.json`.

```json
{
  "model": {
    "type": "minecraft:select",
    "property": "minecraft:custom_model_data",
    "cases": [
      {
        "when": "prosword",
        "model": { "type": "minecraft:model", "model": "examplepack:item/prosword" }
      }
    ],
    "fallback": { "type": "minecraft:model", "model": "minecraft:item/wooden_sword" }
  }
}
```

A wooden sword with the string `prosword` in its `custom_model_data` gets the model `examplepack:item/prosword`. Every other wooden sword falls back to the normal one.

> **In DenizenM:** `custom_model_data` takes a map with lists of `floats`, `strings`, `flags` and `colors`, and strings are much easier to read than numbers. In regular Denizen this mechanism only takes a single number.

The item script for the golden sword:

```dscript_green
pro_sword:
    type: item
    material: wooden_sword
    display name: <gold>Pro Sword
    mechanisms:
        custom_model_data: <map[strings=<list[prosword]>]>
```

### Custom Sounds

Sounds go in the `sounds` folder of your namespace, as `.ogg` files. Other formats won't play. Any audio editor can export to `.ogg`; [Audacity](https://www.audacityteam.org/) is free and does the job.

Then list them in `assets/examplepack/sounds.json`:

```json
{
  "quest.fanfare": {
    "sounds": [
      { "name": "examplepack:custom/fanfare1" },
      { "name": "examplepack:custom/fanfare2" }
    ],
    "subtitle": "Excited Trumpet Noises"
  }
}
```

`quest.fanfare` is the sound's name. Together with the namespace it becomes `examplepack:quest.fanfare`.

In `sounds` list the files, without the `.ogg` extension. If there are several, one is picked at random each time. `subtitle` is what players with subtitles on will see.

Each file can also have settings, written like `{"name": "examplepack:custom/fanfare1", "volume": 0.5}`:

- `volume`: from `0.0` to `1.0`, default `1.0`.
- `pitch`: default `1.0`. Lower makes it deeper, higher makes it higher.
- `weight`: how often this file is picked compared to the others. Default `1`.
- `stream`: default `false`. Turn it on for sounds longer than a few seconds, like music, so they don't load into memory all at once.
- `preload`: default `false`. If `true`, the sound loads with the pack rather than the first time it plays.
- `attenuation_distance`: how far away the sound can be heard, in blocks. Default `16`.
- `type`: `file` by default. `event` means `name` is the name of another sound event rather than a file.

Playing the sound from Denizen:

```dscript_green
quest_fanfare:
    type: task
    script:
    - playsound <player> sound:examplepack:quest.fanfare custom
```

The `custom` argument tells `playsound` this is a sound name from a resource pack, not one of the built-in ones. You can also give a volume above `1.0` in `playsound`: the sound won't get louder, but it'll be heard farther away.

### Custom Fonts

Fonts let you put any picture into text: icons, emoji, even a whole background for a menu.

#### A Simple Font

Create `assets/examplepack/font/examplefont.json`:

```json
{
  "providers": [
    {
      "type": "bitmap",
      "file": "examplepack:samplefolder/sampleimage.png",
      "ascent": 8,
      "height": 8,
      "chars": ["a"]
    },
    {
      "type": "bitmap",
      "file": "examplepack:samplefolder/sampleimage2.png",
      "ascent": 8,
      "height": 8,
      "chars": ["b"]
    }
  ]
}
```

Each entry ties a character to a picture. Here `a` becomes `sampleimage.png` and `b` becomes `sampleimage2.png`. Put the pictures in `assets/examplepack/textures/samplefolder/`. The size can be anything (8x8, 32x32, 128x128 and so on). If you need pictures to test with, take these: [sampleimage.png](images/denizen_pack_image.png), [sampleimage2.png](images/denizen_pack_image2.png).

Reload the pack and try:

`/ex narrate <&font[examplepack:examplefont]>ab`

Note `examplepack` (the namespace folder) and `examplefont` (the file name). The text `ab` turns into the two pictures:

![](images/custom_font_demo.png)

To put pictures in the middle of a normal line, use `.font` on just that piece:

`/ex narrate "Hi there <element[ab].font[examplepack:examplefont]> how's it going?"`

Or switch back to the normal font with `<&font[minecraft:default]>`.

#### More Pictures

Copy one entry from `{` to `}`, add a comma between entries (but not after the last one), give it a new character and a new file.

Some people use characters like `\uE001` in the JSON and `<&chr[E001]>` in scripts, counting up for each new picture. It's handy for keeping things in order, but regular letters are fine too, since the font only applies where you use `<&font>`.

#### Size And Position

The size of the `.png` doesn't matter. What decides it is `height`, how tall the picture is on screen, and `ascent`, how far it's shifted up from the line. For normal text both are `8`.

In chat, pictures taller than `8` will overlap neighboring lines.

> **In DenizenM:** for item and block icons you don't need a font at all: `<&sprite[minecraft:items:item/emerald]>` puts any texture from the game or your pack straight into text. See [Text Styling](/guides/denizenm/text-effects).

### A Custom Inventory Menu

A picture can be placed in an inventory's title. If it's the size of the whole window and shifted into the right spot, it covers the regular chest background. That's how menus with fully custom looks are made.

Create `assets/examplepack/font/gui.json`:

```json
{
  "providers": [
    {
      "type": "bitmap",
      "file": "examplepack:gui/custom_inventory.png",
      "ascent": 13,
      "height": 127,
      "chars": ["b"]
    },
    {
      "type": "space",
      "advances": {
        "-": -8,
        "=": -169
      }
    }
  ]
}
```

`b` is the picture, a background for a six-row chest. The `space` type doesn't draw anything, it only moves the text: `-` moves 8 pixels left so the picture starts at the window's edge, and `=` moves back 169 pixels so the regular title text starts in its usual place.

As a starting point, take [this template of a vanilla chest](images/vanilla_inventory_reference.png) and draw over it. [Here's an edited one, for example](images/custom_inventory.png).

Now the inventory script:

```dscript_green
example_gui:
    type: inventory
    debug: false
    gui: true
    inventory: chest
    title: <&f><&font[examplepack:gui]>-b=<&font[minecraft:default]><&0>Hello there!
    slots:
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [stick] [] [] [] []
    - [] [stone] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
    - [] [] [] [] [] [] [] [] []
```

Piece by piece, the title is:

- `<&f>`: white, so the picture's colors aren't tinted;
- `<&font[examplepack:gui]>`: switch to our font;
- `-`: step to the window's edge;
- `b`: draw the background;
- `=`: step back to where the title normally starts;
- `<&font[minecraft:default]><&0>`: back to the normal font and a dark text color;
- `Hello there!`: the title itself.

Open it with `/ex inventory open d:example_gui`:

![](images/example_inv_demo.png)

You don't have to follow the vanilla layout: hide slots, draw buttons, anything. The template just helps you see where items will show up. Leave the slots slightly transparent if you want the highlight when hovering an item to show.

Here's an example closer to a real one: [(click to download)](images/awful_inv_demo.png)

![](images/masterpiece_inv.png)

*The picture above is a reminder that even once you've mastered scripting, it's worth hiring an artist for the resource pack instead of drawing everything yourself.*

More ideas for custom menus can be found in the `#showcase` channel on [our Discord](https://discord.gg/F2nftfP3nq).

### Sending The Pack To Players

So far the pack only works for you. To get it to every player:

1. **Make a `.zip`.** `pack.mcmeta` must be at the root of the archive, not inside another folder. Select the contents of the pack folder and zip those, not the folder itself.
2. **Upload it somewhere with a direct download link.** The link must download the file itself, not open a page with a download button.
3. **Get the SHA-1 hash of the file.** On Windows: `certutil -hashfile examplepack.zip SHA1`, on Linux and macOS: `sha1sum examplepack.zip`. The hash lets the client tell whether the pack changed, so it doesn't download it again every time.
4. **Send it from a script:**

```dscript_green
server_pack:
    type: world
    events:
        after player joins:
        - resourcepack url:https://example.com/examplepack.zip hash:0123456789abcdef0123456789abcdef01234567 forced
        on resource pack status status:DECLINED:
        - narrate "<red>Without the server pack some items will look wrong."
```

`forced` means players who decline the pack get disconnected. Leave it out if the pack is optional. The `resource pack status` event tells you whether the player accepted the pack and whether it loaded.

You can also set the pack in `server.properties` with the `resource-pack` and `resource-pack-sha1` settings. Then it's sent without any script at all.

> **In DenizenM:** `resourcepack add` sends one more pack on top of the ones already loaded, and the `remove_resource_pack` and `remove_resource_packs` mechanisms take them back off. That makes it easy to, say, load a separate pack only for an event.

### When Something Doesn't Work

Minecraft barely complains about broken packs, so here's what to look for:

- **A purple and black square.** The texture wasn't found: check the path in `layer0` and that the `.png` exists there.
- **The item looks completely vanilla.** The item model definition wasn't found or doesn't match. Check the name in `item_model`, the path in `items/`, and that the pack is turned on.
- **A missing-model cube.** The definition was found, but the model in `models/` wasn't.
- **Nothing helps.** Open the client's log, `logs/latest.log` in the Minecraft folder. Errors in models and JSON files show up there with the file name.

To check whether a JSON file is valid, [a JSON validator](https://jsonformatter.curiousconcept.com/) helps. A comma after the last element, or a missing one between elements, is the most common mistake.

The best reference for how vanilla items are built is the vanilla game itself. Open the version jar from `.minecraft/versions/` as a zip archive: in `assets/minecraft` you'll find every vanilla item definition, model and texture. Copy only the files you're going to change into your pack, not the whole folder.

### Related Technical Docs And Links

* [Playsound command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/playsound)
* [Resourcepack command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/resourcepack)
* [ItemTag.item_model mechanism doc](https://denizenm-meta.middlexen.dev/Docs/Mechanisms/itemtag.item_model)
* [Blockbench](https://blockbench.net/)
* [JSON Formatter and Validator](https://jsonformatter.curiousconcept.com/)

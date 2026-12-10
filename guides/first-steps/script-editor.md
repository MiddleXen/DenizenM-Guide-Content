Setting Up Your Script Editor
-----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### The Editor

Denizen scripts are plain text files, and you can open them with anything. But the most comfortable way to write them is **VS Code** with the **refined DenizenScript** extension. It highlights the syntax, suggests commands and tags as you type, shows documentation when you hover over things, and finds mistakes before you ever run the script on a server.

![](images/refined_overview.png)

refined DenizenScript is an improved version of the official Denizen extension. It has more suggestions, fixes bugs from the original, and supports DenizenM.

### Installation

- Download and install [VS Code](https://code.visualstudio.com/). Note that this is NOT "Visual Studio", it's a separate lightweight editor. The names are similar, but they're different programs.
- In VS Code, open the extensions tab (`Ctrl+Shift+X`), search for **refined DenizenScript** and click **Install**. You can also use [the extension's marketplace page](https://marketplace.visualstudio.com/items?itemName=humusus.refined-denizenscript).
- Nothing else needs installing, the extension works right away.
- If you already have the official Denizen extension installed, disable it. Both extensions handle the same `.dsc` files and will get in each other's way.

### Turn On DenizenM

Out of the box the extension only knows regular Denizen. If your server runs DenizenM, turn it on, or DenizenM commands and tags will be marked as errors:

1. Open any `.dsc` file and click the gear in the top right corner of the editor <span class="parens">(or `Ctrl+Shift+P` → **Refined DenizenScript: Settings**)</span>.
2. Go to **Meta sources**.
3. Under **Add-ons**, turn on **DenizenM** and **DenizenM-Core**.

![](images/refined_meta_sources.png)

The extension downloads the documentation and restarts by itself. Other add-ons, like denizen-utilities, are turned on here too if your server has them.

### Usage

- Open your server's `plugins/Denizen/scripts/` folder in VS Code <span class="parens">(the folder itself, through **File → Open Folder**, not individual files — that way you see the whole file tree on the left, and the extension sees all of your scripts)</span>.
- The extension is active on any file with the `.dsc` extension <span class="parens">(historically `.yml` was used for scripts, but now you must use `.dsc`)</span>.
- From there, just edit your scripts like any other text file.

### Guide Following

If you're following the guide for the first time, just install the editor and the extension as described above and move on to the next page. The rest of this page describes what the extension can do. You can come back to it later.

### Features

#### Documentation on Hover

Hover your mouse over any command, tag or event to see its description from the meta documentation: the syntax, what the command does, and a link to the full page.

![](images/refined_hover.png)

Hovering works on your own things too. On `<[price]>` the extension shows where that definition was last set. On a script name in `- run` it shows which `definitions:` that script takes.

#### Error Checking

Mistakes are underlined with a squiggly line right in the text, and you can see them all at once in the **Problems** panel <span class="parens">(click the warning counter in the bottom left)</span>. For example, a typo in a tag:

![](images/refined_typo.png)

Some mistakes come with quick fixes: click the lightbulb or press `Ctrl+.`. That way you can, for example, add a missing colon or replace a deprecated tag with the new one.

#### Suggestions as You Type

The extension offers suggestions almost everywhere it can:

- commands, tags, events and mechanisms, each with its description;
- materials, entity types and other values from the game;
- your own definition names inside `<[...]>`, and the flag names your scripts set;
- your script names after `- run`, along with their `def.` arguments;
- keys for `<entry[...]>` — exactly the ones the command with that `save:` provides;
- data actions like `++`, `->:`, `+:` after `- define` and `- flag`.

There are also argument hints: grey text at the end of the line shows what else you can add to the command.

#### Go to Definition

`F12` on a script name opens the file and the spot where that script is written. `F12` on a flag name finds where that flag gets set. Once you have lots of scripts, this saves a lot of time.

#### Colours

Colour tags like `<&a>` and `<&color[#FFB347]>` colour the text after them the way it will look in game. A small swatch appears next to a hex colour, and clicking it opens a colour picker.

Comments come in levels too: `#` is a regular comment, `##` a warning <span class="parens">(yellow)</span>, `###` something important <span class="parens">(red)</span>, `# TODO` a reminder.

#### Math Without a Server

Hover over a calculation tag like `<element[10].mul[3].sub[4]>` and the extension shows the result without running a server.

#### Your Own Settings

The gear in the top right corner of the editor opens the settings page: highlighting colours, documentation sources, which suggestions and checks are on. Every change shows up right away on an example script next to it.

> **In DenizenM:** with the DenizenM documentation turned on, the extension understands DenizenM commands and tags and checks `- async:` blocks. If an async block contains a command or tag that needs the server's main thread, the extension warns you:
>
> ![](images/refined_async.png)
>
> A script with this warning still works: DenizenM moves that line over to the main thread by itself. But the async queue has to wait for it, and usually the whole point of `async` is not to wait. It's better to move that command out of the block.

### Related Technical Docs

- [The refined DenizenScript extension on GitHub](https://github.com/Humususus/refined-denizenScript) — the full list of features and settings

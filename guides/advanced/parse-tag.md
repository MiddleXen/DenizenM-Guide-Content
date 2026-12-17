A Deeper Tag: The Parsed Tag
----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What It Does

Normally Denizen fills in tags where they're written, right in the script line. But sometimes a tag arrives *as text*: from a data script, a flag, or a file. To Denizen that text is just letters, and it doesn't look inside.

The `.parsed` tag says: "take this text and fill in the tags written in it".

```dscript_green
messages:
    type: data
    welcome: Hello, <player.name>!

show_welcome:
    type: task
    script:
    # Shows: Hello, <player.name>!
    - narrate <script[messages].data_key[welcome]>
    # Shows: Hello, Steve!
    - narrate <script[messages].data_key[welcome].parsed>
```

A data script keeps its text exactly as written, and `data_key` hands the line back with `<player.name>` untouched. With `.parsed`, the name is filled in.

Don't confuse `.parsed` with `.parse` and `.parse_tag`. The names look alike, but those two process the entries of a list, and they're covered on [the next page](/guides/advanced/list-filters).

### Most Of The Time You Don't Need It

Before you write `.parsed`, check whether there's a simpler way.

**Text from a data script.** The example above has a ready-made tag, `parsed_key`, that gives you the filled-in value right away:

```dscript_green
- narrate <script[messages].parsed_key[welcome]>
```

**Text that's put together while the script runs.** Use a [procedure](/guides/basics/procedures): tags in it are written as usual, and nothing needs to be parsed twice.

**A tag name from a definition.** Sometimes you want to insert a piece of the tag itself:

```dscript_red
- define stat health
- narrate "Your <[stat]>: <player.<[stat]>>"
```

That doesn't work: tags can go inside the square brackets, but not in the tag's name. Building the tag as text and running it through `.parsed` is technically possible, but a script like that is hard to read, and mistakes in it are hard to find. If there are only a few options, it's better to list them:

```dscript_green
- define stat health
- choose <[stat]>:
    - case health:
        - narrate "Your health: <player.health>"
    - case food:
        - narrate "Your food: <player.food_level>"
```

And if the part that changes is inside the brackets, you don't need any tricks at all: `<player.flag[<[stat]>]>` just works.

### Never Parse What A Player Wrote

```dscript_red
# DON'T DO THIS
bad_echo:
    type: world
    events:
        after player chats:
        - narrate "You said: <context.message.parsed>"
```

This script lets any player type a tag into chat and have the server run it. They could read flags from the server and other players, find out where those players are, or freeze the server with a single heavy tag, like a list of a billion numbers.

The same goes for anything a player could have put their own text into: command arguments, item names, signs, books, and the flags where any of that is stored. The rule is simple: only use `.parsed` on text you wrote yourself.

Without `.parsed` there's nothing to worry about. If a player types `<player.name>` in chat, a plain `<context.message>` shows those letters and fills in nothing.

### When It Makes Sense

That leaves a few cases, and in all of them the text was written by you:

- message templates are kept in a YAML file or a database, so you can change them without touching scripts;
- a server admin sets text with tags through a command of yours that regular players can't use.

Keep in mind that the text is filled in at the moment `.parsed` is reached. The linked player and definitions come from the current queue, so a template can use both `<player.name>` and `<[amount]>`, as long as the queue has a definition by that name.

### Related Technical Docs

- [ElementTag.parsed tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/elementtag.parsed)
- [ScriptTag.parsed_key tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/scripttag.parsed_key)
- [ScriptTag.data_key tag doc](https://denizenm-meta.middlexen.dev/Docs/Tags/scripttag.data_key)

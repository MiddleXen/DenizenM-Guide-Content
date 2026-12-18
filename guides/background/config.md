The Denizen Config (config.yml)
-------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Why Know About The Config At All

Most scripts work perfectly well on the default settings, and a new user can go a long time without ever opening this file. But sooner or later you'll run into it. For example, when you need to:

- change the colors your scripts use in chat;
- allow scripts to read and write files;
- figure out why a `while` loop suddenly stopped on its own;
- figure out why a script can't shut the server down.

All of that is handled in one file. This page covers where it lives, how to apply changes, and which settings are worth knowing. There's no point in listing every line: each one already has a comment in the file itself. This page only covers what actually comes up in practice.

### Where It Lives

The file is at `plugins/Denizen/config.yml` in your server folder. Denizen creates it on first startup if it doesn't exist yet.

It's plain YAML, the same format scripts use, so it's easiest to open it in the same editor you write scripts in. The comments in the file explain what each setting does.

A couple of YAML rules that are easy to break while editing:

- Indent with spaces only. Tabs break the file.
- Nesting is set by indentation. Shift a line to the wrong level and the setting ends up in someone else's section, where Denizen will simply never see it.

### Applying Changes

You don't need to restart the server after editing the file. This command is enough:

```
/denizen reload config
```

You'll get back `Denizen config file reloaded from disk to memory.` To reload everything at once (config, scripts, saved data and notes), use `/denizen reload -a`.

Note that a plain `/ex reload` only reloads scripts, not the config. That's a common source of "I changed the setting and nothing happened". To reload the config through `/ex`, use `/ex reload config`.

A few settings do require a full server restart, such as `Packets.Interception`. The comment above such a setting says so.

#### If Your Config Is From An Older Version

Denizen only writes `config.yml` when the file doesn't exist. If you updated the plugin but kept the old config, new settings *won't appear* in it. They'll still work, with their default values, you just won't see them in the file.

To see the full current config, rename the old file (to `config_old.yml`, for example) and start the server. Denizen will create a fresh one, and you can move your changes over from the old file.

### Debugging: The `Debug` Section

#### `Show`: Best Turned Off On A Live Server

```dscript_blue
Debug:
    Show: false
```

This setting decides whether Denizen debug can appear in the console at all. Debug isn't free: for every command and every tag, Denizen builds and prints a line of text. With a handful of scripts you won't notice. But on a live server with lots of scripts and players, debug can eat a noticeable share of performance. So on a live server it's recommended to turn it off: `Show: false`.

On a test server, keep `Show: true`. There you need debug all the time: without it you can't see what a script is doing or where it breaks.

When something goes wrong on the live server, you don't have to edit the config. The `/denizen debug` command toggles debug on the fly, until the next config reload or restart. Turn it on, reproduce the problem, read the console, turn it off.

Keep two things in mind:

- With `Show: false`, *error messages* don't reach the console either. The error is still there, you just can't see it.
- On startup Denizen prints a warning that debug is disabled and that this is "almost always a mistake". On a live server where you did it on purpose, you can ignore it.

To keep catching errors with debug off, use the `script generates error` event. It fires on every script error regardless of this setting. For example, this writes errors to a separate file:

```dscript_green
error_logger:
    type: world
    debug: false
    events:
        on script generates error:
        - log "<context.script.name.if_null[unknown]> line <context.line.if_null[?]>: <context.message.strip_color>" file:plugins/Denizen/logs/errors.log
```

Then a look at `plugins/Denizen/logs/errors.log` tells you which script failed and on which line, and you can turn on `/denizen debug` to dig in.

If you only want to silence specific scripts that already work, use the `debug: false` key in the script itself. More on that on the [Problem Solving](/guides/first-steps/problem-solving) page.

#### The Rest Of The Debug Settings

- `Ex command debug`: whether `/ex` shows debug by default. Set it to `false` and the `-q` flag flips: `/ex -q` will *show* debug.
- `Ex command help`: whether `/ex` reminds you to check the debug for details.
- `Line length`: the max length of a line of debug output. Shorten it if long lines make your console hard to read.
- `Limit per tick`: how many debug messages can appear in one tick before Denizen starts dropping them. It's a safeguard against debug output itself freezing the server.
- `Container default`: the `debug:` value for scripts that don't set one. Set it to `false` and only scripts with `debug: true` show debug.
- `Prefix`: text put in front of every debug line. Handy for telling Denizen output apart from other plugins.
- `Show loading info`: print in detail which scripts loaded. Useful when you're not sure whether a file was picked up.

### Colors: The `Colors` Section

This is likely the section you'll need first. It defines named colors that scripts use through the `<&[name]>` tag:

```dscript_blue
Colors:
    base: <&2>
    emphasis: <&b>
    error: <red>
    warning: <yellow>
    item: <gold>
    lore: <&7>
    npc: <&a>
    default: <white>
```

You've already seen them in this guide's examples: `<&[base]>` for regular text, `<&[emphasis]>` for highlights, `<&[error]>` for errors. Change a color here and it changes in every script that uses it. That's the reason to use them instead of writing a color straight into `narrate`.

You can add your own colors too. You can combine several codes, and use tags and RGB colors:

```dscript_blue
Colors:
    # ...the standard colors...
    gold_title: <&6><&l>
    accent: <&color[#FF4D6D]>
```

After `/denizen reload config`, `<&[gold_title]>` and `<&[accent]>` work in scripts:

```dscript_green
welcome_message:
    type: world
    events:
        after player joins:
        - narrate "<&[gold_title]>Welcome back!"
        - narrate "<&[base]>Your rank: <&[accent]><player.flag[rank].if_null[Newcomer]>"
```

If you use a name the section doesn't have, Denizen uses the `default` color. There's no error, so a typo in a color name is easy to miss: the text just turns white.

### Security: What Scripts May Do

For a server owner, the most important part of the config is the `Commands` section. Many Denizen commands can harm the server if a script has a bug or came from a stranger, so some of them are off or restricted by default.

| Setting | Default | What it allows |
|---|---|---|
| `Commands.File.Allow read` / `Allow write` | `false` | The `fileread` and `filewrite` commands |
| `Commands.File.Restrict path` | `data/` | The folder under `plugins/Denizen/` that `fileread`/`filewrite` can't leave |
| `Commands.Delete.Allow file deletion` | `true` | Scripts deleting files |
| `Commands.Filecopy.Allow copying files` | `true` | Copying files |
| `Commands.Log.Allow logging` | `true` | The `log` command (writes to a file) |
| `Commands.Yaml.Allow saving outside folder` | `false` | Saving YAML outside the server folder |
| `Commands.Webget.Allow` | `true` | Web requests with `webget` |
| `Commands.WebServer.Allow` | `false` | The built-in web server |
| `Commands.SQL` / `Redis` / `Mongo` `.Allow` | `true` | Database connections |
| `Commands.Restart.Allow server stop` | `false` | Scripts stopping the server |
| `Commands.Restart.Allow server restart` | `true` | Scripts restarting the server |

If a script reports in the console that an action is disabled by the config, this is where to look. Before turning anything on, think about whether you really need it. Especially if the script isn't yours: read it and make sure it does nothing suspicious with files.

#### `Allow restricted actions`

```dscript_blue
Commands:
    Security:
        Allow restricted actions: false
```

Some things Denizen can technically do, but abusing them breaks Mojang's rules. For example, fake tab list entries that look like real players, or an inflated online player count in the server list. A server can be blacklisted for that.

The same code is useful for perfectly honest things too, like neatly organizing the tab list. So these actions aren't removed, just locked behind this setting. Only turn it on if you know why you need it, and never use it to mislead players.

#### `Reflection`

The `Reflection` section gives scripts access to Java internals. The defaults are safe: reading is allowed, writing is off. If someone's script, or its instructions, asks you to enable `Allow set command` or anything similar here, treat that script with great caution.

### Limits Worth Knowing About

#### `while` Stops After 10,000 Loops

```dscript_blue
Commands:
    While:
        Max loops: 10000
```

This is the infinite loop protection mentioned on [the loops page](/guides/basics/loops). When it hits the limit, the `while` just ends and the script carries on, *without any error message*. If a loop cuts off for no visible reason somewhere around step ten thousand, this is why.

You usually don't need to raise it. If a loop genuinely has to run longer, it's almost always better to rewrite it with `repeat`, `foreach`, or the `delta time` event. A value of `0` removes the limit entirely, which isn't a good idea.

#### Other Limits In The `Tags` Section

- `Block tags.Max blocks`: the most blocks that tags like `<CuboidTag.blocks>` or block searches around a location can read. A million by default.
- `Chat history.Max messages`: how many recent messages to keep per player for `<player.chat_history>`. 10 by default.
- `Polygon default inclusive`: whether polygon edges count as inside, WorldEdit style. Off by default.

### Other Sections

These are touched less often, but they're worth knowing about:

- **`Queues.Id parts`**: what queue IDs are made of: the script name, a number, and random words. See [The Queue System](/guides/basics/queues). At least one of `Numeric` and `Words` must stay on, or IDs won't be unique.
- **`Scripts.Support legacy Spigot names`**: whether old names like `GENERIC_MAX_HEALTH` are understood in place of `max_health`. If all your scripts use modern names you can turn it off, but carefully: old names may be stored in flags.
- **`Scripts.World.Events.On player chats.Use asynchronous event`**: don't turn this on without a strong reason.
- **`Saves`**: how long to keep flags of players who left in memory, and how often data is saved. The defaults suit almost everyone.
- **`Packets.Interception`**: packet interception, which some events rely on. There's no reason to turn it off, and changing it needs a full restart.
- **`Triggers`** and **`Traits`**: NPC defaults, such as whether chat and click triggers are on, their cooldown and range. They'll come up in [the NPCs section](/guides/npcs/index). Cooldown and range for a specific script are better set in the script itself with the `trigger` command than here.

### What Only DenizenM Has

> **In DenizenM:** the `Scripts` section has an `Async` block that regular Denizen doesn't. It controls how scripts run off the server's main thread: `~define`, `~definemap`, the `- async:` block and `- ~run ... async`.

```dscript_blue
Scripts:
    Async:
        Allow: true
        Main thread wait timeout: 15s
        Shutdown timeout: 3s
        Main thread task budget ms: 5
        Main thread wait linger us: 500
        Warn at queue count: 128
        Max queue count: 256
```

- `Allow`: the main switch. Set it to `false` and everything async simply runs on the main thread, as in regular Denizen. Scripts keep working, they just gain nothing. Handy for quickly checking whether a problem has anything to do with async.
- `Main thread wait timeout`: how long an async script will wait for the main thread to run a command for it that can't run off the main thread. When time runs out, the script stops with an error. Hitting this limit means the server stood still all that time, so there's almost never a reason to raise it.
- `Shutdown timeout`: how long server shutdown waits for async scripts to finish their current command.
- `Warn at queue count` and `Max queue count`: how many async queues can run at once. At the first number a warning appears in the console; queues past the second run on the main thread instead. It's a safeguard against a script that starts async queues in a loop by mistake. A healthy server never gets near these numbers.
- `Main thread task budget ms` and `Main thread wait linger us`: fine-tuning of how the main thread serves async scripts. The values were picked by measurement. Unless you have a specific reason and a way to check the result, leave them alone.

> **In DenizenM:** also in `Scripts`, there's a `Placeholders` block with the `Async parsing` setting. It matters for servers with PlaceholderAPI: `%denizen_<tag>%` placeholders are parsed on whatever thread asked for them, instead of being refused. If a tag isn't safe to read off the main thread, DenizenM reads it on the main thread and brings the value back, while the plugin that asked for it waits. Turn it off to leave placeholder handling to Depenizen.

> **In DenizenM:** there's no `Paste URL` setting, because the `/denizen submit` command was removed along with it. To ask for help, attach the script file and `logs/latest.log`, as described on the [Problem Solving](/guides/first-steps/problem-solving) page.

### Related Technical Docs

- [The default config in the DenizenM repository](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1/blob/master/plugin/src/main/resources/config.yml): the full file with every comment.
- [Reload command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/reload)

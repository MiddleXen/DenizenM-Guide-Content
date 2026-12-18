How DenizenM Differs From Denizen
---------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### What It Is

DenizenM is a fork: an independent version of Denizen built on the original. The language is the same, and nearly any script for regular Denizen runs here unchanged. The differences are new features, speed, and support for recent Minecraft versions.

### Where It Runs

- Only **Paper** and its forks, such as Purpur. The plugin won't start on Spigot.
- Minecraft **1.21.11** and newer, including 26.x. Older versions aren't supported.

With Citizens, Depenizen and dDiscordBot, DenizenM works just like regular Denizen.

### What's Been Added

- **Async scripts.** Heavy calculations can be moved off the main thread so they don't lag the server. That's [a page of its own](/guides/denizenm/async).
- **New text styling.** Colored shadows, item icons and player heads right in chat, [with examples and pictures](/guides/denizenm/text-effects).
- **Commands and tags** regular Denizen doesn't have: shaders, teleporting without loading chunks on the main thread, biome skies and more. [Overview here](/guides/denizenm/new-features).

### What Behaves Differently

If you're bringing scripts over from regular Denizen, check these spots:

- **The equipment event.** Instead of a players-only event, it's now `on <entity> equips|unequips <item>` for any entity. `on player equips diamond_helmet` still works. The slot is in `<context.slot>`, and the old and new items are in `<context.old_item>` and `<context.new_item>`.
- **`look` and `teleport` for passengers.** The commands only affect the entity you name, not whatever it's riding. To include the vehicle, add the `with_vehicle` argument.
- **Clickable text** works for every player right away. In regular Denizen you have to grant the `denizen.clickable` permission; here it's there by default.
- **`/denizen submit`** is gone. To show someone your debug, send the log file, as described in [Problem Solving](/guides/first-steps/problem-solving).
- **The `.scriptname` tag** is gone from all objects. For items and entities use `.script.name`.

### Documentation

The official documentation doesn't know about DenizenM's features. Use [the DenizenM documentation](https://denizenm-meta.middlexen.dev), which has both the regular commands and the ones the fork adds.

The editor extension from [Script Editor](/guides/first-steps/script-editor) knows about DenizenM too, and doesn't underline the new commands as errors.

### Will A Script Work The Other Way

A script that uses the features in this section won't work on regular Denizen. If you share your scripts, mention that in the description.

> **In DenizenM:** notes like this one, all through the guide, mark places where the fork behaves differently from regular Denizen. Everything else is the same for both.

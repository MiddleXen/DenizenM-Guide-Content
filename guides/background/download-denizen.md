How Do I Download Denizen?
--------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Requirements

This guide is written for DenizenM, a build of Denizen for Paper servers. To use it, you need two things.

The first is a Paper server: Paper itself or a fork of it, like Purpur. A vanilla server, Forge, Fabric, and even Spigot won't work: DenizenM runs on Paper only.

The second is a recent Minecraft version. DenizenM supports Paper `1.21.11`, `26.1.2`, `26.2`, `26.3` and `26.4`. Versions below `1.21.11` are not supported. The list changes with new releases; the current one is always in the project description on [GitHub](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).

The server also needs the right Java version: Java 21 for `1.21.11`, Java 25 for the `26.x` versions. How to install it is covered on the [test server](/guides/first-steps/local-test-server) page.

### Where To Download

All DenizenM builds are published on GitHub, on the releases page:

[Download DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1/releases)

Open the topmost release, it's the newest one. At the bottom, under "Assets", there's a file like `Denizen-1.3.5-b7316M-DEV.jar`. Download it and put it into your server's `plugins` folder. Despite the `DEV` in the name, it's a regular build meant for real use.

Update regularly: new builds fix bugs, and if you ask for help with a script, the first question will be which version you're on. You can check it with `/version Denizen`.

### Add-Ons

Many scripts work with NPCs, which needs the [Citizens](https://ci.citizensnpcs.co/job/Citizens2/) plugin. It's not required, but you can't do the NPC sections without it.

DenizenM also works right away with the [Denizen Utilities](https://modrinth.com/plugin/denizen-utilities) and [Denizen Reflect](https://modrinth.com/plugin/denizen-reflect) add-ons. This guide doesn't need them.

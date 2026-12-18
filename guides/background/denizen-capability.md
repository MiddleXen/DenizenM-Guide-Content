What Can You Do With Denizen?
-----------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### In Short

![](images/throughdenizen.gif)

### What Can An Advanced User Do With Denizen?

**What can you do with Denizen... if you're dedicated? Anything you can set your mind to!**
- A region manager that competes with WorldGuard, written as a Denizen script <span class="parens">(dRegions, outdated by now)</span>.
- A script only about 20 lines long that makes a torch light up the area when held in your hand:

![](images/torchlight.png)

- Before the Sentinel plugin for guard NPCs existed, the same idea was a fully functional Denizen script, dSentry:

![](images/dsentry.png)

- Or whatever other crazy thing you might imagine. Here's a chest GUI of a keypad to type on:

![](images/bankkeypad.gif)

### What Can A Normal User Do With Denizen?

**What can you do with Denizen... if you're a more average user? Still quite a lot!**
- It's very common to write a variety of basic server utilities in a Denizen script, such as a daily auto-restart which amounts to just a few lines of script. In fact, here's exactly such a script:
```dscript_green
daily_autorestart:
    type: world
    debug: false
    events:
        on system time 01:00:
        - announce "<gold>Server restart in ten minutes!"
        - wait 5m
        - announce "<gold>Server restart in five minutes!"
        - wait 2m
        - announce "<gold>Server restart in three minutes!"
        - wait 1m
        - announce "<gold>Server restart in two minutes!"
        - wait 1m
        - announce "<gold>Server restart in one minute!"
        - wait 30s
        - announce "<gold>Server restart in thirty seconds!"
        - wait 30s
        - adjust server restart
```
It's that simple! Most of the space usage is simple copy/pasted messages.
- Writing quests within Denizen is very popular as well (usually NPC-driven, refer to the [What Can Denizen Do With Citizens?](/guides/background/denizen-citizens) page for more info).
- Custom item systems are pretty popular as well. You can write item scripts as simply as this example:
```dscript_green
hero_sword:
    type: item
    debug: false
    material: diamond_sword
    display name: <gold>Hero's Sword!
    lore:
    - Sword granted only to the greatest of heroes.
    enchantments:
    - sharpness:5
```
You can easily just `- give hero_sword` at any time, and use simple world events to give special properties to your items. More on that in [Custom Items](/guides/basics/custom-items).

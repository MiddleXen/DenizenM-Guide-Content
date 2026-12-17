Who's There: Proximity Triggers
-------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### The NPC Notices You

Clicks and chat wait for the player to make the first move. With a `proximity trigger` the NPC speaks first, as soon as you come near:

```dscript_green
merchant_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:proximity state:true radius:8
    interact scripts:
    - merchant_interact

merchant_interact:
    type: interact
    steps:
        1:
            proximity trigger:
                entry:
                    script:
                    - ratelimit <player> 1m
                    - chat "Fresh bread, <player.name>! Only today!"
                exit:
                    script:
                    - chat "Come again!"
```

![](images/merchant_proximity.png)

This trigger is off by default, so the `trigger` line in `on assignment` is required. It's also where you set `radius`, the distance in blocks at which the NPC notices a player. If you leave it out, it's 10.

### The Three Kinds

Inside a `proximity trigger` there's always one or more of these keys:

- `entry`: a player came within the radius;
- `exit`: a player left the radius;
- `move`: a player is nearby. It fires again and again until they leave, even if they stand still.

### `entry` Without The Nagging

Notice the `ratelimit` in the example. Without it the merchant would shout about bread every time someone walked past, which gets old fast on a busy street. `- ratelimit <player> 1m` stops the script if it already ran for the same player less than a minute ago.

### `move`: While A Player Is Near

`move` suits things that should go on the whole time a player is close. For example, a healer slowly restoring health:

```dscript_green
healer_assignment:
    type: assignment
    actions:
        on assignment:
        - trigger name:proximity state:true radius:5
    interact scripts:
    - healer_interact

healer_interact:
    type: interact
    steps:
        1:
            proximity trigger:
                move:
                    script:
                    - ratelimit <player> 2s
                    - if <player.health> < <player.health_max>:
                        - heal 1
                        - playeffect effect:heart at:<player.eye_location> quantity:3 offset:0.5
```

![](images/healer_proximity.png)

The `ratelimit` is needed here too: `move` fires very often, and without a limit the healer would heal the player almost instantly. Keep in mind that when a player walks up, `entry` and `move` fire at nearly the same moment, so don't put a greeting in both.

### Together With Other Triggers

One step can have several triggers. An NPC might call out to a player with `entry` and open a shop on a click. Just enable both in `on assignment` and write them side by side:

```dscript_blue
steps:
    1:
        proximity trigger:
            entry:
                script:
                - (commands here)
        click trigger:
            script:
            - (commands here)
```

### An Interact Script Isn't Required

If you don't need steps, you can do the same right in the assignment script, with the `on enter proximity` and `on exit proximity` actions. The trigger still has to be enabled.

And if you want to notice players at some place in the world rather than near an NPC, you don't need an NPC for it: note an area and use the enter and exit events. How to do that is covered on [the notables page](/guides/advanced/notables).

### Related Technical Docs

- [Proximity triggers language doc](https://denizenm-meta.middlexen.dev/Docs/Languages/proximity%20triggers)
- [Trigger command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/trigger)
- [Ratelimit command doc](https://denizenm-meta.middlexen.dev/Docs/Commands/ratelimit)

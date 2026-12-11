Working With and Building Denizen
---------------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

### Prerequisites

- Some form of git <span class="parens">(for example [GitHub Desktop](https://desktop.github.com/), or your distro's package on Linux)</span>.
- JDK 25.
- [IntelliJ IDEA](https://www.jetbrains.com/idea/). This editor is designed for Java projects and will handle Maven dependencies on its own.

DenizenM is made of two repositories: the [DenizenM-Core](https://github.com/Energobro/DenizenM-Core) core and the [DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1) plugin itself. Build them in this order: core first, then the plugin.

### Building The Core

1. Clone [DenizenM-Core](https://github.com/Energobro/DenizenM-Core).
2. Run `mvn install` in its folder <span class="parens">(or run `install` from the Maven tab in IntelliJ)</span>.

This installs the core into your local Maven repository. The plugin takes the core from there, not from the upstream DenizenCore, so the plugin won't build without this step.

### Server Jars

The plugin has a separate module for each Minecraft version, and each one needs its server jar in your local Maven repository:

- the `v1_21`, `v26_1` and `v26_2` modules need the remapped Spigot jars of those versions, built with [BuildTools](https://www.spigotmc.org/wiki/buildtools/);
- the `v26_3` and `v26_4` modules need the Paper server jars (`io.papermc.paper:paper-server` 26.3 and 26.4), installed into your local Maven repository from the patched Paper server jar.

The details are always in the "Building" section of the [plugin README](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1#building).

### Building The Plugin

1. Clone [DenizenM](https://github.com/Energobro/DenizenM-Tjtoxshpilivili1).
2. Open the folder with IntelliJ.
3. Open the Maven tab, select the root project and run the build <span class="parens">(or run `mvn package` in a console)</span>.

After building, the jar will be in the `target` folder. You can put it straight into your test server's plugins folder. After making changes, just repeat step 3.

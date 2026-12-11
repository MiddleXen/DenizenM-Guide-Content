Denizen's Project Layout
------------------------

```eval_rst
.. contents:: Table of Contents
    :local:
```

**Denizen** is a plugin for Minecraft servers that parses and interprets a scripting language called **DenizenScript**. DenizenM, which this guide is about, is the implementation of Denizen for Paper servers - the jar you've most likely downloaded already.

Any Denizen implementation depends on **DenizenCore**, which is the main set of tools that powers every language feature. It includes all content that isn't implementation-specific, such as basic ElementTag manipulation and data script containers.

Support for other plugins within Denizen scripts is provided by **Depenizen**. It uses the tools provided by both DenizenCore and Denizen to interact with external APIs. This is also the case for **dDiscordBot**, although it focuses on a single API <span class="parens">(that being Discord)</span>.

Unless you're going to be working with core language features, most of your code will be recognizably similar, and you can find numerous examples throughout these projects for each type of contribution.

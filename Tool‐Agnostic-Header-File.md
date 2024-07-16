(It is recommended that you read [Callisto-Hybridized ASM](Callisto‐hybridized-ASM) before this chapter.)

It's often convenient to have easy access to various shared Asar macros, defines and functions from multiple places in your project. Some tools, specifically UberASMTool and PIXI, have acknowledged this need and provided ways to more easily include header files or macro libraries in all resources they insert. 

Callisto now provides a unified and simple way to do this from any resource inserted by any tool as well as patches and modules. In particular, you can define a `callisto_header` file path under the `[resources]` section of the TOML configuration. If this configuration variable exists, the file specified will be `incsrc`'d whenever you use `incsrc "callisto.asm"` anywhere. The file specified can then contain anything you like, though you should probably stick to things that don't need freespace or can leak freespace, namely macros, defines and functions. If you need to insert actual shared SNES code or data, see [Using Modules](Using-Modules) instead.

You can find a commented out `callisto_header` at the bottom of your `resources.toml` file:
```toml
# ...

# Uncomment the following and point it towards a file
# if you want it to be automatically incsrc'd whenever
# you use incsrc "callisto.asm" in any resource
# callisto_header = "resources/shared_code/callisto_header.asm"
```

***

As a practical example, let's say I keep all macros and defines I need to share between tools in a `resources/shared_code` folder. Let's also say I have a file in it called `set_powerup.asm` that contains:

```
!none #= 0
!mushroom #= 1
!feather #= 2
!fire_flower #= 3

macro set_powerup(powerup)
    LDA.b #<powerup>
    STA $19
endmacro
```

I might want to give the player a particular powerup in different situations, maybe in some UberASM code, a block or a sprite. To be able to do that easily, I'd like to make it easy to include `resources/shared_code/set_powerup.asm` in any file, no matter the used tool.

Without doing anything, I can already do the following anywhere:

```
incsrc "callisto.asm  ; incsrc Callisto's defines and macros

%incsrc_file("resources/shared_code/set_powerup.asm")  ; include our set_powerup macro

%set_powerup(!mushroom)  ; make the player big
```

Thanks to Callisto's `incsrc_file` macro that is relative to the project root. However, it's kind of annoying to have to specify `resources/shared_code` as part of the path all of the time, I'd rather just write something like `%include_library("set_powerup.asm")`. To do this, I can use the `callisto_header` variable. 

First, I create a file called `callisto_header.asm` at `resources/shared_code/callisto/callisto_header.asm` (you can name this file anything you'd like and put it anywhere you'd like). I put the following macro in it, which lets me do exactly what I want:

```
macro include_library(path)
    %incsrc_file("resources/shared_code/<path>")
endmacro
```

Then, in my `resources.toml` file, I change

```toml
# Uncomment the following and point it towards a file
# if you want it to be automatically incsrc'd whenever
# you use incsrc "callisto.asm" in any resource
# callisto_header = "resources/shared_code/callisto_header.asm"
```

to 

```toml
# Uncomment the following and point it towards a file
# if you want it to be automatically incsrc'd whenever
# you use incsrc "callisto.asm" in any resource
callisto_header = "resources/shared_code/callisto/callisto_header.asm"
```

and that's it! I can now write the following code in any resource and have easy access to all of my shared code:

```
incsrc "callisto.asm  ; incsrc Callisto's defines and macros

%include_library("set_powerup.asm")  ; include our set_powerup macro

%set_powerup(!mushroom)  ; make the player big
```

Note that you could also `incsrc` other files from inside your header file to automatically import macros and defines you use frequently enough to not want to import them explicitly every time, such as SA-1 defines, for example.
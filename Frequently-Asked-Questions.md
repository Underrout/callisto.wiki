This page gives a brief overview of some common questions about setting up and using Callisto. If your question does not appear here, feel free to reach out in the [Discord server](https://discord.gg/SbRM8mUjdE).

***

> Is Callisto compatible with asar 1.9?

Yes, but by default Callisto still ships with an asar 1.81 DLL next to it. To use 1.9, just grab `asar/v1.9/64-Bit/asar.dll` and place it next to `callisto.exe`. Note that asar 1.9 is still new and may not yet work well in all circumstances, which is why 1.81 will stay the default for Callisto until 1.9 is more stable.

***

> Callisto says `[error] toml::parse_basic_string: the next token is not a valid string` when parsing configuration, what's wrong?

Likely what happened is that you used backslashes (`\`) in a file path instead of forward slashes (`/`). Just replace your backslashes with forward slashes and see if that helps. If you want to use backslashes anyway, you will either need to escape them by doubling them, i.e. use `\\` instead of `\`, or surround your paths with single quotes (`'`) instead of double quotes (`"`) to make them raw strings. (This is a normal part of the [TOML specification](https://toml.io/en/v1.0.0#string).) 

***

> When I use `Save`, it gets stuck, what's wrong?

What likely happened is that the (ex)graphics that were exported from your ROM differed from the ones stored in your project's (ex)graphics folder(s). This should usually not happen unless you:

- keep random files in your (ex)graphics folders, which is not recommended
- forgot to import graphics you edited into the ROM (using `Update` or `Rebuild` instead of importing would also have worked)

When Callisto detects this, it avoids overwriting the external graphics with the ones from the ROM and instead will first prompt you on whether it should overwrite them or not. This can sometimes be hard to see since the `Save` operation is multithreaded and the output can be chaotic. Just scroll up a little and see if you find any prompts, there can be up to two. All you need to do is enter `Y` or `N` as desired and press enter.

***

> Does Callisto support [text-based map16](https://github.com/Underrout/human-readable-map16-cli)?

Yes, in fact the text-based map16 format is bundled into Callisto and you do not need any additional tool to make it work (as long as you configure it to be used when you start your project).

Just use

```toml
[settings]
use_text_map16_format = true
```

and you're good to go.

If you decide you want to use the format later on, you may need to manually convert your binary map16 file to the text format once by using [the original tool](https://github.com/Underrout/human-readable-map16-cli/releases/tag/v0.2.0), but you shouldn't need it afterwards.

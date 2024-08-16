## This is an overview of the folder structure, and what's important for the project. Most files can be ignored.

Root:

`input` This is where the Japanese copies of the game go into, along with being named properly to `Lupin Disc 1 [J]` and `Lupin Disc 2 [J]`

`output` Is where the translated copies of the games go, being named with a [U] for a difference, along with the banner being different.

`src` is where most of the project lives. 

`common` has a few `.asm` files, `Text.asm` has save file translation info, and `System.asm` has more save translation and disc error changes.

`fs` will have `COMMON`, and `sfil.BIN` along with a copy of the `sfil` file. the `.BIN` is where most of the English translation is at. `z` will have a few `.tpl` files, which are English images being translated, along with the `save_banner` file.

`tools` is where most of the compiling happens, however, the important thing is `compile.bat` is the only thing of importance. Running this will give any potential errors while compiling. This will use the `sfil.BIN` file to change out the J text for the E text. 
## To translate the game into another language, here are the basics of it. Keep in mind, that special characters from different languages may not be supported. 

### The main file to edit is the .json

Here is an example from the json.

    `{
      "PositionDec": 294758, <br />
      "PositionHex": "0x00047F66", <br />
      "ByteLengthDec": 37, <br />
      "OriginalText": "　　　　　　　おつりを返さないと。[n]", <br />
      "Replacement": "       return change to the boy.[n]" <br />
     },`

The important thing to note is the `PositionHex`, this is where the iso is going to be edited, then what's important is `OrignalText` and `Replacement`. You need to note that you DO NOT want to go over the original text character length. Each JIS character is 2 characters in length in ASCII. 

Another thing to note is WHERE you type the translation is also important. You'll notice there's intentionally extra space at the start, this will show up on the screen at a certain location, as the game itself moves the location when multiple characters are in the scene. So you'll need to keep in mind how it'll show up on the screen itself. 

If you go over what the original does, the `compile.bat` will stop during the compile time to where the issue is, and will tell you how many characters you are over. If you are under, the compiler will autofill the rest. 

## Editing choices

Located at the bottom of the json, you'll see the choices from the game. They have a bit of a messy layout, but it's still easy to edit.

It'll look very similar to the rest of the changes.

    `{
      "PositionDec": 583446, <br />
      "PositionHex": "0x0008E716", <br />
      "ByteLengthDec": 41, <br />
      "OriginalText": "　銭形警部を止める[n]\u0000　ジッと見ている[n]", <br />
      "Replacement": " Stop Zenigata    [n]\u0000　Do Nothing  [n]" <br />
    },`

The spacing is typically more strict than the rest of the json file, you can write next to the `\u0000`, just keep in mind that spaces still count to where it's shown in the text box. Otherwise, you just add in your translation.

## Doing it with asm

If you need to edit the game with a direct .asm file, you'll have more work to do, for the most part, you won't have to do this, but if you do, here's how. 

    `TextMain($43AC5A50, 10, 0, " There should be enough treasure")`

Here's another example of how it's done. The spot to add these would be in the `JsonFixes.asm` file. 

You'll always start with `TextMain($` by the $ you'll add in the hex location. To check where this is located, 010 is a good editor that's cross-platform. In the hex view, you'll see `33`, which is just a `3`. You want to select the last `33` before a line starts, and you'll use that hex value.

![image](https://github.com/user-attachments/assets/aa43c892-9ef4-4078-b682-de92aae14ea9)

From there you'll need to skip any extra characters after the last one, along with making sure there is a minimum of 1 space after a `33` or it'll crash. 

the next parameter will be the space, in our example, it's 10. This will push the text 10 forward, and the other parameter is either `0` or `1`. A `0` will do nothing, and a `1` will include a `[` character. The game uses an ACII `[` as something for a parameter, (a blank spot) so this will add a JIS one. This is only used for the names of characters, so will mostly be put as a `0`. 

Lastly, you'll add text to the quotation marks, this will be whatever you want it to be. Lastly, you'll close it all with the closing parentheses.
If done right, it'll look like this:

![image](https://github.com/user-attachments/assets/a6db1d58-9d12-4805-a195-8dc83541c5ee)

Another thing to note is that typically after an `[n]` you'll see `.3` this is the null terminator, if you go over it, the game will crash, unlike the json, you CAN NOT be UNDER or OVER, you MUST be exact.

## Not all have been documented fully, but most of the important ones have. Note that for commands, if you don't put the same command after you're done using it, it won't auto-cancel and will continue to the next time. 

## Rendering commands:

[a#] - Unknown. Possible values: T/F. Default: true
[b#] - Unknown. Unused?
[c] - Possibly change to next voice line
[d#] - variable insertion (like %d in C programming language)
[e#] - Unknown. Unused?
[f#] - Unknown (only called once). Possible values: 0, < 0x100,  other
[g#] - Unknown. Possible values: T/F
[h] - Unknown. Unused?
[i] - Unknown. Called by system. Related to [o]
[j#] - Unknown. Possible values: T/F
[k] - Possibly change to next character art
[l#] - Unknown. Unused? Possible values: T/F
[m#] - Unknown. Unused?
[n] - Creates a new line.
[o] - Unknown. Called by system. Related to [i]
[p#] - Changes the text color, the default color is white.
[p0] is white, [p1] is red, [p2] is blue, [p3] is green. If set to any other number, it will blank the text, as though nothing is written in dialogue. Max 0x04.
[q#] - Seems to change if the text is invisible. Possible values: 1, (-1 to 1), other (T/F)
[r] - Possibly clear screen for Dragon God story
[s#] - Slows down how fast the text is drawn to the screen itself. The speed resets after the next line.
[t#] - Unknown. Possible values: 0, < 0x100,  other
[u#] - Unknown. Unused?
[v#] - Unknown. Unused?
[w#] - A wait command, believed to be counted in frames. It delays how fast the next dialogue shows on the next line, not a delay on when you can press A to go to the next line.
[x#] and [y#] - Sets the width and height of a character, the default is 24 we think. Min 0x8, max 0x60.
[z#] - Unknown. Possible values: T/F

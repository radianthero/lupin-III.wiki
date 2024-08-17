## What is a `THP` file? `THP` file is a propriety video format made by Nintendo for the GameCube and reused again for the Wii. 

The following tutorial was made by the user [mashedmonk](https://github.com/mashedmonk) and slightly edited by [radianthero](https://github.com/radianthero)

# How to make thp

## Get the original videos

To get the original thp files, on a J copy of Disc 2, open in gcrebuilder, go to the movie folder, then export last_00.thp and last_01.thp. Another way is through Dolphin, and exporting the file through the properties, but you need gcrebuilder to put it back in or use `compile.bat`

## Convert the videos

Use https://github.com/Lord-Giganticus/THP-Converter to convert the thp to mp4. 

## Burn the subtitles in the videos

These are located in the `disc 2` folder of the project.

### Process

The videos do not have subtitles in game, so we need to burn them in the videos.

Use DaVinci Resolve (Free version is fine). Import the mp4 video and the corresponding SRT subtitle file. There are some lines in last_00 around 1:55 that need to be manually fixed as they overlap (multiple characters speaking at the same time). Putting it in the top left is typically good enough.

### Parameters

You have to make a new mp4 exported at 640 x 352. While you may be able to do it at lower resolutions, this is what the original scene uses. Verify that the video you're rendering out is also in 29.97 fps, and not 60. When you load a new project, Davhinchi will ask you to change the default fps, say yes.

DaVinci Resolve only outputs 48kHz out 44.1hHz, audio will need to be replaced at a later step. But you need to keep it in the output file.

### Common issues

If you have unwanted black borders, in the bottom right, click the gear icon, in Master Settings change the timeline resolution to 640x352, in Image Scaling change the Input Scaling to Scale the entire image to fit, and in the Output Scaling in the same tab, change it again to 640 x 352.

If you have an issue with the mouths of the characters twitching when playing the video ingame, set 1 keyframe per frame. (Typically not needed)

## Reencode back to THP format

### Prerequisites

You will need two specific encoders, as both of them have issues if used alone:

- [avthp](https://github.com/jackoalan/avthp)
- THPConv and dsptool.dll. These can be found from the Wii SDK, but won't be given out here.

And also ffmpeg. While not important, but highly recommended, you can add the `bin` file in ffmpeg to your system's PATH. This will let you do ffmpeg changes at any location.

### Encode video

Encode the second mp4 output by DaVinci Resolve with avthp. You'll need to adjust quality (`-q 79`) to get the best quality, but the files should not exceed the original sizes: last_00 is 784 MB, last_01 is 181 MB. The next steps will also make the final size vary a bit.

From here, you'll make some `.bat` files, or copy/paste it into the cmd.

```batch
REM avthp does not have quiet option, redirect stdin to keep the console clean
avthp.exe -s 640x352 -q 79 "last_00.mp4" "last_00.thp" 1> nul
```

The resulting file will have audio in 48kHz and will have issues ingame. We'll fix it at a later step.

### Extract audio

Extract audio with ffmpeg.

```batch
REM Get the raw audio stream from the original untouched THP
ffmpeg.exe -y -i "last_00.thp" -c:a pcm_s16le "last_00.wav" -loglevel error -stats
```

### Fix the converted THP

The audio in the THP converted with avthp is not suitable for the game. Even if you fed avthp with a file with a 32kHz audio stream, there would be a popping issue.

```batch
REM Fix the audio by redoing the video/audio interleaving with THPConv
REM This operation is lossless	
THPConv.exe -c last_00_from_davinci.thp" -s "last_00.wav" -d "last_00.thp" -o -even
REM Original video is even interlaced
REM Padding with -o is not strictly necessary, disabling might gain some space
```

### Fix the THP header

THPConv outputs THP in version 1.1 instead of 1.0, contrary to avthp.
The game only accepts version 1.0.

You need to change it manually. At offset 4, change `00011000` to `00010000`.

The result in a hex editor:

```
  Offset Bytes                      
         00 01 02 03 04 05 06 07 08
  ------ -------------------------- -----
00000000 54 48 50 00 00 01 00 00 00 THP....
```

## How to test

To quickly test this, import it through gcrebuilder, and go to the end of Disc 1, you can either: save the game when prompted at the end of Disc 1, or at the end of Disc 1, make a save state, once pressing no when asked to save, it'll start to play the thp, and you'll be able to see what you've done!

You could technically ANY video you want, but it'll be at an insanely low resolution, and other programs play things that are a LOT easier to set up, such as <https://github.com/GameCubeHomebrew/homebrew-media-player>

Also, you didn't rip the video wrong, the lip sync is just that bad.

## Notes

For avthp, use the dynamic build from jackoalan Github repository and not the static build shipped with WiiFlowTHP. This second one has supplementary options to not create audio in THP, and to set duration, but those are unnecessary. jackoalan build only accepts video files with audio as input, so that is why you need to keep the audio track even if it is unsuitable as is.
## **Introduction**

Crimson Scripter is a homebrew I made using Lua Player Plus by Rinnegatamante.
It is a Sound Novel script interpreter for the Nintendo 3DS.

## What is a Sound Novel?

A Sound Novel is a type of visual novel. The term is a trademark by Chunsoft and emphasizes the sound aspects as opposed to visual aspects. Sound novels are actually older than visual novels but because of the trademark the term "visual novel" is the one that's stuck in the long term. For older games the distinction between the two is somewhat notable, but for most modern games there's basically no difference between the meaning of the two terms. Source

There are several famous Sound Novels around, like the ones by ryukishi07 (Higurashi no Naku Koro Ni and Umineko No Naku Koro Ni)

TL;DR: You can think of a "book with music and images" if you want a quick definition of Sound Novel. No fancy graphics or choices in the storyline, just a good read with multimedia to enhance the experience.

### TODO List

**High Priority:**
- Fix #SND.
- A better Title Screen with a decent menu.
- 3D Images for Top Screen.

**Low Priority**
- Video support.
- Basic choices linked to a Goto instruction.
- Goto instruction.

## Documentation

Currently available script instructions:
- #bgm <path> - Plays a looped BGM in the OGG format (Use Stereo 44.1kHz audio)
- #stopbgm - Stops the playback. (Not working as intended)
- #bg <path> - Changes the TOP SCREEN image. 400x240 pixels.
- #snd <path> - Plays a sound effect once (WAV format) - Disabled for now.
- #wait <miliseconds> - Wait for the specified time and then auto proceeds to the next event.
- #page - Forces a page break.
- #center <text> - Align text to the center.
- #right <text> - Align text to the right.
- #append <file> [position] - Appent an image to the bottom screen aligned with the text block. Position is optional - and can be set to "right" or "center" (if no position is definided, it will align to the left)
- #cl <path> - Insert a character sprite (PNG) aligned to the left of the TOP SCREEN.
- #cm <path> - Insert a a character sprite (PNG) aligned to the middle of the TOP SCREEN.
- #cr <path> - Insert a character sprite (PNG) aligned to the right of the TOP SCREEN.
- #rl - Removes the left character sprite.
- #rm - Removes the middle character sprite.
- #rr - Removes the right character sprite.
- $ - Marks the end of the script.

**Usage**

A Button - Proceeds to the next line of the script.txt

START Button - Saves the current progress.

SELECT Button - Loads the saved game (Only works at the Title Screen)

HOME Button - Exit to HBL.

## FAQ

**Will Crimson Scripter eventually evolve to Visual Novel scripting?**
Maybe, but it's not a priority.

**Why did you make this? There are other similar projects out there.**
Well, initially I wanted to make a Sound Novel myself for the 3DS. So I started looking at the possibilites that were at my hand and then I found the Lua Player Plus and thought this would be a good opportunity.
I also wanted to have the flexibility to add and remove features at my leisure and to learn something new.

**How does it work?**
Well, you'll be making a script file and you will save it into a file named script.txt in the same folder as the index.lua and Lua Player Plus .3dsx file. The novel will run from that script.txt file and will look for resources in the same directory.

**My files are not being loaded! Why?**
Make sure your filenames do not use spaces. Example: Instead of "A mp3 file.mp3" rename it to "A_mp3_file.mp3"
​
**#snd is not working**
This instruction is temporarily disabled.​

**How do I make a custom icon for my game?**
Download bannertool.zip provided in the download section and edit the images provided along with the .bat file.​

**How do I change the title screen?**
Edit the file titlescreen.lua inside the /sys folder.​

## **Changelog**
_02/22/2016 - 0.3.3 alpha_
- Project uploaded on Github.
- Further improvements to overall system stability and other minor adjustments have been made to enhance the user experience.

_02/22/2016 - 0.3.3 alpha_
-    Several minor bugfixes.


_02/20/2016 - 0.3.2 alpha_
-     Fixed a critical bug while loading saved games (background image would not load). Please update if you had downloaded 0.3a.

_02/20/2016 - 0.3 alpha_
-     New script instruction: #cl
-     New script instruction: #cr
-     New script instruction: #cm
-     New script instruction: #rl
-     New script instruction: #rr
-     New script instruction: #rm
-     New configuration option: Text background image.


_02/20/2016 - 0.2 alpha_
- New script instruction: #page
- New script instruction: #center
- New script instruction: #right
- New script instruction: #append
- Changed BGM sound from WAV to OGG.
-     Temporarily disabled #SND instruction.
-    Default font changed to kaiu.ttf
-   Organized all the code and separated into different files.
-  Default script is now a placeholder file. The previous available demo will be available for download in a separate file.
-  Changed sound service to CSND.
-  More things that I forgot.


_02/16/2016 - 0.1 alpha_
-    This is an alpha release, there will be several bugs and things will probably be weird.
-    First release

# Note! 

This document is already being adapted for the SCI version of this game. Some things noted here may no longer apply to Apollo.

# Help the game doesn't do what it's supposed to do, what now?

First of all, read below the questions below and see if your issue has already been answered. If you really have a bug, write me about it in the "Issues" tab (look above). 

# How to run the game on ChromeBook/ChromeBox?
Short Answer: You can't! Not now, not ever! NEVER!
Long Answer: ChromeBooks are not meant for this purpose. Accept that! Even if you'd manage to port the source code to other systems or get the game running in WASM, the hardware of a ChromeBook/Box is simply not made for that.

Now for Linux the game comes as an AppImage by default, and I am planning to make FlatPaks in the future as well. You can try to get it to work if you dare, but expect the game running terribly slow and quickly running out of memory. If it in fact runs at all.

# Will this game be playable on Mac?
For Mac? Fat chance! This is because I do not own an active Mac anymore (the one I still have here is too old to use for that purpose), so I cannot test things out, and that makes it impossible for me to do. If some active Mac users wanna help me on this, well, then we're talking.
But let's be frank. Everything that made Mac great died with Steve Jobs. (Perhaps somebody needs to "Make Mac Great Again").

# Does the game work on ReactOS?
It should. At least the Windows version of the game should. However, I cannot give official support for this. I don't have a working ReactOS system at my disposal at the moment, so I have no way to test this.


# Will the game also be ported to WASM?
If I could I would... This could make the game playable on any device, although, keep in mind, when your hardware is not up to par (particularly when you try to use the WASM version on mobile devices or ChromeBooks/Boxes this will certainly be the case), the game may run terribly slow.. if it runs at all. WASM can never be as fast real assembly after all (due to it running inside a browser) and especially not on slower devices. For the time being WASM is not really interesting.

# When I load a savegame I get the message the savegame file is corrupted. What does that mean?
That the data inside that file was not correctly parsed and processed, in most cases because the data inside that file is... corrupted.
Any file stored on a computer can get corrupted. That means that the data is not the way it should be, or like how it should have been written. There are tons of reasons why that could happen. If you are more of a whizkid, you may wanna look through the console output as the reason why this happens is written there. In most cases though you can kiss the data inside that file goodbye. If you want to prevent is, just save on multiple slots, that makes the chance this happens less likely, or rather, if it happens that you have a kind of backup.
If you really think the corrupted savegame files are the result of a bug (I will need the console logs to find out what happened if you do), you can report it in the issue tracker.

# Linux reports the game is not responding while loading certain maps
Linux is (at least Zorin OS is) very quick to come up with that report. Much quicker than Windows and Mac that is. It can happens when the Kthura data inside a map is rather big and in a few maps that's the case. As Kthura is not able to process any events during its loading the OS may pop up that message. It's nothing dangerous and can in most cases simply be ignored. If it really takes more than 10 minutes or so, then it may indeed be possible the game simply froze on that point, but before you report that, it could be good to figure out whether the blame lies on the game itself, your specific copy or your system. 

# I don't want my savegames in my home directory. Can't I store them somewhere else?
Certainly. You can simply change the global config of Scyndi's Creative Interpreter. Please note, it's a GLOBAL file and it affects ALL games written with Scyndi's Creative Interpreter, even when those games are written by somebody else (hey, who know who likes my interpreter).

On Unix based systems such as Linux and Mac you simply need to take a look at the file "~/.Tricky__ApplicationSupport/ScyndiCreativeInterpreter/GlobalConfig.ini". On Windows ~ should be substituted by "C:\users\\\<your name>"
If the file doesn't exist, then just create it yourself.
Add the next two lines at the end of this file:
~~~ini
[RUNTIME]
HOME=<directory where I want the savegames (and other game specific configuration data)>
~~~

Note about sandboxed versions of the game, such as FlatPak. It might be possible the game does not have permission to write to other directories but your home directory. FlatPak does allow to expand these permissions. Make sure the permissions are in order or the game may not write any data at all when saving or even crash. (I don't have any working FlatPak builds at the moment of writing, so this section is subject to change).

# Why do I get that Grim Reaper on my screen?
If that happens you got an error. Very likely you triggered it due to a bug. Go to my issue tracker and tell me exactly what happened. Most notably what you were trying to do when it happened. I need to replicate this error in order to find the problem and think about how to fix it.

# Why don't my older savegames load?
Because SCI is not compatible with Apollo. I did consider a conversion tool, but the technical specifications make this too complicated to do properly. My apologies for the inconvenience. 

# Does the Windows version work in Wine?
Since there's an AppImage for Linux already I don't see any reason why you should do this, but yes, the Windows version does work in wine. I tested it myself.


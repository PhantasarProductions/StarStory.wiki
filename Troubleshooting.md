# Note! 

This document is already being adapted for the SCI version of this game. Some things noted here may no longer apply to Apollo.

# Help the game doesn't do what it's supposed to do, what now?

First of all, read below the questions below and see if your issue has already been answered. If you really have a bug, write me about it in the "Issues" tab (look above). 

# How to run the game on ChromeBook/ChromeBox?
Short Answer: You can't! Not now, not ever! NEVER!
Long Answer: ChromeBooks are not meant for this purpose. Accept that! Even if you'd manage to port the source code to other systems or get the game running in WASM, the hardware of a ChromeBook/Box is simply not made for that.

# Will this game be playable on Mac and Linux?
For Mac? Fat chance! This is because I do not own an active Mac anymore (the one I still have here is too old to use for that purpose), so I cannot test things out, and that makes it impossible for me to do. If some active Mac users wanna help me on this, well, then we're talking.

For Linux, there's good news. It's now my primary system now. So the SCI version will primarily be for Linux and the Windows version can be deemed a "port". Please note that Microsoft is going down a road where I (nor any other person with a BRAIN for that matter) can follow when it comes to Windows 11, and due to this, things are a bit uncertain. As long as things don't go ballistic (like it already is on Mac) I hope I can keep supporting Windows as an official platform for the game.

# Will the game also be ported to WASM?
If I could I would... This could make the game playable on any device, although, keep in mind, when your hardware is not up to par (particularly when you try to use the WASM version on mobile devices or ChromeBooks/Boxes this will certainly be the case), the game may run terribly slow.. if it runs at all. WASM can never be as fast real assembly after all (due to it running inside a browser) and especially not on slower devices.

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

Note about sandboxed versions of the game, such as FlatPak. It might be possible the game does not have permission to write to other directories but your home directory. FlatPak does allow to expand these permissions. Make sure the permissions are in order or the game may not write any data at all when saving or even crash.
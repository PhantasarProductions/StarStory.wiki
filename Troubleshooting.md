# Help the game doesn't do what it's supposed to do, what now?

First of all, read below the questions below and see if your issue has already been answered. If you really have a bug, write me about it in the "Issues" tab (look above). 

# How to run the game on ChromeBook/ChromeBox?
Short Answer: You can't! Not now, not ever! NEVER!
Long Answer: ChromeBooks are not meant for this purpose. Accept that! Even if you'd manage to port the source code to other systems or get the game running in WASM, the hardware of a ChromeBook/Box is simply not made for that.

# Will this game be playable on Mac and Linux?
For Mac? Fat chance! This is because I do not own an active Mac anymore (the one I still have here is too old to use for that purpose), so I cannot test things out, and that makes it impossible for me to do. If some active Mac users wanna help me on this, well, then we're talking.

For Linux chances are bigger, but no promises. Nearly everything that is deemed "the only way to go" on Linux, is banned by Microsoft on Windows, and that makes my code harder to port, since Windows is my primary system. Now a friend of mine is a Linux junkie and he knows how C/C++ and assemblers work, and he did already say to me, he's willing to help me port the game to Linux. The engine is written in C++, and for the scripts it won't matter... As long as the engine works, so will the scripts. 

# Will the game also be ported to WASM?
If I could I would... This could make the game playable on any device, although, keep in mind, when your hardware is not up to par (particularly when you try to use the WASM version on mobile devices or ChromeBooks/Boxes this will certainly be the case), the game may run terribly slow.. if it runs at all. WASM can never be as fast real assembly after all and especially not on slower devices.

# When I load a savegame I get the message the savegame file is corrupted. What does that mean?
That the date inside that file was not correctly parsed and processed, in most cases because the date inside that file is... corrupted.
Any file stored on a computer can get corrupted. That means that the data is not the way it should be, or like how it should have been written. There are tons of reasons why that could happen. If you are more of a whizkid, you may wanna look through the console output as the reason why this happens is written there. In most cases though you can kiss the data inside that file goodbye. If you want to prevent is, just save on multiple slots, that makes the chance this happens less likely.
If you really think the corrupted savegame files are the result of a bug (I will need the console logs to find out what happened if you do), you can report it in the issue tracker.
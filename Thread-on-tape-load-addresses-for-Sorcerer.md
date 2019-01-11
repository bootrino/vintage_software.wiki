http://www.vcfed.org/forum/showthread.php?63069-Saving-Sorcerer-Software-to-a-File

Vintage Computer Forum - Powered by vBulletin
Saving Sorcerer Software to a File
Printable View

Show 40 post(s) from this thread on one page
Page 1 of 212NextLastLast
April 7th, 2018, 10:25 AMtempest
Saving Sorcerer Software to a File
This is going to be a continuation of the previous thread I made since it changed subjects. Basically what I'm trying to do is load a 300 baud wav file on my Sorcerer and then save it out as a 1200 baud wav file to a computer. See this thread for more details (http://www.vcfed.org/forum/showthrea...Recorder/page3)

I've actually gotten a file to save and load again now. My only problem is that the addresses seem off. When I load (LO) a file (like Air Traffic Controller) is says something like this:

FOUND AIRTR 0AF0 0000 0000

Through trial and error I've determined (I think) that this means <File Name> <End Address> <Start Address> <Go (execute) Address>

So far so good. So when it comes time to save the file, I switch back to 1200 baud (SE T=0) then issue this command

SA AIRTR 0000 0AF0

Since the Go Address is 0000 I don't have have to set it, otherwise I'd issue the SE X=<go address> command first

It seems to save at 1200 baud and all seems good. However when I try to load it again I get this:

FOUND AIRTR 0AF1 0000 0000

Notice how the end address is now off by 1? I'm not sure if that really makes a difference since it's the END address and not the START, but it's worrisome (game seems to work). More troubling is that when I tried this with another file I got a similar result

FOUND ARROW 1800 0100 0100

Which turned into

FOUND ARROW 1701 0100 0100

Now the end address is off by 0100 which is a problem (the game crashes). The offset seems to be the amount of the Go Address. Do I have to offset the End Address by the Go Address or something?
April 7th, 2018, 01:28 PMtempest
I got it working. I was correct in thinking you have to account for the starting address offset. However I've run into some programs such as Chess that have weird addresses:

CHESS 1A01 4000 4040

None of that makes sense. The starting address is after the end address. Any idea on that one?
April 7th, 2018, 10:10 PMtezza
Quote:
Originally Posted by tempest  View Post
I got it working. I was correct in thinking you have to account for the starting address offset. However I've run into some programs such as Chess that have weird addresses:

CHESS 1A01 4000 4040

None of that makes sense. The starting address is after the end address. Any idea on that one?
The values are not what you think. From memory, two commands are needed to Save. 

First there is the command 
SE X=<auto exec address> (in other words, set the GO address)
Then
SA <name> <start address> <end address>

I'm only going from memory and it's been a while. Check out the technical manual which discusses these commands (starting at page 11)

https://www.dropbox.com/s/1l492yglwi...anual.pdf?dl=0

Tez
April 8th, 2018, 05:25 AMtempest
I got the saving working for all the tapes. Chess is the only one that isn’t working due to the addresses being weird like I said. I’ll post the 1200 baud versions tonight once I finish. I haven’t started the basic games yet.
April 8th, 2018, 11:53 AMtempest
I found another one I couldn't get to work. The wav file is too weak or something. It's called Military Encounter. Can anyone else get it working?

http://www.atariprotos.com/temp/me.zip

Also weirdness with the other chess program Sargon:

SARGO 1C00 4000 4CFD

I'm not sure how to save this one.
April 8th, 2018, 01:32 PMtempest
Ok I got the two chess programs working. I had to add the two addresses and subtract one to get the end point. So 4000 + 1C00 - 1 = 5BFF. Weird.
April 8th, 2018, 02:49 PMtempest
Here are the files I did so far. I tried them and they all worked on the first or second try (except for Voodoo Castle, that one took a few tries). Let me know what you think.

http://www.atariprotos.com/temp/Sorcerer1200.zip
April 8th, 2018, 03:45 PMtezza
Quote:
Originally Posted by tempest  View Post
Here are the files I did so far. I tried them and they all worked on the first or second try (except for Voodoo Castle, that one took a few tries). Let me know what you think.

http://www.atariprotos.com/temp/Sorcerer1200.zip
I can't test these myself, as my machine is packed away for now. Hopefully someone else can.

Tez
April 19th, 2018, 05:51 PMtempest
I've gotten everything to work with my CD player except the three Scott Adams adventure games. I have no idea why those won't work, but they seem to crap out around the 1 minute mark for some reason.

I also can't get the BASIC games to save at 1200 Baud. When I do the addresses are off and I can't fix that in BASIC. For example Super Star Trek should have an end address of 5D7C but when I save it at 1200 baud it's 5D7D and it won't load right. I'm at my wits end with this. I'd just stick with 300 baud but 15 minutes to load a basic Star Trek game is pushing the bounds of my patience.
April 19th, 2018, 11:41 PMjltursan
I'm afraid that my experiences are similar. I've never found 1200 bauds a reliable speed and most of my time in front of my Sorcerer is wasted while it loads at 300 bauds. Reading what you've found makes me think, maybe there's a bug in monitor routines?, mine is not the original one, is an evolved version most probably coming from CompuData years; but shows the same behaviour.

As Tezza says, I don't have right now my Sorcerer setup ready to work; but soon I'm going to make some space for it.

My main objective is to get rid of the tape interface, there're a lot of new devices ready to work with SD cards (UniversalIDE, arduino projects, etc.). I need one for the Sorcerer right now! :-)
April 20th, 2018, 02:55 AMJonB
You can have a uIDE if you want, but I think we might struggle to fit the shim under the cartridge slot.

Would love to see the Sorcerer booting to CP/M using one of these. I can help with the driver... as I have written CP/M 2.2 drivers for it already. Not sure how you'd modify the monitor to emulate tape loading from it, though. You'd have to make it aware of the filesystem (which I'd hope was CP/M based).

http://www.cpcwiki.eu/index.php/UIDE...Z-80_computers
April 20th, 2018, 08:12 AMtempest
Quote:
Originally Posted by jltursan  View Post
I'm afraid that my experiences are similar. I've never found 1200 bauds a reliable speed and most of my time in front of my Sorcerer is wasted while it loads at 300 bauds. Reading what you've found makes me think, maybe there's a bug in monitor routines?, mine is not the original one, is an evolved version most probably coming from CompuData years; but shows the same behaviour.
Could be. I have a Sorcerer II with the updated monitor (1.1). The loading at 1200 seems ok-ish except for large games like the Scott Adams adventures. The rest I can seem to load reliable 80-90% of the time. 


Quote:
Originally Posted by jltursan  View Post
My main objective is to get rid of the tape interface, there're a lot of new devices ready to work with SD cards (UniversalIDE, arduino projects, etc.). I need one for the Sorcerer right now! :-)
That would be nice. Tapes are unreliable and slow. Even my CD method isn't fool proof (but quicker to restart since you don't have to rewind the tape). 

BTW when you get your Sorcerer out, try and get this file to work. It's a game called Military Encounter (http://www.atariprotos.com/temp/me.zip)


Quote:
Originally Posted by JonB  View Post
You can have a uIDE if you want, but I think we might struggle to fit the shim under the cartridge slot.

Would love to see the Sorcerer booting to CP/M using one of these. I can help with the driver... as I have written CP/M 2.2 drivers for it already. Not sure how you'd modify the monitor to emulate tape loading from it, though. You'd have to make it aware of the filesystem (which I'd hope was CP/M based).
Now that would be nice. I've wanted to run CP/M on my sorcerer but expansion interfaces are rare and expensive. Of course I'd just settle for reliable tape loading. :)

I wonder if you could use the disk drives from the expansion to load assembly games or if they're only usable under CP/M?
April 21st, 2018, 07:50 AMtempest
I've kind of resigned myself to loading the BASIC games at 300 baud since they're only 3-4 min, but if anyone can convert Kadath and Super Star Trek to 1200 I'd appreciate it. Kadath takes a half hour to load and Star Trek is 15 minutes!

Interestingly, even at 300 baud I can't get that Kadath game to load. Has anyone gotten it to load a real sorcerer?
April 23rd, 2018, 06:55 AMdutchacorn
1 Attachment(s)
Quote:
Originally Posted by tempest  View Post
I've kind of resigned myself to loading the BASIC games at 300 baud since they're only 3-4 min, but if anyone can convert Kadath and Super Star Trek to 1200 I'd appreciate it. Kadath takes a half hour to load and Star Trek is 15 minutes!

Interestingly, even at 300 baud I can't get that Kadath game to load. Has anyone gotten it to load a real sorcerer?
The 1200 baud version is the MAME-version, will not load on a real Sorcerer. I believe the 300 baud version is faulty. So I used MAME to create a new 300 baud version from the 1200 baud file. You can download it (temporarily) from my dropbox account. I tested it on my Sorcerer...

Attachment 45172
April 23rd, 2018, 11:34 PMjltursan
Quote:
Would love to see the Sorcerer booting to CP/M using one of these. I can help with the driver... as I have written CP/M 2.2 drivers for it already. Not sure how you'd modify the monitor to emulate tape loading from it, though. You'd have to make it aware of the filesystem (which I'd hope was CP/M based).
You're right, the Z80 is located right under the cart slot. Maybe using the shim cards?, how tall is the shim with the Z80 fitted in?, I'll take some measures ASAP.

I've no experiences with CP/M and Sorcerer, as Tempest says they're rare and expensive. Of course I can rely on Mame; but it's not the same. 
I'll try to find some info about the Sorcere's CP/M disks geometry.
April 24th, 2018, 07:11 AMdutchacorn
Quote:
Originally Posted by tempest  View Post
Ok I got the two chess programs working. I had to add the two addresses and subtract one to get the end point. So 4000 + 1C00 - 1 = 5BFF. Weird.
It makes sense once you know what the numbers stand for.

If you load a file you see the following information:
[FILE_NAME] <file length> <file load address> <execution address>

The execution address is usually the same as the location the file is loaded, but not always. For BASIC files it is often (always?) 0000 because it does not get executed but interpreted by BASIC. The execution address is the address that is used if you use the LOG command instead of the LO command. It is also the address you need to GO to manually to run the program after loading with the LO command.


By default the file is loaded starting from the location of <file load address>, but you can override this if you wish:
LO [FILE_NAME] <1/2> <alternate load address>

The <1/2> specifies the tape player, of which you can have 2 defined. This is 1 by default.


If you save a file, you are saving a part of the memory. The command is:
SA [FILE_NAME] <start address> <end address>

As mentioned earlier, the execution address cannot be passed with the SA command but has to be set separately in the monitor with the
SE X=<execution address>
command


The <start address> is usually the <file load address> you saw while loading the file, but the <end address> needs to be calculated and is the <start address> + <file length> -1. Why "-1"? Because if you would
SA TESTFILE 0000 0000
it would still save 1 byte; the one located in memory location 0000.

If it would be, say, 4 bytes, the data would be in locations 0000, 0001, 0002 and 0003. So the end address is 3, not 4.
April 24th, 2018, 04:09 PMtempest
The Sorcerer CP/M disks have been dumped, I have images of them if you need them.
April 25th, 2018, 02:14 AMdutchacorn
Quote:
Originally Posted by jltursan  View Post
I've no experiences with CP/M and Sorcerer, as Tempest says they're rare and expensive. Of course I can rely on Mame; but it's not the same. 
I'll try to find some info about the Sorcere's CP/M disks geometry.
Is there such a thing? The Sorcerer uses an S-100 bus to access the S-100 FD controller. Depending on the controller and the type of disk drive you are using (48, 96 or 100 tpi) the disk geometry will be different?

The FDC installed in my S-100 expansion is a Vista FDC and, with the single sided 40T drives gives 40/1/10/512 = 200KB. The documentation I have for it does not even mention an Exidy Sorcerer...

About the rare configuration with the drives integrated in the monitor; I have seen a few of them on offer for months in the Netherlands, but untested and collection only. There are no takers because of [1] the price, [2] the size [3] the uncertain state [4] the number of units in the batch (6!, but only a few with drives) and [5] the number of active Exidy Sorcerer users in the Netherlands. For me buying them would mean I would have to clear out some serious floor space and it would put my marriage at risk :roll:

I could facilitate getting some available but I would have to be reasonably sure that there are takers that would be prepared to pay, say, €200 for a working monitor unit with drives + shipping. Given the size, weight, and fragility shipping is a separate challenge...
April 25th, 2018, 09:02 PMtempest
I might be willing to pay that much, but how heavy are they? If shipping to the US is going to be another 200 euros then I’m out.

Dumb question: with disk drives attached to the Sorcerer, can you load assembly programs from disk, or are the disk drives for CP/M only?
April 25th, 2018, 09:06 PMtempest
Quote:
Originally Posted by dutchacorn  View Post
The 1200 baud version is the MAME-version, will not load on a real Sorcerer. I believe the 300 baud version is faulty. So I used MAME to create a new 300 baud version from the 1200 baud file. You can download it (temporarily) from my dropbox account. I tested it on my Sorcerer...

Attachment 45172
Any chance you can also look at that military encounter file and see if you can get that one working?
April 25th, 2018, 11:46 PMJonB
Quote:
Originally Posted by tempest  View Post
Now that would be nice. I've wanted to run CP/M on my sorcerer but expansion interfaces are rare and expensive. Of course I'd just settle for reliable tape loading. :)

I wonder if you could use the disk drives from the expansion to load assembly games or if they're only usable under CP/M?
Yes. It is very easy to load and save chunks of memory from/to an IDE device (disk drive, flash card or DOM) in machine code via uIDE.

However... your IDE device needs to be partitioned and formatted if you expect to use it for CP/M as well. The main problem here is the provisioning of some sort of file system for the machine code games you want on the drive (if you want to load from the monitor) and of course, the monitor itself needs to be changed to load them from IDE, and you need some CP/M boot code too.. The way I'd do it would be to setup the CP/M file system at the start of the disk, and get it to ignore ("reserve", in effect) some space at the end of the disk for the games you want to load from the monitor. You do this by configuring the CP/M DPB.

When I say "start" and "end" I am referring to the first sector on track 0 and the last sector on the last track respectively. (As the CP/M drivers use LBA, I'm used to seeing the IDE device as a contiguous array of sectors rather than addressing via head, track, sector semantics.)

One more approach occurred to me - you could load the games as images from CP/M if you wanted to, providing you knew the load address and start point. Benefit here is you can copy them to the IDE device from a PC using cpmtools (especially if you adopt the format used in my driver). But you'd have to create the image files yourself from the tape files.

One more caveat. The current driver is for CP/M 2.2. Is there a 2.2 CP/M for the Sorcerer? Mine is CP/M 1.1 (according to the disk label).
April 26th, 2018, 01:21 AMdutchacorn
Quote:
Originally Posted by tempest  View Post
Any chance you can also look at that military encounter file and see if you can get that one working?
I've tried and failed. It seems to be a "real" Sorcerer-generated 1200 baud version, but the WAV does not look good. Is this the only version you have?
April 26th, 2018, 01:24 AMdutchacorn
Quote:
Originally Posted by JonB  View Post
...

One more caveat. The current driver is for CP/M 2.2. Is there a 2.2 CP/M for the Sorcerer? Mine is CP/M 1.1 (according to the disk label).
Mine is 2.2 but it needs 54K of memory.
April 26th, 2018, 03:47 AMdutchacorn
Quote:
Originally Posted by tempest  View Post
I might be willing to pay that much, but how heavy are they? If shipping to the US is going to be another 200 euros then I’m out.

Dumb question: with disk drives attached to the Sorcerer, can you load assembly programs from disk, or are the disk drives for CP/M only?
I just checked, assuming they are between 10 and 20 kilos the shipping would be €110 to the US (or anywhere else outside Europe).

I have a few games on disk, but I have not yet looked into transferring programs from tape to disk. There may be a memory space issue for some programs because of the CP/M overhead...
April 26th, 2018, 06:30 AMtempest
Quote:
Originally Posted by dutchacorn  View Post
I've tried and failed. It seems to be a "real" Sorcerer-generated 1200 baud version, but the WAV does not look good. Is this the only version you have?
Yes unfortunately. I don't even remember where I got it from. Someone in Europe who had a bunch of programs on his page that I hadn't seen before. I never could find it again.

Quote:
Originally Posted by dutchacorn  View Post
Mine is 2.2 but it needs 54K of memory.
Is it possible to go above 48K on a Sorcerer? Maybe with S-100 cards?


Quote:
Originally Posted by dutchacorn  View Post
I have a few games on disk, but I have not yet looked into transferring programs from tape to disk. There may be a memory space issue for some programs because of the CP/M overhead...
If the disk unit can only do CP/M related programs then it's less useful to me. Still neat, but not as useful.

So the monitor/disk drive unit doesn't have any expansion slots in it right? Also I assume it would have a Euro style power plug, do I just need a simple adapter to make it work in the US?
April 26th, 2018, 01:55 PMdutchacorn
Quote:
Originally Posted by tempest  View Post
Is it possible to go above 48K on a Sorcerer? Maybe with S-100 cards?
Several options, for what I've read. My Sorcerer has a RAM pack that gives 8K in the ROM pac address range.

BTW: I also found a disk with CP/M 2.2 working on 48K.


Quote:
Originally Posted by tempest  View Post
If the disk unit can only do CP/M related programs then it's less useful to me. Still neat, but not as useful.

So the monitor/disk drive unit doesn't have any expansion slots in it right? Also I assume it would have a Euro style power plug, do I just need a simple adapter to make it work in the US?
CP/M is a file system, should be able to handle all kinds of files. I'll have to dive in deeper to see if I can transfer from tape to disk, but I did find some games that seem to originate from tape (i.e. CHOMP). 

About the plug, that should not be a problem, but I don't know about the 250-110V conversion...
April 26th, 2018, 03:31 PMtempest
Let me know what you find out. Being able to load tape games from disk would be very useful, while cp/m would be fun to play with. I was able to store tape games on disk on my SV-328 when I got my disk drive for it, but it had a disk basic. Does a disk version of Sorcerer Basic exist? Of course the best games run out of the monitor on assembly.
April 27th, 2018, 02:19 AMjltursan
Quote:
Originally Posted by tempest  View Post
Let me know what you find out. Being able to load tape games from disk would be very useful, while cp/m would be fun to play with. I was able to store tape games on disk on my SV-328 when I got my disk drive for it, but it had a disk basic. Does a disk version of Sorcerer Basic exist? Of course the best games run out of the monitor on assembly.
clausb posted a lot of info about his machine in this thread

He has modded the machine for an internal 56K RAM grand total. Having the ROM area as RAM, one can load Sorcerer BASIC into this area and execute it without problems. Next comes patching the loading routines to whatever new scheme.
April 27th, 2018, 05:12 AMtempest
Intesting. Of course I’d need that extra ram, but if I can make a RAM Pac then that wouldn’t be an issue.

Do programs have to be modified to run from disk or do they not care where they’re loaded from? How do you access the disk drive from the monitor anyway?
April 30th, 2018, 06:16 AMjltursan
The programs doesn't need to be modified (although they use tape routines and you want to convert them); but the monitor, as JonB pointed out, needs to be heavily modified to make use of the new IDE routines. If Sorcerer BASIC is omitted and given the monitor's simplicity, maybe adding a "directory listing" and "load from disk" new routines would be enough to deal with IDE devices...

@JonB: How can I buy one of your uIDE-8 boards? (I suppose that the 8 bits version is the right choice?. Btw, I need to check it; but I believe that the Sorcerer has all the needed signals in the expansion port
April 30th, 2018, 11:11 AMtempest
I was talking about the disk drives on the expansion box or monitor/drive combo, not the IDE device.
April 30th, 2018, 01:50 PMdutchacorn
Quote:
Originally Posted by tempest  View Post
Intesting. Of course I’d need that extra ram, but if I can make a RAM Pac then that wouldn’t be an issue.

Do programs have to be modified to run from disk or do they not care where they’re loaded from? How do you access the disk drive from the monitor anyway?
Generally I'd say programs do not need to be modified to run from disk. But BASIC programs may need attention, especially if you want to use the 8K in the ROM pac area (because BASIC would need to be there).

The disk drive is accessed by jumping to a starting address for the FDC from the monitor (using the GO command). The address differs between the different floppy interface solutions. Some modified versions of the monitor let you use a CTRL code to jump to that address to save you from typing it every time you want to use CP/M.
April 30th, 2018, 09:27 PMtempest
Thats an interesting question, how many versions of the monitor exist? I have the most recent version from Exidy (1.1) but I didn't know other versions existed.
May 1st, 2018, 05:09 AMJonB
Quote:
Originally Posted by jltursan  View Post
The programs doesn't need to be modified (although they use tape routines and you want to convert them); but the monitor, as JonB pointed out, needs to be heavily modified to make use of the new IDE routines. If Sorcerer BASIC is omitted and given the monitor's simplicity, maybe adding a "directory listing" and "load from disk" new routines would be enough to deal with IDE devices...

@JonB: How can I buy one of your uIDE-8 boards? (I suppose that the 8 bits version is the right choice?. Btw, I need to check it; but I believe that the Sorcerer has all the needed signals in the expansion port
Please read the page I put on the CPCWiki forum: http://www.cpcwiki.eu/index.php/UIDE...Z-80_computers

There's a lot of material on that page that talks about the Amstrad PCW, but much of it is pertinent to getting the thing running on a Sorcerer. At the moment I only have the "red" uIDE-8 cards left, but I can assemble one for you. Also have blue uIDE-16 cards and Z80 shims.

As to using the expansion port, yes you should have all the required signals, but it is much easier / cheaper / neater to use a Z80 shim card if it fits under the ROM slot casing. uIDE-8 requires D0-D7, A0-A7, /RST, /M1, /IORQ, /RD and /WR lines as well as Vcc (+5V) and GND.

To choose between uIDE-8 and uIDE-16 we need to know if the Sorcerer uses 16-bit I/O addressing. It's unlikely - as far as I know only the Amstrad CPC machines do this. The -8 and -16 nomenclature refers to the I/O address range rather than the IDE mode - both cards operate the IDE device in 8-bit mode, so use of a DOM or compatible CF card is recommended as the mass storage device. You can opt for a uIDE-16 and run it in 8-bit addressing mode with a couple of fixes to the board, which are described on the page.

Secondly, about the monitor. You are much better off getting it to boot into CP/M, then loading games from there. Do not concern yourself with memory constraints under CP/M - you can easily write a program that loads a tape image file to any address and run it. The caveat is, of course, that you need a hard reset if you want to return to CP/M but that's the same as if you'd loaded the game from tape.

I would say, then, that you need a few things, apart from the uIDE hardware:-

Ability to boot CP/M from the uIDE (in the monitor). Simple enough, all it needs to do is load a few sectors from the uIDE drive (normally from Track 0) into memory (the boot code) and jump to it.
Ability to load a tape game without automatically executing it (again from the monitor).
Ability to save the loaded tape game image to specific sectors on the uIDE drive (monitor again). These sectors must not overwrite parts of the CP/M filesystem.
A CP/M program to retrieve the saved game image from the uIDE drive (note, not from the CP/M file system, but from the specified sectors on the drive; much easier than it sounds) and save as a binary image to a named CP/M file. This file needs a certain format with load address and entry point, which I expect is part of the tape format.
Loader/runner program for the game file on the CP/M file system. We are looking to place the image file at the same address the tape loader places it at and start executing at the same place the tape does. This will be completely incompatible with CP/M's memory map, it will most likely overwrite the CCP, BIOS and BDOS, so a reboot is required to return to CP/M.
Optionally, an utility that turns the image file into a CP/M executable that "wraps" the image file with a copy of the loader/runner program.


Happy to answer any questions you have.

Regards
JonB
May 2nd, 2018, 11:45 PMjltursan
Quote:
Originally Posted by JonB  View Post
Please read the page I put on the CPCWiki forum: http://www.cpcwiki.eu/index.php/UIDE...Z-80_computers

There's a lot of material on that page that talks about the Amstrad PCW, but much of it is pertinent to getting the thing running on a Sorcerer. At the moment I only have the "red" uIDE-8 cards left, but I can assemble one for you. Also have blue uIDE-16 cards and Z80 shims.

As to using the expansion port, yes you should have all the required signals, but it is much easier / cheaper / neater to use a Z80 shim card if it fits under the ROM slot casing. uIDE-8 requires D0-D7, A0-A7, /RST, /M1, /IORQ, /RD and /WR lines as well as Vcc (+5V) and GND.

To choose between uIDE-8 and uIDE-16 we need to know if the Sorcerer uses 16-bit I/O addressing. It's unlikely - as far as I know only the Amstrad CPC machines do this. The -8 and -16 nomenclature refers to the I/O address range rather than the IDE mode - both cards operate the IDE device in 8-bit mode, so use of a DOM or compatible CF card is recommended as the mass storage device. You can opt for a uIDE-16 and run it in 8-bit addressing mode with a couple of fixes to the board, which are described on the page.

Secondly, about the monitor. You are much better off getting it to boot into CP/M, then loading games from there. Do not concern yourself with memory constraints under CP/M - you can easily write a program that loads a tape image file to any address and run it. The caveat is, of course, that you need a hard reset if you want to return to CP/M but that's the same as if you'd loaded the game from tape.

I would say, then, that you need a few things, apart from the uIDE hardware:-

Ability to boot CP/M from the uIDE (in the monitor). Simple enough, all it needs to do is load a few sectors from the uIDE drive (normally from Track 0) into memory (the boot code) and jump to it.
Ability to load a tape game without automatically executing it (again from the monitor).
Ability to save the loaded tape game image to specific sectors on the uIDE drive (monitor again). These sectors must not overwrite parts of the CP/M filesystem.
A CP/M program to retrieve the saved game image from the uIDE drive (note, not from the CP/M file system, but from the specified sectors on the drive; much easier than it sounds) and save as a binary image to a named CP/M file. This file needs a certain format with load address and entry point, which I expect is part of the tape format.
Loader/runner program for the game file on the CP/M file system. We are looking to place the image file at the same address the tape loader places it at and start executing at the same place the tape does. This will be completely incompatible with CP/M's memory map, it will most likely overwrite the CCP, BIOS and BDOS, so a reboot is required to return to CP/M.
Optionally, an utility that turns the image file into a CP/M executable that "wraps" the image file with a copy of the loader/runner program.


Happy to answer any questions you have.

Regards
JonB
@JonB: Many thanks for your detailed answer!, indeed there're lots of info in your page :-). I've my Sorcerer setup ready again and after opening it I've found to my dismay that there's barely 1mm between slot and ICs. I need to find the exact Z80 position but given that my machine also mounts a monitor expansion and has a flat cable running over the chips, the free space is even smaller :-)
I'll check how can your board be routed through the external connector, I can't see a better solution right now.

As per the monitors, I know the following versions: 1.0, 1.1, 1.12, 1.2 and 1.3. Mine is the last one and seems to be created by the Dutch Sorcerer group (ESAG). No idea about the differences...

These lasts days I've been disassembling the 1.0 monitor and I already have the task mostly completed. I've plans to repeat the process with the 1.3 version to look for changes.
In the meanwhile, the monitor seems a pretty good optimized piece of software, not bad at all. It can be optimized for space a little more compressing the ROM charset, this way some space can be freed to allocate new routines.
Also, I've been experimenting with an Arduino and SD FAT16 libraries. Really easy to use through serial port; but sadly, the Sorcerer's 1200bps renders this solution unusable, it's sloooow as hell. I think that a CPU direct connection is a must.
May 3rd, 2018, 12:54 AMdutchacorn
As for the monitor versions; I have documentation for versions 1.1 and 1.3. See this Dropbox link. The 1.3 version documentation is in Dutch.
May 3rd, 2018, 01:52 AMdutchacorn
Back to the topic of loading and saving; the transfer of programs from tape to CP/M and vice versa.

There are likely more knowledgeable members on this forum about this stuff, but this is what I found so far... 

From tape to CP/M
The CP/M program memory area starts from address 100H (it is called the TPA, transient program area). So if you load a program to 100 in the monitor it will be in a location where CP/M will not not trample over it if you boot CP/M.

So here's how I managed to transfer a few games to CP/M:

Monitor:
>SE T=1 (set to 300 baud)
>LO [program name] 1 100 (load the selected program to location 100, using recorder #1)
>GO [FDC address] (start CP/M)
A>SAVE [pages] [program name].COM (save the program as a .COM file under CP/M)

The SAVE command under CP/M saves the current memory section starting from 100 with the number of [pages] (256 bytes blocks) as the size. The you can find the size of the program when loading from the monitor (it is the first number after the program name). The size of the program is shown in hexadecimal bytes, you'll need to calculate the number of pages (program size / 100) and round the number.

E.g.
Size is 900: number of pages is 9.
Size is C00: number of pages is 13.
Size is 3CD0: number of pages is 61 (3C = 60, but round off to 61 to include up to the D0 memory location).


From CP/M to tape
Basically this is the same in reverse. First switch off the Sorcerer so that the memory is empty. You'll need to find out the size of the program you want to save. Use
A>STAT EXAMPLE.COM
to find out the size reported by CP/M. This is shown in KB.
start the program in CP/M
A>EXAMPLE.COM
Reset the Sorcerer pressing the reset buttons.

Find the actual end of the program in the memory by using the DU command in the approximate area indicated by the size reported by CP/M. So if CP/M reported the size as 12KB (=3000H), Do a
>DU 2F00 31FF
to see where the empty memory starts (rows of FF and 00). This will scroll, you can pause scrolling using the ESC key.
Note the last address used. Let's say this is 30C0. Then, to save:
>SE T=1 (set to 300 baud, optional)
>SE X=100 (set execution address to 100H)
>SA EXAMPLE 100 30C0 (save the memory block on tape)


There are a few limitations and issues with this:
Some programs have an execution address other than the load address. In this procedure the execution address from CP/M is always 100, so this may give an issue.
If the program has a save game to tape, this will not work under CP/M.
Obviously, programs designed to work under CP/M will not function (correctly) from the monitor.
This is just for assembly programs, not BASIC.


Hope this makes sense...
May 3rd, 2018, 05:00 AMJonB
Hi Paul

The CPU is under the ROM cartridge slot. My Sorcerer is boxed up at the moment but I will see if the shim fits. Failing that we need to build an adapter card like the one provided with the PCW uIDE solution, that connects to the expansion port. I can do this, but it won't be cheap to build as it will need the edge connector (which can be hard to acquire). And correct me if I am wrong, but it needs a pass through for the S-100 box, right?

You may find that, once you have it sorted out, you will never use floppies again other than for the purpose of getting stuff onto the IDE storage device.

One more option. The shim will certainly fit if you remove the ROM slot. You might consider this as a temporary measure while we sort the drivers out. Oh and another option - we can build a sort of "remote shim" whereby you have a ribbon cable plugged directly into the CPU socket, and mount the CPU on a separate board. Has to be designed / fabricated (same is true of the edge connector adapter) but I can do that.

Let's see if the standard shim fits...

Cheers
JonB

Meanwhile.. How big are the Monitor ROM chips and is there any unused space in them? I'm thinking we could burn a small boot loader for CP/M from uIDE.. need to write an example to see how small I can make it. It just needs to load the boot track off the drive and jump to its entry point.
May 3rd, 2018, 01:54 PMdutchacorn
Quote:
Originally Posted by JonB  View Post
The CPU is under the ROM cartridge slot..
Hi Jon, in my Sorcerer II the CPU is under the PSU board, not the cartridge slot.

I opened her up and removed the PSU board:
https://s17.postimg.cc/npgmctyff/sorcerer_PCB1.jpg

There is about 7 mm space between the board and the CPU:
https://s17.postimg.cc/ycafi9tq3/Sor...er_PSU_PCB.jpg

But the PSU board is fitted using long pins that, in my Sorcerer, are long enough to have it rise an additional 7 mm, so 14 mm of space should be possible to create.

https://s17.postimg.cc/a8jntz3jf/sor..._PSU_board.jpg

But, although I am impressed with the possibilities, I don't think mass storage for the Sorcerer is really for me. I like getting the drives to work. I can live using a floppy disk emulator (HxC), but that's as far as I'd like to drift from original hardware...
May 3rd, 2018, 04:47 PMtempest
HxC, disk drive, other, I’d be happy with anything other than a tape drive!
Show 40 post(s) from this thread on one page
Page 1 of 212NextLastLast
All times are GMT -8. The time now is 02:07 AM.
Powered by vBulletin® Version 4.2.5 
Copyright © 2019 vBulletin Solutions Inc. All rights reserved.
© 2002-2019 Vintage Computer Federation, all rights reserved
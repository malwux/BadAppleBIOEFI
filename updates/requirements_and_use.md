**Legacy BIOS**

VGA compatibility
Mode 13h (graphics) and Mode 03h (text)
INT 10h (video)
INT 13h (disk/EDD)
INT 15h (timing)
INT 16h (keyboard)
INT 19h (bootstrap)
and direct PIT access through I/O ports 40h and 43h

**UEFI**

GOP (graphics)
Boot Services (memory management, protocol discovery, events and timers)
Simple Text Input Protocol (keyboard)
Simple Text Output Protocol (text)
Simple File System Protocol (filesystem access)
Loaded Image Protocol (EFI application information)
and Runtime Services (ResetSystem)

**Neither VMware nor real hardware was used; everything was tested in VirtualBox with Windows 10, 7, and XP.**

**HOW TO RUN THIS**

It's simple. Just run resources.exe first, and then the dropper. 
The dropper is a hybrid, and there's no guarantee it 
will detect your firmware, so you can use the binary 
for either Legacy or UEFI depending on your BIOS. 
Whenever you want to try an update, 
simply replace the files from the earlier versions 
in C:\BadApple with the new ones from the repository.

**Note about legacy graphics**

My graphics mode will always be VGA.

I acknowledge that, if I were to move down to older standards, I could implement MDA, CGA or EGA to achieve greater compatibility with older hardware, at the cost of more limited graphical capabilities.

On the other hand, if I were to move up to more advanced standards, I could implement SVGA, VBE or XGA to achieve greater graphical capabilities, but at the cost of reduced compatibility.

Both alternatives have something in common: they introduce additional implementation difficulties, complexity and maintenance overhead.

For these reasons, I choose to stick with VGA. It offers the balance I am looking for between compatibility, graphical capabilities and complexity. Besides, I've grown quite fond of it, just as I have with GOP.

<img width="598" height="596" alt="2026-12-10" src="https://github.com/user-attachments/assets/79089ae7-914c-44f4-9f61-f9dda131dead" />

Team VGA ❤️

Mind you, I would like to say one last thing.

In my opinion, it would be beautiful if someone created their own Bad Apple MBR player, using either their own techniques or mine, but experimenting with different video modes (the ones I mentioned).

If anyone manages to create an MBR that uses a video mode other than VGA Mode 13h, I would absolutely love to hear about it. I'd be incredibly excited to see it!

In fact, I'm willing to share my source code with anyone interested in achieving the same thing I did, but using a different video mode, whether it's older or newer than VGA.

And yes, I understand that this could be significantly more difficult, but if anyone comes up with the idea of making Bad Apple run in another graphics mode, you'll have my full support and encouragement!

As for UEFI, I'd also love to see someone add Bad Apple's original WAV audio to the player!

The same goes for Legacy BIOS, but using MIDI instead.

I didn't implement MIDI playback myself because I personally dislike the loud beeping sounds, and when I tried it, the result didn't sound much like Bad Apple at all.

As for WAV playback in UEFI, I consider it quite challenging, which is why I haven't attempted it myself.

Anyone willing to take on either of these challenges will have my full support! And by support, I mean I'll gladly share my source code and cheer you on from the sidelines. I won't be actively helping with development, though. I want to rest too! XD

The only thing I'd ask is that you don't mind the AI usage disclosure I included in the first README.

I'd genuinely love to see what other people can achieve by taking this project in directions I haven't explored myself!

And of course, I have no problem with AI assistance, as long as people are transparent about it and acknowledge its use.

Using AI doesn't automatically make you a programmer, and that's perfectly fine. I'm not a programmer myself, and I'm not ashamed to admit it. But anyone who uses AI should also admit it.

I'd genuinely love to see what the community can come up with. 🖤🤍

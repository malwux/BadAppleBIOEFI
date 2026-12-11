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

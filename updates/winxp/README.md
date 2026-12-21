# My Final Release

**The Windows XP version is finally finished, although it didn't turn out exactly the way I wanted.**

The animation works perfectly, but boot restoration doesn't. And I'm not going to fix it. Not just because I'm too fucking lazy, but because this is a problem I've been dealing with ever since I experimented with Lilium: "Error loading operating system."

At first, I thought my stage2 simply didn't have read/write capabilities compatible with the Windows XP BIOS. But eventually, I found out that's not the case. I know for a fact that the actual problem comes from the creation of the raw partition. Somehow, that process damages the boot process and makes it almost impossible to undo.

I have proof of this: if I overwrite the MBR with my own custom one (for example, a simple "Hello World" message in red text) before running Bad Apple, stage2 successfully restores that exact same red MBR. This made me realize that the restoration process itself works just fine.

However, when the MBR is overwritten with Bad Apple's own data, the same error mentioned above occurs. That's because simply restoring the original MBR isn't enough. You also have to undo the shit that the raw partition creation function did in the first place.

And that's something I'm simply not going to do.

I've spent hours upon hours trying to solve this exact same problem, both in Lilium (where it happens because of XOR encryption and the use of multiple sectors) and in this very project.

I'm not going to babysit Windows XP's firmware. Unlike Windows 7 through 10, XP's boot firmware is ridiculously sensitive and seems to break over just about anything.

At least the animation works perfectly. But if your Windows XP machine ends up broken, I'm not taking responsibility for it.

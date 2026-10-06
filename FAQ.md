### What is the Key?
There are 2 kinds of Key:
* MT19937 (MDF) key: For `xxx_info.psb.m` and `xxx_body.bin`. Usually hex string (a 13 characters string for most cases, can be different for M2 games, such as 9, and there could be any characters rather than just hex. The string's length here is not related to Key Length), e.g. `523aad2de7132`, `38757621acf82`, `ae3bb93923bf8`, `Rj9Pegoh4`, `25G/xpvTbsb+6`. [See Also](https://github.com/UlyssesWu/FreeMote/wiki/PSB-Shells,-Types,-Platforms#mt19937-mdfmflmzsmxb) 
* Emote key: For EMT (Motion) PSB, e.g. `dx_e-mote□□□制服a.psb`. Usually a number, e.g. `192918854`, `391022973`. [See Also](https://github.com/UlyssesWu/FreeMote/wiki/PsbDecompile#pure-psb)

### PsbDecompile failed for `.psb.m` files
* https://github.com/UlyssesWu/FreeMote/issues/64
* https://github.com/UlyssesWu/FreeMote/wiki/PSB-Shells,-Types,-Platforms#mdf-mt19937

### My PSB file and texture images are separated, cannot be opened by FreeMoteViewer
* https://github.com/UlyssesWu/FreeMote/issues/65
* https://github.com/UlyssesWu/FreeMote/wiki/PsBuild#link

### Input PSB is invalid
If your PSB is encrypted, find the key and decrypt it with EmtConvert or PsbDecompile.

* https://github.com/UlyssesWu/FreeMote/wiki/PsbDecompile#pure-psb

### How to deal with CI8 / CI4 images

### I edited and replaced the picture, and the compiled PSB looks wrong

You must keep the image bit depth unchanged.

For example, if the extracted image is 8bpp (CI8), you should keep it 8bpp after modified. Same for 4bpp (CI4).

(Usually you may have used a 24bpp or 32bpp image if you edited that image with MS Paint or Photoshop.)

Otherwise, you will get a warning when compiling:

> [WARN] Validation failed when linking xxx.png . Data length check failed: Loaded content size = 16777216, expected size = 2097152

This will lead to a wrong display for recompiled PSB.

* https://github.com/UlyssesWu/FreeMote/issues/66#issuecomment-898904518
* https://github.com/UlyssesWu/FreeMote/issues/74
* https://github.com/UlyssesWu/FreeMote/issues/139#issuecomment-2495827196

### How to edit PIMG (UI PSB)

https://github.com/UlyssesWu/FreeMote/issues/109

### FreeMoteViewer not working

If you double-click FreeMoteViewer.exe but the help dialog does not appear, you may need to install the following dependencies, or check whether your PC uses an architecture other than `x86_64 (AMD64)`.

DX9: 
https://www.microsoft.com/en-us/download/details.aspx?id=8109
or 
https://www.microsoft.com/en-us/download/details.aspx?id=35

VC++: 
https://aka.ms/vc14/vc_redist.x64.exe
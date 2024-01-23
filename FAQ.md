### PsbDecompile failed for `.psb.m` files
* https://github.com/UlyssesWu/FreeMote/issues/64
* https://github.com/UlyssesWu/FreeMote/wiki/PSB-Shells,-Types,-Platforms#mdf-mt19937

### My PSB file and texture images are separated, cannot be opened by FreeMoteViewer
* https://github.com/UlyssesWu/FreeMote/issues/65
* https://github.com/UlyssesWu/FreeMote/wiki/PsBuild#link

### Input PSB is invalid
If your PSB is encrypted, find the key and decrypt it with EmtConvert or PsbDecompile.

* https://github.com/UlyssesWu/FreeMote/wiki/PsbDecompile#pure-psb

### I edited and replaced the picture, and the compiled PSB looks wrong

You must keep the image format unchanged. For example, if the extracted image is 8bpp, you should keep it 8bpp after modified.
(Usually you may have used a 24bpp or 32bpp image if you edited that image with MS Paint or Photoshop.)
Otherwise, you will get a warning when compiling:

> [WARN] Validation failed when linking xxx.png . Data length check failed: Loaded content size = 16777216, expected size = 2097152

This will lead to a wrong display for recompiled PSB.

* https://github.com/UlyssesWu/FreeMote/issues/66#issuecomment-898904518
* https://github.com/UlyssesWu/FreeMote/issues/74

### How to edit PIMG (UI PSB)

https://github.com/UlyssesWu/FreeMote/issues/109
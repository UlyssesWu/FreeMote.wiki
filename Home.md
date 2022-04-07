**FreeMote** is a set of tool libs for Packaged Struct Binary (PSB) format (including PSB/MDF/PIMG/SCN etc.).

Type `-h` command for tools' instructions. For example, if you don't know how to use PsBuild, just type `PsBuild -h`; If you don't understand PsBuild "info-psb" command (what's that or how to use that), type `PsBuild info-psb -h`. 

You're welcomed to share me (via email) EMT PSBs for research and my collection!


Besides the instruction here, you can also read following instructions by others:

* [How To Translate Kirikiri/KRKRZ Based VN Games](https://track6.mixtape.moe/borxdo.pdf) by @[0xh3LL0](https://github.com/0xh3LL0)

If you've used it in a project, I'd be glad to know!

## Trivials
*EMT* referred in this repo is a short for "い(**E**)もう(Mou)と(To)". It definitely not represents for something like Emilia Maji Tenshi or Emotional Motion Technology.

This library/tool is called **FreeMote**, please do not mention it as "Freemote" or "freemote".

The following tools' names are inspired by programming tools:

* PsbDecompile <- JustDecompile
* PsBuild <- MsBuild
* EmtMake <- cmake/nmake

## PSB related tools/articles

### psbtools
by @number201724

https://github.com/number201724/psbfile

FreeMote was made as a replacement of @number201724's psbtools at first (Now it's more than that). Much thanks to him.

### GMWare.M2 and M2 PSB File Format Specification, version 4
by @GMMan (Yukai Li)

https://gitlab.com/modmyclassic/sega-mega-drive-mini/marchive-batch-tool/-/blob/master/psb_v4.md

Great thanks to @GMMan (Yukai Li) for the detailed document of PSB format, 

even including the PSBv1 things which are not supported by FreeMote, and the [Trie form](https://gitlab.com/modmyclassic/sega-mega-drive-mini/marchive-batch-tool/-/blob/master/psb_v4.md#322-trie-form) algorithm explanation!

[MArchiveBatchTool](https://github.com/farmerbb/RED-Project/wiki/Castlevania-Anniversary-Collection) (the CLI tool of GMWare.M2) could be a replacement of FreeMote `PsbDecompile/PsBuild info-psb` feature.

Try it if FreeMote is not working, and please report issues here with file samples so I can catch it up here.

Currently (v3.2.1) I don't use any code from `GMWare.M2` due to license problem, 

but I will refer to it and add some missing features to FreeMote, so I really appreciate @GMMan for his work.

Note: FreeMote `info-psb` packing/unpacking support is added since [v1.9.3](https://github.com/UlyssesWu/FreeMote/commit/56bedcdf2b63bf47e3ce90fb817eef22bb047250) (2019-07-07).

### vgmstream
by @bnnm and other developers

https://github.com/bnnm/vgmstream/wiki/psb.m

vgmstream allows you to directly play many audios in PSB (or psb.m) files (`sound_archive` type). Thanks for mentioning FreeMote.

You can unpack/repack these audios with FreeMote tools. See https://github.com/UlyssesWu/FreeMote/wiki/Audio

### emote-psb-rs
by @storycraft

https://github.com/storycraft/emote-psb-rs

A Rust library to handle PSB files.

---
FreeMote is developed by **[Ulysses](https://github.com/UlyssesWu)** from [Project AZUSA](https://github.com/Project-AZUSA) and [Independent Galgrammer](https://github.com/galgrammer)
# Plugins
You can write plugins to extend FreeMote. `FreeMote.Plugins` and `FreeMote.Plugins.x64` are official plugins, and you can learn them to write your plugin. The official plugins are usually Windows only, so it's still possible to use FreeMote in other platforms without these plugins. 
All your plugins should reference `FreeMote.Psb` for `IPsbPlugin` interface.

## Image Formatter
Image Formatter handles the conversion for special image formats (e.g. TLG).

### FreeMote.Tlg
An ImageFormatter plugin to enable TLG encode/decode support via **TlgLib** (by Ulysses).

[TlgLib](https://github.com/Project-AZUSA/TlgLib) is a .NET wrapper for `libtlg` to load & save TLG images, developed mainly for FreeMote.

With TLG plugin enabled, `PsbDecompile` will convert TLG to PNG when using `-e png` (TLG no longer kept), and `PsBuild` will convert PNG back to TLG when compiling.

If TLG plugin is not available, FreeMote still uses managed TLG loader, which can only load(decode) TLG. `PsbDecompile` will generate both TLG and PNG when using `/ep` (TLG images are referred in Json and PNG images are references for you), and `PsBuild` still uses TLG when compiling.

## Shell
Many PSBs are compressed using different compression methods. Shell plugins are used to convert between PSB and shell types.

### FreeMote.Lz4
A Shell plugin to enable LZ4 shell support.

[LZ4.Frame](https://github.com/UlyssesWu/LZ4.Frame) is a managed LZ4 Frame compress/decompress lib based on lz4net, developed mainly for FreeMote.Lz4. It has been replaced now.

### FreeMote.Mdf
A Shell plugin to enable MDF shell support. MDF type is used mainly on MMO.

### FreeMote.Psz
A Shell plugin to enable PSZ shell support.

### FreeMote.Psp
A Shell plugin to enable PSP shell support. Decompression method by @morkt.

### FreeMote.Psd
A Shell plugin to convert EMT PSB to Photoshop PSD. The output PSD is licensed under CC BY-NC-SA 4.0. You have to keep my name and no commercial usage allowed. If you use the output PSD to make models (E-mote/Live2D/Spine etc.), **you can NOT sell them or use them for profit**.

## Audio Formatter
Audio Formatter handles the conversion for special audio formats.

The [VGAudio](https://github.com/Thealexbarney/VGAudio) library is used in FreeMote official audio plugins.

### FreeMote.Xwma
An Audio Formatter to convert between XWMA (used in DX games) and WAV.

### FreeMote.NxOpus
An Audio Formatter to convert between OPUS (used in NSwitch games) and WAV.

### FreeMote.At9
An Audio Formatter to convert between AT9 (used in PS* games) and WAV.

### FreeMote.Vag
An Audio Formatter to convert between HEVAG (used in PSV/PS4 games) and WAV.

## KeyProvider
KeyProvider is used to provide keys for encrypted (_impure_) PSBs. You can implement it via different strategies (database / finding in engine etc.).

### FreeMote.Purify (unreleased)
A KeyProvider to infer key from impure PSBs.

## PsbSpecialType
PsbSpecialType let you add support for special types of PSB. You can implement extract (`OutputResources`) and repack (`Link`) processes.

## Enable Plugins
You have to put your plugin DLLs in a "Plugins" folder which at the same position as `FreeMote.dll`.
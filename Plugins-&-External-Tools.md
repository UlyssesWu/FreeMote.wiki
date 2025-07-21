# Plugins
You can write plugins to extend FreeMote. `FreeMote.Plugins` and `FreeMote.Plugins.x64` are official plugins, and you can learn them to write your plugin. The official plugins are usually Windows only, so it's still possible to use FreeMote in other platforms without these plugins. 
All your plugins should reference `FreeMote.Psb` for `IPsbPlugin` interface.

Some plugin features require on some external tools, and FreeMote releases don't include them by default. If you want to use these features, read wiki carefully and find the tool you need by yourself, and put it into a `Tools` folder alongside the FreeMote tools. Your FreeMote directory should then look like this:

```
FreeMote
│  FreeMote.LICENSE.txt
│  FreeMoteViewer.exe
│  ...
│
├─lib
│      FreeMote.dll
│      ...
│
├─Plugins
│      FreeMote.YourCustomPlugin.dll
│      ...
│
└─Tools
        at9tool.exe
        xWMAEncode.exe
        vagconv2.exe
        astcenc.exe
        ...
```

Legends:

* ✔: Support (without external tools)
* ⚠: Require external tools
* ❌: No support

## Image Formatter
Image Formatter handles the conversion for special image formats (e.g. TLG).

### FreeMote.Tlg
An ImageFormatter plugin to enable TLG encode/decode support.

[FreeMote.Tlg](https://github.com/UlyssesWu/FreeMote.Tlg) is a .NET wrapper for `libtlg` to load & save TLG images, developed mainly for FreeMote.

With TLG plugin enabled, `PsbDecompile` will convert TLG to PNG (TLG no longer kept), and `PsBuild` will convert PNG back to TLG when compiling.

If TLG plugin is not available, FreeMote still uses managed TLG loader, which can only load (decode) TLG. `PsbDecompile` will generate both TLG and PNG (TLG images are referred in json and PNG images are for human view), and `PsBuild` still uses TLG (not PNG) when compiling.

### FreeMote.Astc
Used to encode ASTC images. (external tool required)

External Tool: astcenc ([Download here](https://github.com/ARM-software/astc-encoder/releases))

Decode: ✔Don't require External Tool

Encode: ⚠Need External Tool

There are 3 variants of astcenc, you can just keep any one of them.

### FreeMote.Bc7
Used to encode BC7 images. (external tool required)

External Tool: [bc7enc](https://github.com/richgel999/bc7enc_rdo) (bundled)

Decode: ✔Don't require External Tool

Encode: ⚠Need External Tool

Notes: You can set `"Bc7FastEncode": true` in `resx.json` `Context`. This will result in faster (~20%) encoding speed but lower image quality.

## Shell
Many PSBs are compressed using different compression methods. Shell plugins are used to convert between PSB and shell types.

### FreeMote.Lz4
A Shell plugin to enable LZ4 shell support.

[LZ4.Frame](https://github.com/UlyssesWu/LZ4.Frame) is a managed LZ4 Frame compress/decompress lib based on lz4net, developed mainly for FreeMote.Lz4. It has been replaced now.

### FreeMote.Mdf
A Shell plugin to enable MDF (M2 DeFlate) shell support.

### FreeMote.Mfl
A Shell plugin to enable MFL (M2 FastLz) shell support.

### FreeMote.Mzs
A Shell plugin to enable MZS (M2 ZStandard) shell support.

### FreeMote.Psz
A Shell plugin to enable PSZ (Packaged Struct Zlib-compressed) shell support.

### FreeMote.Psp
A Shell plugin to enable PSP (LZSS) shell support. Decompression method by @morkt.

### FreeMote.Psd
A Shell plugin to convert EMT PSB to Photoshop PSD. The output PSD is licensed under CC BY-NC-SA 4.0. You have to keep my name and no commercial usage allowed. If you use the output PSD to make models (E-mote/Live2D/Spine etc.), **you can NOT sell them or use them for profit**.

## Audio Formatter
Audio Formatter handles the conversion for special audio formats.

The [VGAudio](https://github.com/Thealexbarney/VGAudio) library is used in FreeMote official audio plugins.

Read [Audio](https://github.com/UlyssesWu/FreeMote/wiki/Audio) for details.

## KeyProvider
KeyProvider is used to provide keys for encrypted (_impure_) PSBs. You can implement it via different strategies (database / finding in engine etc.).

### FreeMote.Purify (unreleased)
A KeyProvider to infer key from impure PSBs.

## PsbSpecialType
PsbSpecialType let you add support for special types of PSB. You can implement extract (`OutputResources`) and repack (`Link`) processes.

## Enable Plugins
You have to put your plugin DLLs in a "Plugins" folder which at the same position as `FreeMote.dll`.
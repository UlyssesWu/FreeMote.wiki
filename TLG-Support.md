# TLG Support

[TlgLib](https://github.com/Project-AZUSA/TlgLib) (FreeMote.Tlg) is a .NET wrapper for `libtlg` to load & save TLG images, developed mainly for FreeMote.

To enable TLG encoding support, [Download](https://github.com/Project-AZUSA/TlgLib/releases) `TlgLib.dll` and put it in the same folder as `FreeMote.Plugins.dll` and FreeMote tools. If it goes well, you will see an extra line in `PsbDecompile` and `PsBuild`:

> TLG Plugin Enabled.

With TLG plugin enabled, `PsbDecompile` will convert TLG to PNG when using `/ep` (TLG no longer kept), and `PsBuild` will convert PNG back to TLG when compiling.

If TLG plugin is not available, FreeMote still uses managed TLG loader, which can only load(decode) TLG. `PsbDecompile` will generate both TLG and PNG when using `/ep` (TLG images are referred in Json and PNG images are references for you), and `PsBuild` still uses TLG when compiling.


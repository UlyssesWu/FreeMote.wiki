# PsBuild
**PsBuild** is a tool to compile PSB description jsons to PSB.

## pcc
PsBuild is `pcc` compatible. PsBuild can accept `res.json` as resource json.

If you use parameter `/raw` in PsBuild, it will export raw resources just like `pcc`, except the file extension differs (`.raw` in PsBuild / `.bin` in `pcc`). By default (using parameter `/ep`) PsBuild always try to convert resources to a friendly format and name, but sometimes this will cause errors and the resources are not exported. At this time you can use `/raw` to make sure all resources are exported, in raw binary.

## Resource Json
`resx.json` is a new format of resource json used by PsBuild. When decompiling PSB, some information is lost, and `resx.json` is used to keep them, and provide some options for compile at the same time. However, if you specify parameters in PsBuild, the corresponding setting in `resx.json` will be ignored.

For example, you can set `CryptKey` in `resx.json`, and the PSB will be encrypted after compiling. (This only works for emote PSB.)

`resx.json` may changes with the updates of PsBuild. Be careful if you modified it and then switched to a new version of PsBuild.

## Picture Resource
PsBuild identifies pictures' format by their file extensions and convert common picture formats to the format PSB used. Currently the conversion in PsBuild only works for emote PSB. 

## The compiled PSB does not work
1. Use `/v{Version}` to set a corresponding PSB version (usually try `/v2` first). You can also set version in `resx.json`.
2. If the PSB have to be encrypted, do it using `PsBuild /k{Key}` or `EmoteConv`.
3. Make sure the jsons are valid (both syntax and content).
4. If you are using FreeMote libs, make sure you have called `PSB.Merge()` before `PSB.Build()`.
# FreeMote Viewer

**FreeMote Viewer** is a tool to view pure (and also some impure) EMT models.

## Usage
Drag & drop EMT PSB model file on this tool.

Click `Motion` button to view character's animations.

## Supported models

* pure PSBv2-v4
* impure PSBv3+ (via `DullahanLoad`)
* compressed PSB (via `Plugins/PsbShell`)

## Unsupported models

* impure PSBv2 (unless you have a proper `IPsbKeyProvider`)
* partial PSBs (several PSBs which must be loaded at same time to show - need more samples)
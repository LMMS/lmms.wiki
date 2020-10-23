Lv2 is supported on master.

## Requirements

### Arch Linux

`pacman -S lilv lv2`

### MacOs (HomeBrew)

`brew install lilv lv2`

### Ubuntu

For compiling: `lv2-dev liblilv-dev`

## Plugins

Lv2 plugins are not shipped with LMMS. This section shall describe which packages you need to install to get as many Lv2 plugins as possible.

### Arch Linux

`pacman -S calf lsp-plugins mda.lv2 noise-repellent surge x42-plugins`
`yay -S lv2-plugins-aur-meta`

### MacOs (HomeBrew)

`(to be done)`

### Ubuntu

`(to be done)`

## Supported plugins

Currently, we support

* Core (except CV ports)
* URIDs
* MIDI atoms

Run `LMMS_LV2_DEBUG <path to lmms>` to get a complete list of unsupported plugins.

`libretro-core-info` is a mirror of the [.info files in libretro-super](https://github.com/libretro/libretro-super/tree/master/dist/info). This repository is currently used in the [org.libretro.RetroArch Flatpak](https://github.com/flathub/org.libretro.RetroArch).

## Development

To update the info files, perform the following...

```
git clone git@github.com:libretro/libretro-core-info.git
cd libretro-core-info
git checkout -b update
make update
git add -A
git commit -m "1.8.6"
git push origin update
```

And then open up a Pull Request with the new .info files. Once merged and there is a new RetroArch version is out, make sure to tag the release number [in the libretro-core-info releases](https://github.com/libretro/libretro-core-info/releases).
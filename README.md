![LemonUI Logo](LemonUI/logo/lemon.png)

# LemonUI

A Samsung One UI custom ROM and build tool. LemonUI ports firmware from a target Samsung device onto your device, using GitHub Actions to do the build. It combines and refines work from [UN1CA](https://github.com/salvogiangri/UN1CA) and [Culina Romanitas](https://github.com/AlfCraft07/culina).

## Features

**Build tool**
- Downloads firmware directly from Samsung's servers
- Supports downloading a specific firmware release version
- Generates `file_config` and `file_contexts`
- Extracts and builds images in erofs or ext4

**ROM**
- Heavily debloated, including Samsung DeX
- Screenshot anywhere, enabled globally
- Built-in screen recorder
- Edge panel features and more floating (multi-window) features enabled
- Extra brightness
- Object, shadow and reflection remover
- Multi-user support
- Camera privacy toggle
- Stock device config is always included
- [BluetoothLibraryPatcher](https://github.com/3arthur6/BluetoothLibraryPatcher) integrated
- Secure Folder works
- Full One UI app set kept
- AI features enabled

## Usage

1. **Fork** this repository and give it a ⭐.
2. In your fork, open **Actions → LemonUI Devtool → Run workflow**.
3. Fill in the workflow options:

| Option | What to set |
|---|---|
| `STOCK_DEVICE_MODEL` | Your device model. Use it if a matching folder exists in `/LemonUI/Device`, otherwise set `None`. |
| Kernel BPF option | `True` if your kernel's BPF version is 5.4 (older than 5.10), otherwise `False`. |
| `TARGET_DEVICE_MODEL` | The device you are porting the ROM from. |
| `TARGET_DEVICE_CSC` | Region code used to download the target firmware. |
| `OUTPUT_FILESYSTEM` | `erofs`, `ext4` or `f2fs` (see below). |
| Compress to XZ | `True` compresses the output image to `.xz` for a smaller upload. `False` leaves it as-is. |

4. **Optional: add a `GIT_TOKEN` secret** so the build is published to your fork's Releases page.
   Go to **Settings → Secrets and variables → Actions → New repository secret**, name it `GIT_TOKEN`, and paste a GitHub Personal Access Token.
   Without it, the download link only appears in the workflow runner output.

### Choosing a filesystem

| Format | When to use it | Notes |
|---|---|---|
| `erofs` | Small partitions | Smallest output. Kernel must support EROFS. |
| `ext4` | Kernel lacks EROFS support | Largest output. |

## Credits

| Project | Author | Used for |
|---|---|---|
| [samloader-rs](https://github.com/topjohnwu/samloader-rs) | topjohnwu | Downloading Samsung firmware |
| [multidisabler-samsung](https://github.com/ianmacd/multidisabler-samsung) | ianmacd | Disabling Samsung security and data encryption |
| [BluetoothLibraryPatcher](https://github.com/3arthur6/BluetoothLibraryPatcher) | 3arthur6 | Patching Samsung Bluetooth libraries |
| [UN1CA](https://github.com/salvogiangri/UN1CA) | salvogiangri | `HEX_PATCH` function (modified), Knox Guard patch, SSRM patch, parts of the SELinux patches |
| [ExtremeXT](https://github.com/ExtremeXT) | ExtremeXT | App optimization stuck fix |
| [GoFile-Upload](https://github.com/Sushrut1101/GoFile-Upload) | Sushrut1101 | Upload script |
| [OmcTextDecoder](https://github.com/fei-ke/OmcTextDecoder) | fei-ke | OMC decoding |
| [apktool](https://github.com/iBotPeaches/apktool) | iBotPeaches | APK decoding and rebuilding |

Some of the bash commands and functions in this project were written with ChatGPT.

## License

LemonUI is licensed under the [MIT License](LICENSE). Bundled tools keep their own licenses:

- [android-tools](https://github.com/nmeum/android-tools): Apache-2.0
- [apktool](https://github.com/iBotPeaches/Apktool): Apache-2.0
- [erofs-utils](https://github.com/sekaiacg/erofs-utils): GPL-2.0 / Apache-2.0
- [platform_build](https://android.googlesource.com/platform/build): Apache-2.0
- [e2fsprogs](https://github.com/tytso/e2fsprogs): GPL-2.0 / LGPL-2.1
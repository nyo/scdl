# SoundCloud Downloader

![Mozilla Add-on](https://img.shields.io/amo/stars/scdl)
![Mozilla Add-on](https://img.shields.io/amo/users/scdl)
![Mozilla Add-on](https://img.shields.io/amo/v/scdl)
![GitHub manifest version](https://img.shields.io/github/manifest-json/v/nyo/scdl/main)

Firefox add-on that adds a download button under SoundCloud tracks.

Nothing to sign up for, nothing sent to a third party. Works even logged out of SoundCloud.

![download button on track page preview image](screenshots/screenshot-0.png)

<details>
<summary><b>Screenshots</b> (playlists, search results, tags, preferences)</summary>

![download button in album tracklist view preview image](screenshots/screenshot-1.png)
![download button in search view preview image](screenshots/screenshot-2.png)
![id3 tags metadata preview image](screenshots/screenshot-3.png)
![options page preview image](screenshots/screenshot-4.png)

</details>

## Get it now!

https://addons.mozilla.org/firefox/addon/scdl

## Features

- ✅ Download tagged mp3: artwork, title, artist, composer, genre, year, description, SoundCloud link
- ✅ A button on every track: track page, playlists, likes, search results
- ✅ Works without a SoundCloud account
- ✅ Works on private tracks opened through their secret link
- ✅ Works in every SoundCloud language
- ✅ Custom file name format (see Preferences tab in `about:addons`)
- ✅ m4a instead of mp3, as an option (faster, same quality as on SoundCloud, but no tags or artwork)

<details>
<summary><b>ID3v2.3 frames</b> (metadata/tags)</summary>

| Frame  | Content                          |
| ------ | -------------------------------- |
| `TIT2` | title                            |
| `TPE1` | artist                           |
| `TCOM` | composer                         |
| `TCON` | genre                            |
| `TYER` | year                             |
| `COMM` | the track description            |
| `WOAS` | the track's SoundCloud url       |
| `APIC` | artwork at 500x500, when the track has one |
| `TXXX` | "Encoder": LAME 3.100, from SoundCloud AAC, when the add-on converted the track |

</details>

## How it works

The audio file is built in your browser, straight from SoundCloud. Nothing goes through any other server. No background process, ~140 KB.

The add-on only asks for access to `soundcloud.com` and `sndcdn.com` (SoundCloud's CDN), and for storage to keep your settings.

## mp3 or m4a

SoundCloud now serves most tracks only as AAC. By default, the add-on converts it to mp3 in your browser with [LAME](https://lame.sourceforge.io) compiled to WebAssembly. A box in the bottom right corner shows the progress. With the m4a option on, the add-on skips the conversion and saves the AAC as it is.

Conversion to mp3, measured in Firefox on a MacBook Pro M5 Pro:

| Track length | Time |
| ------------ | ---- |
| 1 min        | ~1 s  |
| 4 min        | ~2 s  |
| 10 min       | ~3 s  |
| 30 min       | ~16 s |
| 60 min       | ~32 s |

## Known limits

- One track at a time: no bulk download of a playlist or album.
- Since May 2026, SoundCloud locks some tracks behind DRM: no extension can download those, and the add-on says so instead of saving a broken file.
- Since October 2026, SoundCloud no longer serves mp3 for most tracks and streams AAC at 160 kbps instead. By default, the add-on encodes it to mp3 at 320 kbps to lose as little as possible in the second encoding. Tracks SoundCloud still serves as mp3 are saved as they are.

If you encounter any issues, bugs, or have suggestions, please report them on the [GitHub Issues](https://github.com/nyo/scdl/issues) page!

## Development

### Building

To build the add-on locally, run:

```bash
bash build.sh # creates a `scdl-{version}.zip` file
```

### Rebuilding the mp3 encoder

`libs/lame-wasm.js` is [LAME](https://lame.sourceforge.io) 3.100 compiled to WebAssembly. To rebuild it from LAME's source archive, with Docker running:

```bash
bash wasm/build.sh # rewrites `libs/lame-wasm.js`
```

CI runs the same script and fails if the file changes. Versions, checksums and details are in [wasm/README.md](wasm/README.md).

### External libraries

- [browser-id3-writer](https://github.com/egoroof/browser-id3-writer) 4.4.0 (MIT) for mp3s tagging
- [FileSaver.js](https://github.com/eligrey/FileSaver.js) 2.0.4 (MIT) for saving files client-side
- [LAME](https://lame.sourceforge.io) 3.100 (LGPL), compiled to WebAssembly by `wasm/build.sh` with [Emscripten](https://emscripten.org) 6.0.12, for encoding mp3s

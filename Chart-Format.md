# Chart format

## Supported files

The reader accepts StepMania **`.sm`** and **`.ssc`** files. Songs themselves are never hosted: an uploaded chart points to a YouTube or SoundCloud stream. The desktop version can also play local songs, which never leave your device.

A file must have a `#TITLE`, an `#ARTIST` and `#BPMS`: without them, it is rejected with a message naming the missing tags.

## The `.essc` format

Uploaded files are converted to **`.essc`** (extended SSC): an SSC file stripped of the fields the game does not use, where every note type is written as a digit.

| Digit | Note | In the original file |
|:---:|---|:---:|
| `0` | No note | `0` |
| `1` | Tap | `1` |
| `2` | Hold head | `2` |
| `3` | Hold, roll or minefield end | `3` |
| `4` | Roll head | `4` |
| `5` | Mine | `M` |
| `6` | Minefield head | `N` |
| `7` | Fake | `F` |
| `8` | Hidden | `H` |

## Limitations

Some parts of the format are read but not played yet: rolls are played as holds, and minefields, fakes, hidden notes, warps, speed and scroll changes are ignored. A chart with its own `#OFFSET` plays out of sync.

A hold or roll head without its `3` end is played as a hold one row long, so the missing end stays visible.

The up-to-date list is in [MISSING_FEATURES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/MISSING_FEATURES.md).

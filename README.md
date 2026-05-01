# Splendid Grand Piano MP3

MP3 samples converted from the [Splendid Grand Piano](https://github.com/sfzinstruments/SplendidGrandPiano) (Public Domain by AKAI), for use with Tone.js Sampler.

## Sample Map

| Key | Source File |
|-----|------------|
| C3  | MF C3.flac |
| D3  | MF D3.flac |
| F3  | MF F3.flac |
| A3  | MF A3.flac |
| C4  | MF C4.flac |
| E4  | MF E4.flac |
| G4  | MF G4.flac |
| A4  | MF A4.flac |

## Usage

```js
const baseUrl = "https://cdn.jsdelivr.net/gh/cs-anonymous/splendid-grand-piano-mp3@master/";
const sampler = new Tone.Sampler({
  urls: {
    C3: "C3.mp3",
    D3: "D3.mp3",
    F3: "F3.mp3",
    A3: "A3.mp3",
    C4: "C4.mp3",
    E4: "E4.mp3",
    G4: "G4.mp3",
    A4: "A4.mp3",
  },
  baseUrl,
});
```

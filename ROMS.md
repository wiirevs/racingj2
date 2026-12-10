# ROMs for Racing Jam: Chapter II for Wii

You need these 10 files from MAME's `racingj2` set (Racing Jam: Chapter II (GQ888UAA)), as listed by MAME 0.289. Copy the files themselves into `sd:/wiirevs/racingj2/` (or `usb1:/wiirevs/racingj2/`): unzip them first, because the game doesn't read zip files. Other files from the set can stay there; they're ignored.

WiiRevs doesn't include or link to any ROMs. The checksums are here so you can check the files you dumped from your own board.

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `888a01.27p` | 2 MB | `d077890a` | `08b252324cf46fbcdb95e8f9312287920cd87c5d` |
| `676a04.16t` | 2 MB | `d7808cb6` | `0668fae5bb94cc120fe196d4b18200f7b512317f` |
| `676a05.14t` | 2 MB | `fb4de1ad` | `f6aa4eb1b5d22901a2aaf899ed3237a9dfdc55b5` |
| `888a06.12t` | 2 MB | `00cbec4d` | `1ce7807d86e90edbf4eecba462a27c725f5ad862` |
| `888a13.8x` | 4 MB | `2292f530` | `0f4d1332708fd5366a065e0a928cc9610558b42d` |
| `888a14.16x` | 4 MB | `6a834a26` | `d1fbd7ae6afd05f0edac4efde12a5a45aa2bc7df` |
| `888a08.7s` | 512 KB | `55fbea65` | `ad953f758181731efccadcabc4326e6634c359e8` |
| `888a09.16p` | 4 MB | `11e2fed2` | `24b8a367b59fedb62c56f066342f2fa87b135fc5` |
| `888a10.14p` | 4 MB | `328ce610` | `dbbc779a1890c53298c0db129d496df048929496` |
| `gq888ua_m48t58y.35d` | 8 KB | `1903f6c1` | `f8b6dedf585c014044c530b73014915874d6fb71` |

## Notes

- It has to be the main `racingj2` set (GQ888UAA). The other versions (`racingj2j` and the rest) have different files and won't work.
- `gq888ua_m48t58y.35d` is the board's settings chip. The game keeps your settings and course records in `m48t58.nv` beside it.

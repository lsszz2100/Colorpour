# Color Pour — Ball Sort Puzzle

**English** · [한국어](README.ko.md)

A casual ball-sorting puzzle you play offline. Line up four balls of the same colour in one tube to clear it.

- **Genre**: puzzle (ball / colour sorting)
- **Platform**: Android (`minSdk 24`, `targetSdk 35`)
- **Package**: `com.mrlee.colorpour`
- **Features**: 120 stages plus endless mode, undo / hint / extra tube, Web Audio sound and vibration, neon glass UI, fully offline (game data stays in device storage)

The game UI is in Korean.

## Structure

```
app/src/main/assets/        the game itself (HTML5 Canvas, no external libraries)
  index.html                screen / fonts / canvas
  game.js                   game engine, UI, ad bridge
  levels.js                 verified data for the 120 levels (output of the generator)
  fonts/                    Noto Sans KR subset (offline rendering)
app/src/main/java/com/mrlee/colorpour/MainActivity.kt
                            WebView host + AdMob (banner / interstitial / rewarded)
tools/gen_levels.py         level generation + solver verification (Python)
tools/make_graphics.py      store icon and feature graphic
tools/make_fonts.py         Korean font subset generation
tests/logic.test.js         headless game logic tests (node)
.github/workflows/release.yml  signed .aab build (GitHub Actions)
```

## Build

Both local builds and GitHub Actions need JDK 17 and Android SDK 35.

```bash
./gradlew bundleRelease      # signing is injected through environment variables
```

Environment variables (only for a signed local build):

```
KEYSTORE_PATH=/absolute/path/release.keystore
KEYSTORE_PASSWORD=...
KEY_ALIAS=colorpour
KEY_PASSWORD=...
```

> The signing key and passwords are never committed to the repository. On GitHub Actions they are passed only as the `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` secrets.

## Tests

```bash
node tests/logic.test.js          # all 120 levels solvable, pour rules, hint, undo, endless mode
python3 tools/gen_levels.py --levels 120   # regenerate levels (verifies every one is solvable)
```

## Ads

- Banner: fixed at the bottom (separate from the control UI)
- Interstitial: only when moving to the next level after a clear, at least 45 seconds apart
- Rewarded: refill undo or hint, add an empty tube — only when the player chooses to watch

## License

The game code is MIT licensed. For third-party resources such as fonts, see `THIRD_PARTY_LICENSES.md`.

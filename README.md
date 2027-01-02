# Cozy Janggi (쉼터 장기)

**English** | [한국어](README.ko.md) | [日本語](README.ja.md)

A 3D game of janggi, Korean chess, played on the wooden floor of a traditional Korean house. Free for Windows. In English, Japanese and Korean.

![A tour of Cozy Janggi: the title screen, a game, the garden, the coach, a puzzle and a game review](screenshots/en/play.gif)

**[Download Cozy Janggi](../../releases/latest)**

## Two visual styles

One game, two looks. Switch any time under **Visual style** in Settings, even in the middle of a game.

| Classic | Realistic |
|---|---|
| ![The title screen in the Classic style](screenshots/en/classic.png) | ![The title screen in the Realistic style](screenshots/en/realistic.png) |
| Bright and light. Good for integrated graphics or an older laptop | Real wood and paper in the evening sun. Good for a PC with a gaming graphics card |
| Around a GTX 1650 recommended | Around an RTX 3060 or RX 6600 recommended |

The game starts in Classic. The opponents, puzzles, review and everything else are the same in both.

If you played the separate Realistic preview, it is now a visual style of this game. The game offers to merge your previous records the first time it runs, and you can also do it later in Settings.

## What you can do

- **Play** : thirteen computer opponents, rated from 350 to 3140. The game suggests one that suits you, and offers handicap and timed games. The ratings are only meaningful inside this game.
- **Play with a coach** : when you make a big mistake, the coach explains why and lets you try again.
- **Review** : step through a finished game, see how your winning chances changed, and see better moves. Each move is also shown by its squares, like "H3 → H5".
- **Solve janggi puzzles** : 400 puzzles where you find the checkmate, from one move to five, in sets of twenty. The game tells you which one to solve next. In Korean they are called *bakbo* (박보).
- **Play with a friend** : connect two PCs with an invite code. This works best on the same Wi-Fi. Between different homes it may not work, depending on the router.
- **Learn** : learn how each piece moves and what it is for by playing the moves yourself.
- **Board coordinates** : the frame is marked A–I and 1–10, like a chessboard. A1 is always at your near left, whichever side you play. You can turn this off in Settings.
- **Read** : six old stories about janggi, and an illustrated glossary of janggi terms.

New to janggi? Start with **Learn janggi** on the title screen. The pieces keep their traditional Chinese characters, and the game writes them next to their English names, like 車 chariot, so you can pick them up as you play.

| Game review | Coach |
|---|---|
| ![The review screen with winning chances after each move](screenshots/en/review.png) | ![The coach explaining a big mistake](screenshots/en/coach.png) |

## Getting started

Choose one of the two files in [Releases](../../releases/latest).

| File | For |
|---|---|
| `CozyJanggi_v1.5_Setup.exe` | **Installer.** Adds the game to the Start menu. No administrator rights needed |
| `CozyJanggi_v1.5_Portable.zip` | **Portable.** Extract the zip first, then run `Cozy Janggi.exe` in the folder |

Both contain the same game and share the same records.

Windows may show a "Windows protected your PC" message the first time. It appears because this is a small free game without a code signing certificate. If you downloaded the file from this page, click **More info**, then **Run anyway**.

- Recommended: 64-bit Windows 10 or later, a graphics card like a GTX 1650, 8 GB of memory (Graphics: Normal). For Graphics: Fine or the Realistic style, a card like an RTX 3060 is best.
- Minimum: integrated graphics from around 2015 or later, 8 GB of memory (Graphics: Light). These are estimates made before testing on many PCs.
- The installed game starts in the language you pick in the installer. The portable one starts in Korean or Japanese on a Windows in that language, and in English on any other. You can change the language at the top of **Settings** (설정).
- The voices that call *janggun* (check) and *meonggun* (check answered) are in Korean, with a short English note on the screen. Saved game files use Korean notation.
- If the game feels slow, choose the Classic style and set **Graphics** to **Light** in Settings.
- Your rating and past games are kept in `%APPDATA%\Janggi3D`, so they stay when you update or uninstall the game. They do not move with the game folder if you copy it to another PC.
- Game files saved in v1.3 or later do not open in v1.2 or earlier. Files saved in earlier versions still open.
- The program file is now `Cozy Janggi.exe`. Windows may ask about network access once more when you play with a friend.

## Questions and problems

Please open an [issue](../../issues). English is welcome, and so are corrections if any of the English in the game sounds odd. Issues are public, so please check any log file before you attach it. Logs are in the `logs` folder next to the game, and contain your moves, errors, your Windows version and the name of your graphics card.

## On a phone or in a browser

Cozy Janggi runs only on Windows. On a phone or in a browser, you can play my [web janggi](https://korea-janggi.pages.dev), which supports seven languages. It is a **separate, simpler game**, not a web version of Cozy Janggi, so ratings and past games are not shared.

## How it was made

Hanrim planned the game and decided how it looks and works. The code and tests were made together with Claude, an AI by Anthropic. The background pictures were made with GPT, the garden and the wood and paper textures with Z-Image, and the voices are AI-generated.

## What is next

See the [changelog](CHANGELOG.md) for what has changed and the [roadmap](ROADMAP.md) for what is planned. Ideas and translation fixes are welcome in [issues](../../issues).

## Credits and license

© 2026–2027 Hanrim. All Rights Reserved.

Cozy Janggi is free to download and play. Reviews, screenshots, streams and gameplay videos are welcome.

Please do not modify, redistribute or sell the game without permission. To share it, link to this page instead of uploading the file again. The full terms are in [LICENSE](LICENSE).

The game's source code is not in this repository. The items below come under their own licenses, listed in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md).

- **Janggi engine** : [Fairy-Stockfish 14](https://github.com/fairy-stockfish/Fairy-Stockfish/tree/fairy_sf_14), GPLv3. It is unmodified and runs as a separate program. Its source code is available in Releases.
- **Game engine** : [Godot Engine 4.8](https://godotengine.org), MIT
- **Fonts** : Noto Serif KR, Noto Serif JP, Yuji Boku, SIL Open Font License 1.1
- **Music** : HEALING SOUND 417 HZ, sonorahealing (Pixabay)
- **Birdsong** : Forest Wind with Birds Singing, Eryliaa (Pixabay)
- **Voices** : TTS For Free

# Cozy Janggi (쉼터 장기)

[한국어](README.md) | **English**

A 3D game of janggi, Korean chess, played on the wooden floor of a traditional Korean house. Free for Windows, no installation needed.

> **Which janggi is for you?** The text and voices in this game are in Korean only.
>
> - **If you read Korean**, I recommend this one, Cozy Janggi. It has the coach, game review, 400 janggi puzzles and more opponents.
> - **If you would rather play in English**, try my [web janggi](https://korea-janggi.pages.dev). It is a separate, simpler game that runs in any browser, including on phones, and supports seven languages.

![A tour of Cozy Janggi: the title screen, a game, the coach, a puzzle and a game review](images/play.gif)

**[Download Cozy Janggi](../../releases/latest)**

## What you can do

- **Play** : thirteen computer opponents, rated from 350 to 3140. The game suggests one that suits you, and offers handicap and timed games. The ratings are only meaningful inside this game.
- **Play with a coach** : when you make a big mistake, the coach explains why and lets you try again.
- **Review** : step through a finished game, see how your winning chances changed, and see better moves.
- **Solve janggi puzzles** : 400 puzzles where you find the checkmate, from one move to five. In Korean they are called *bakbo* (박보).
- **Play with a friend** : connect two PCs with an invite code. This works best on the same Wi-Fi. Between different homes it may not work, depending on the router.
- **Learn** : learn how each piece moves and what it is for by playing the moves yourself.
- **Read** : six old stories about janggi, and an illustrated glossary of janggi terms.

## Getting started

1. Download `CozyJanggi_v1.0_NoInstall.zip` from [Releases](../../releases/latest).
2. **Extract the zip first.** The game does not run properly from inside the zip.
3. Run `쉼터 장기.exe` in the extracted folder.

Windows may show a "Windows protected your PC" message the first time. It appears because this is a small free game without a code signing certificate. If you downloaded the file from this page, click **More info**, then **Run anyway**.

The game needs 64-bit Windows.

## Questions and problems

Please open an [issue](../../issues). English is welcome. Issues are public, so please check any log file before you attach it: logs contain your moves, errors, your Windows version and the name of your graphics card.

## How it was made

Hanrim planned the game and decided how it looks and works. The code and tests were made together with Claude, an AI by Anthropic. The background pictures were made with GPT, and the voices are AI-generated.

## Credits and license

© 2026 Hanrim. Free for everyone to play.

You may not modify the game, publish it under another name, or sell it. To share it, please link to this page instead of uploading the file again.

This repository does not contain the game's source code. The items below come with the game under their own licenses.

- **Janggi engine** : [Fairy-Stockfish 14](https://github.com/fairy-stockfish/Fairy-Stockfish/tree/fairy_sf_14), GPLv3. It is unmodified and runs as a separate program. Its source code is available in Releases.
- **Game engine** : [Godot Engine 4.8](https://godotengine.org), MIT
- **Fonts** : Noto Serif KR, Yuji Boku, SIL Open Font License 1.1
- **Music** : HEALING SOUND 417 HZ, sonorahealing (Pixabay)
- **Birdsong** : Forest Wind with Birds Singing, Eryliaa (Pixabay)
- **Voices** : TTS For Free

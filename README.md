# Myna

Myna is a free Android keyboard you can talk to. Tap the bird, talk, and your phone turns your voice into text on its own, with no server in between.

Version 2.6.1. Android 9 or newer, 64-bit phones (arm64). There is also [Myna for Windows](#myna-for-windows).

![Myna's top row: menu, Meme Finder, clipboard, Vault and the bird](myna-2.6-top-row.png)

## What it does

**Voice typing**
- Tap the bird, talk, tap again: the text is typed. A small model adds punctuation and capitals, never changing a word.
- Doubled words and filler "like" are left out (the "like" rule has a switch).
- Add names in **Words**; Myna also learns from your fixes.

**Typing that feels like Gboard**
- Key sizes and touch areas match Gboard as measured on an emulator.
- Backspace after an autocorrect removes only the space and offers your word back.
- English and Hinglish dictionaries built in.

**Emoji and memes**
- Emoji search, and a mood emoji or meme in the strip. The mood is read on the phone by a small model.
- GIF and meme search is **off by default**.

**The Vault**
- IDs, documents, pictures, notes and passwords, encrypted (AES-256-GCM, key in the Android Keystore). Pin them to the keyboard; "Ask before pasting" needs your fingerprint or PIN first.

![A meme and two words in the suggestion strip](myna-2.6-meme-strip.png)
![The Vault in the keyboard](myna-2.6-vault-keyboard.png)
![The Vault tab in the app](myna-2.6-vault-app.png)

## Install

1. On your phone, download **[Myna.apk](https://github.com/aniketshaw748-hub/myna/releases/latest/download/Myna.apk)** (about 44 MB). Also at [getmyna.pages.dev](https://getmyna.pages.dev).
2. Open it. If Android asks, allow your browser or Files app to install apps ("Allow from this source").
3. Open Myna and follow the setup: download the models (about 800 MB, once, on Wi-Fi unless you allow mobile data), allow the microphone, turn on the Myna keyboard and pick it.

Myna updates itself after that.

## Privacy

- **Stays on the phone:** your voice, recordings, what you type, your words, the Vault.
- **GIF and meme search (off by default):** only the search words shown on screen go to [KLIPY](https://klipy.com). What you typed is never sent.
- **Anonymous usage counts** (on by default, off in Settings): never text or audio.
- **"Help make Myna better"** (off by default): shares dictations to train Myna; deletable from Settings.
- Models and updates download from Hugging Face.

Full details: [getmyna.pages.dev/privacy](https://getmyna.pages.dev/privacy).

## Myna for Windows

The same models on your PC: hold **Ctrl + Win**, talk, let go, and the text is pasted. Windows 10 or 11, 64-bit: [Myna-Setup.exe](https://getmyna.pages.dev/download/Myna-Setup.exe).

## The models

| Model | What it is | Size | Licence |
|---|---|---|---|
| Speech, Myna 4.5 | [NVIDIA Parakeet Unified EN 0.6B](https://huggingface.co/nvidia/parakeet-unified-en-0.6b), fine-tuned | 731 MB (Q8 GGUF) | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) |
| Punctuation ("polish") | [MiniLM-L12-H384](https://huggingface.co/microsoft/MiniLM-L12-H384-uncased) fine-tuned as a word tagger | 66 MB | base model MIT |
| Mood | [multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small) fine-tuned for 10 moods + "meme welcome" | 29 MB, inside the app | base model MIT |

Model files: [huggingface.co/aniketshaw06/voice-bubble-model](https://huggingface.co/aniketshaw06/voice-bubble-model). How they were trained and tested: [getmyna.pages.dev/research](https://getmyna.pages.dev/research/).

## Source code

GPL-3.0: [aniketshaw748-hub/myna-android](https://github.com/aniketshaw748-hub/myna-android) (branch `myna`; build notes in `MYNA.md`).

## Report a problem

Open an [issue](https://github.com/aniketshaw748-hub/myna/issues) with your phone model, Android version and Myna version. Never paste a password or Vault item into an issue.

## Credits

- Keyboard: [HeliBoard](https://github.com/HeliBorg/HeliBoard) (GPL-3.0), based on the Android Open Source Project keyboard (Apache-2.0).
- Speech engine: [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) (MIT).
- Speech model: a fine-tune of NVIDIA Parakeet. Licensed by NVIDIA Corporation under the NVIDIA Open Model License.
- Mood model base: multilingual-e5-small (MIT). Punctuation model base: MiniLM (MIT).
- GIFs and memes: [KLIPY](https://klipy.com).
- Windows app: grew out of [Handy](https://github.com/cjpais/Handy) by CJ Pais (MIT).
- Typeface: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) (SIL Open Font License).
- Dictionaries (shared under CC BY-SA 4.0): AOSP/HeliBoard lists, Leipzig Corpora Collection (CC BY 4.0), HermitDave FrequencyWords from OpenSubtitles (CC BY-SA 4.0), CMU Hinglish DoG (CC BY-SA 3.0), PHINC and HinGE (CC BY 4.0), Hinglish-TOP (Apache-2.0), Dakshina (CC BY-SA 4.0), Hinglish Everyday Conversations (MIT), Wikidata (CC0), GeoNames (CC BY 4.0), Wikipedia's list of common misspellings (CC BY-SA). Full list: [SOURCES.md](https://github.com/aniketshaw748-hub/myna-android/blob/myna/dictionaries/SOURCES.md).

Myna is free and non-profit for now.

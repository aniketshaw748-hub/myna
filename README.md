# Myna

A keyboard you can talk to. Tap the bird, talk, and Myna types it. Your voice is turned into text on your phone; nothing is sent anywhere unless you choose to share.

![The Myna keyboard: typing, listening, recent dictations, night look](keyboard.png)

## Get it

1. Download **Myna-2.4.apk** from the [latest release](https://github.com/aniketshaw748-hub/myna/releases/latest) on your Android phone.
2. Open it. If Android asks, allow your browser or Files app to install apps.
3. Open Myna and follow the three steps: download the speech model (about 730 MB, once, on Wi-Fi), allow the microphone, and turn on the Myna keyboard.

Android 9 or newer, 64-bit phones (arm64). The app updates itself after that.

## How it works

- The bird sits at the top right of the keyboard. Tap it and talk. Tap it again and your words are typed.
- Long-press the bird for your recent dictations. Tap one to type it again.
- It is a full keyboard too: suggestions, autocorrect, emoji, clipboard history, one-handed mode, day and night looks. English out of the box; Hinglish and more languages in Keyboard settings.
- **History** keeps every dictation with its recording. Tap one to copy it.
- **Words**: add names and terms Myna should spell your way.
- Prefer your current keyboard? Turn on the **floating bird** in Settings instead: a small bird beside any text box that does the same thing. (Payment apps often refuse to open while a floating helper like this is on. The keyboard has no such problem.)

![Myna's own screens](screens.png)

## Privacy

Speech is turned into text on your phone. History and recordings stay on your phone.
What you type on the keyboard stays on your phone too: the keyboard never sends it anywhere.
"Help make Myna better" is an optional choice, off by default. If you turn it on, the recordings and text of the
dictations you make from then on are shared on Wi-Fi to a private store used only to train Myna. You can turn it off
and delete everything you shared from Settings. Full details: [getmyna.pages.dev/privacy](https://getmyna.pages.dev/privacy).

## Source code

The app is open source under GPL-3.0: [aniketshaw748-hub/myna-android](https://github.com/aniketshaw748-hub/myna-android).
The speech model is separate and has its own licence (below).

## Credits

- Keyboard: built on [HeliBoard](https://github.com/HeliBorg/HeliBoard) (GPL-3.0), which is based on the Android Open Source Project keyboard.
- Speech model: a fine-tune of NVIDIA Parakeet. Licensed by NVIDIA Corporation under the
  [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/).
- Speech engine: [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) (MIT).
- Typeface: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) (SIL Open Font License).

Myna is free and non-profit for now.

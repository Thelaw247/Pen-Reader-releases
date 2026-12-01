# Pen Reader

Scan a printed line with a reading pen and hear it read aloud in a natural voice. Keep scanning while it reads: sentences wait their turn, and a sentence that spans two scans is joined before it is spoken.

Pen Reader is a small Windows app for people who find listening easier than reading print, including dyslexic readers. Most reading pens speak in a robotic voice and stop between lines. Pen Reader uses ElevenLabs voices instead and reads continuously, so your eyes can stay on the book.

![The reading page: the sentence being read is highlighted](screenshots/reading.png)

## Download

**[Download PenReader-Setup.exe from the latest release](https://github.com/Thelaw247/Pen-Reader-releases/releases/latest)** and run it.

It installs Pen Reader for your Windows account (no administrator password), adds it to the Start menu, and can put a shortcut on the desktop. Pen Reader itself needs nothing else, but your pen needs its own software (see below).

The installer is not code-signed, so Windows SmartScreen may say it is from an unknown publisher: choose **More info**, then **Run anyway**. On PCs with Smart App Control switched on, unsigned apps are blocked outright.

## What you need

| | What | Why |
| --- | --- | --- |
| Computer | Windows 10 or 11 | Pen Reader is a Windows app. |
| Pen | **PenPower WorldPenScan Go** | The pen Pen Reader is built and tested with. |
| Pen software | **ScanNote** for Windows, by PenPower, installed and running with the pen connected | The pen doesn't type on its own. ScanNote turns each scan into text and types it into the window in front. Pen Reader reads what arrives. **Without ScanNote, nothing happens when you scan.** |
| Voice | An **ElevenLabs** account and API key | ElevenLabs makes the voice. The free plan is enough to try it. |

**Other pens.** Any pen or tool that types text into the window in front, like a keyboard, should work, but only the WorldPenScan Go has been tested. You can also type or paste text into Pen Reader yourself, with no pen at all.

## Set up the pen (once)

1. **Install ScanNote for Windows.** It's PenPower's free app for the WorldPenScan Go. PenPower's [WorldPenScan Go help centre](https://penpower.zendesk.com/hc/en-us/categories/4402746022809-WorldPenScan-Go) has the download and its own guide, "How to use ScanNote?".
2. **Connect the pen to ScanNote.** Turn the pen on, switch on Bluetooth on your PC, open ScanNote and follow its steps to connect the pen.
3. **Let ScanNote type into other apps.** Choose ScanNote's option that sends scanned text straight into the app you're working in (PenPower explains it in "How to directly scan text to MS Word and other application software?").
4. **Test it without Pen Reader.** Open Notepad, click inside it and scan a line. If the words appear in Notepad, the pen is ready and Pen Reader will hear it too. If they don't, the problem is in ScanNote, not Pen Reader.

Keep ScanNote open (it can sit in the background) whenever you use Pen Reader.

## Your ElevenLabs key and its permissions

1. Sign in at [elevenlabs.io](https://elevenlabs.io) and open **Developers > API Keys**. Create a key.
2. If you restrict the key (recommended), turn on these permissions:

| Permission | Needed? | What it's for |
| --- | --- | --- |
| **Text to Speech: Access** | Required | Reading your scans aloud. Without it, Pen Reader can't speak. |
| **Voices: Read** | Recommended | Listing your voices and their free previews. Without it, you can still use a voice by pasting its ID. |
| **User: Read** | Optional | Showing your credit balance. Without it, Pen Reader still counts what it has spent. |

3. The first time you open Pen Reader, paste the key and press **Test voice**. A voice is filled in for you; you can pick another under **Voices** later.

## Windows permissions

- **No administrator password** is needed to install or run Pen Reader.
- **Bluetooth** must be on for the pen to reach ScanNote.
- **Pen Reader's window must be in front when you scan.** The pen types into whichever window is active, like a keyboard does.
- **Sound** plays on the Windows default output device.
- Pen Reader needs internet access to reach ElevenLabs. Nothing else is sent anywhere.

## What it does

- **Reads continuously.** Scans join a queue while the current sentence is still being spoken.
- **Reads whole sentences.** Printed lines end mid-sentence. Pen Reader joins them, and rejoins words hyphenated across lines, so the voice sounds natural.
- **Shows where you are.** The sentence being read is highlighted. Click any sentence to hear it again.
- **Needs no Enter key.** Anything the pen types is picked up by itself.
- **Lets you choose the voice.** Your ElevenLabs voices are listed with descriptions and free previews, most used first.
- **Is comfortable to read.** A cream page, dark (not black) text, generous spacing, six highlight colours, three fonts, adjustable size, and a warm dark theme.
- **Tracks your credits.** It shows your ElevenLabs balance and counts what it has spent itself. Sentences you have already heard are saved on your computer, so hearing them again is free.
- **Has a compact strip** that stays on top of other windows, beside your book.
- **Grows a plant.** A vine beside the page gains a leaf for every five new sentences you read that day. You can hide it.

| Empty page | Voices |
| --- | --- |
| ![Empty page with a greeting and three steps](screenshots/empty.png) | ![Voices shown as cards](screenshots/voices.png) |

| Evening theme | Compact strip |
| --- | --- |
| ![The warm dark theme](screenshots/reading-dark.png) | ![A small always-on-top strip](screenshots/compact.png) |

## Use

1. Open ScanNote (with the pen connected) and Pen Reader.
2. Click the Pen Reader window so it is in front. The pen types into whichever window is active.
3. Scan a line. Keep going while it reads.

| Shortcut | Does |
| --- | --- |
| Ctrl + Space | Pause or resume |
| Ctrl + Left | Back one sentence |
| Ctrl + R | Read this sentence again |
| Ctrl + Right | Skip this sentence |
| Ctrl + Up / Down | Faster / slower |
| Ctrl + M | Compact strip that stays on top |
| Ctrl + , | Settings |
| Ctrl + Shift + Backspace | Clear the page (asks first) |

Every shortcut uses Ctrl, so text from the pen can never set one off.

## Your key and your privacy

- Your API key is stored in Windows Credential Manager. It is never written to a file.
- The text you scan is sent to ElevenLabs to be turned into speech. Nothing is sent anywhere else, and there is no analytics or telemetry.
- Settings live in `%APPDATA%\PenReader\settings.json`. Saved audio lives in `%LOCALAPPDATA%\PenReader\cache` and can be cleared in Settings.
- ElevenLabs charges credits per character. Pen Reader shows what each session has used.

## If something goes wrong

| Problem | Try |
| --- | --- |
| The window doesn't open | Errors are written to `penreader.log` in `%LOCALAPPDATA%\PenReader`. |
| Nothing is read when you scan | Read the status line beside the play button. If it says "Click this window so your pen types here", another window was in front. If nothing arrives at all, check that ScanNote is open and the pen is connected, then do the Notepad test in [Set up the pen](#set-up-the-pen-once). |
| The credit meter is missing | Your API key is not allowed to read your balance. Edit the key in ElevenLabs and turn on **User: Read**. Pen Reader still counts what it spends. |
| The voice list is empty | Turn on **Voices: Read** for the key, or add a voice by pasting its ID. |
| No sound | Pen Reader uses the Windows default output device. |
| The first word is clipped on Bluetooth earbuds | That is the earbuds waking up. Pen Reader already sends a quarter-second of silence first. |

Found a bug or have an idea? [Open an issue](https://github.com/Thelaw247/Pen-Reader-releases/issues).

## About

Pen Reader is free to download and use. This repository holds the releases only; the source code is kept private.

Designed, directed and built by De Wet Luus, using AI-assisted development tools.

Fonts: Lexend and Atkinson Hyperlegible Next, both under the SIL Open Font License.

Pen Reader is an independent project. It is not affiliated with or endorsed by ElevenLabs or PenPower. Using it requires your own ElevenLabs account and is subject to their terms.

**P.S.** "This one is for you, brother. Your tools should feel like a superpower, not a pain point." *De Wet*

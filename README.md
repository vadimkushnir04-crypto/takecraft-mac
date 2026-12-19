**English** · [Русский](README_ru.md)

# Takecraft for Mac

**Takecraft is a video editor that lets AI put together the first cut.** Drop in an interview or a podcast. AI picks takes and arranges them on the timeline. Drag a cut yourself or type “Bring back the bear joke” in chat to see which line the model suggests restoring.

Takecraft gives AI editing tools that work directly on your timeline. One command can cut a whole run of retakes. That saves you the work of trimming each take and uses fewer tokens to describe the edit.

In a test, five consecutive takes repeated the same line as the final take. One command cut all five as a range and kept the same final take. That reduced the JSON commands from **105 to 31 tokens** (o200k_base). This count covers editing commands only. Total cost depends on the footage and the model. [How the edit works](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=en#tokens).

### [↓ Download Takecraft for Mac · ZIP](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/Takecraft-Mac-arm64.zip)

**Free · Apple Silicon · macOS 14 or later** · [Try the example](https://vadimkushnir04-crypto.github.io/takecraft-mac/?lang=en) · [Choose a model](START_HERE_en.md)

![Takecraft timeline](shot-en-editor.png)

## Shorts from an episode

AI suggests moments for vertical clips. Preview them in 9∶16 and choose what to keep.

![Shorts](shot-en-shorts.png)

## Install

1. Download the ZIP above and double-click to unpack it. Check the [SHA-256 checksum](https://github.com/vadimkushnir04-crypto/takecraft-mac/releases/latest/download/SHA256SUMS.txt).
2. Drag Takecraft.app to Applications and open it from there.
3. Choose **On This Mac** to set up a local model, or connect an assistant of your choice. See [Your first edit](START_HERE_en.md).

**Language.** On first launch the app uses Russian if macOS is set to Russian and English otherwise. In the Mac menu bar, open **Language** (Язык), choose **English** or **Русский**, and restart Takecraft. For English speech, use Whisper for transcription.

## Requirements

Takecraft runs on Macs with Apple Silicon and macOS 14 or later. The built-in MLX engine requires macOS 26.2 or later. Models are downloaded separately. Allow internet access and disk space on first use. Local editing works without a paid API key. External assistants require their own access and may charge for use.

This release has not been notarized by Apple. If macOS cannot verify the developer, check where you downloaded the archive and compare its checksum with the release. If you have doubts or the checksums differ, do not open it. See [Apple’s guidance for opening apps safely](https://support.apple.com/en-us/102445).

## Try a short recording

Record the same idea twice, leaving a short pause. Add the file and try this request.

> Keep the better take. Leave natural pauses and keep the beginning of each word intact.

Listen to the start and end of the phrase. Restore a removed section and try undo. Export and review a short MP4. Keep your original files if you want to continue editing with Premiere XML.

## Where your recording goes

Transcription and media processing run on your Mac. For editorial decisions, choose a local model or an external assistant. An external assistant receives your prompt and transcript, including details about spoken lines. Its pricing and privacy policy apply.

Editing and chat have separate settings. Both support the built-in model, MCP and **Custom API**. To use LM Studio as a server, open **Custom API** and pick a model from its list. Test the connection before starting a long edit. Chat requests to your server require confirmation.

[Choose and connect a model](START_HERE_en.md)

## Terms and components

You may install Takecraft for free and use it for personal and commercial editing. Takecraft’s own code is closed source. You must have the rights to footage, music, fonts and other material you use. Third-party components retain their own license terms.

In Finder, select Takecraft, choose **Show Package Contents**, and open `Contents/Resources`.

- `Fonts` contains font licenses.
- `Engine/Licenses` and the paths in `Engine/vendor-inventory.json` contain library licenses and notices.
- `Engine/tools/ffmpeg` contains separate [FFmpeg](https://ffmpeg.org/) and ffprobe tools licensed under GNU LGPL 2.1 or later. The `sources` subfolder contains the source archive, licenses and build commands. Takecraft’s terms do not restrict rights granted by those licenses.

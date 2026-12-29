# Ignis-AI-Harness
A local AI harness to run your models on your own hardware.
# Ignis

**Run AI bigger than your memory.**

Ignis runs large AI models on your own computer. It keeps the busy parts of a model in your graphics card and RAM, streams the rest from your SSD, and puts the model to work on your files, scripts, web research, pictures and video. No account, no subscription.

**[Download for Windows 11](https://github.com/ajaybich1703-cyber/Ignis-AI-Harness/raw/main/Ignis-Setup-2027.1.2.exe)** (version 2027.1.2, 20 MB)

## Downloads

| System | File | Needs |
|---|---|---|
| Windows | [Ignis-Setup-2027.1.2.exe](Ignis-Setup-2027.1.2.exe) | Windows 11, 64-bit |
| Mac (not yet tested on a real Mac) | [Ignis-2027.1.2.dmg](Ignis-2027.1.2.dmg) | macOS 13.3 or newer, Apple silicon or Intel |
| Ubuntu, Mint, Debian | [Ignis-2027.1.2.deb](Ignis-2027.1.2.deb) | Ubuntu 22.04+, Mint 21+ or Debian 12+, 64-bit Intel/AMD |
| Other Linux | [Ignis-2027.1.2.AppImage](Ignis-2027.1.2.AppImage) | WebKitGTK 4.1, 64-bit Intel/AMD |
| Source code | [Ignis-source-2027.1.2.zip](Ignis-source-2027.1.2.zip) | Build steps are in its README |

8 GB of RAM is enough for small models; 16 GB or more is better. A graphics card helps but isn't required. Models take from about 1 GB to over 30 GB of disk space.

## Install

**Windows:** run the installer and pick a folder. It needs no administrator rights. The installer isn't signed, so Windows may warn you: choose **More info**, then **Run anyway**.

**Mac:** open the `.dmg` and drag Ignis to Applications. The app isn't notarized by Apple, so macOS blocks the first launch. Allow it once in **System Settings → Privacy & Security → Open Anyway**.

**Ubuntu, Mint, Debian:**

```bash
sudo apt install ./Ignis-2027.1.2.deb
```

**Other Linux:**

```bash
chmod +x Ignis-2027.1.2.AppImage
./Ignis-2027.1.2.AppImage
```

Then open Ignis, let it download its engine and its own Python, and choose a model. The list marks the ones that suit your computer.

## What it does

- **Works as an agent:** runs PowerShell, cmd, bash and Python, searches the web, and splits big jobs between helpers. By default it asks before risky actions.
- **Handles documents:** reads PDF, Word, PowerPoint, Excel, scans and photos, and creates finished files.
- **Answers from a folder:** finds the matching passages and names the file and page.
- **Repeats a job in batches:** give one instruction for many files and get an Excel sheet back.
- **Makes pictures and video:** uses Stable Diffusion or FLUX models, with captions for videos.
- **Talks and listens:** dictation, hands-free voice chat, subtitles, and read-aloud in English and Vietnamese.
- **Uses the models you have:** finds GGUF models from LM Studio, Ollama, Jan and GPT4All, and searches Hugging Face.

## How it runs models larger than RAM

Mixture-of-experts models use a small core and only a few specialist parts for each word. Ignis reads the model file, places the core and as many specialists as fit in fast memory, and reads the others from the SSD when needed. Before loading, it shows where everything will go and the speed to expect.

This is slower than fitting the whole model in memory, so a fast SSD matters. Dense models that don't fit will run very slowly.

## Privacy

Models, chats and files stay on your computer. Ignis goes online to download models and tools, check for engine updates, and use the web when a job calls for it.

## Known limits

- Making images on Linux needs Ubuntu 24.04, Mint 22 or newer.
- Intel Macs run models on the processor only and can't make images.

## Check your download

SHA-256 of `Ignis-Setup-2027.1.2.exe`:

```text
26155c3b17b974d6ab973ca6008f2e09d449ebe0d616bfe266e217b84c96340a
```

In PowerShell:

```powershell
Get-FileHash .\Ignis-Setup-2027.1.2.exe
```

## Built with

[llama.cpp](https://github.com/ggml-org/llama.cpp), [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), [Piper](https://github.com/rhasspy/piper) and [Tauri](https://github.com/tauri-apps/tauri). The full list and licenses are in `THIRD-PARTY-NOTICES.md` inside the source zip.

## License

Copyright © 2026–2027 Ajay Gumma. Ignis is free software under the [GNU General Public License](LICENSE), version 3 or later. It comes with no warranty.

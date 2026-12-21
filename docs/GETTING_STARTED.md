# Getting started

## 1. Install
Download `YouTubeAIStudio-Setup-<version>.exe` from [Releases](../../../releases/latest) and run it.

- The app installs for **your Windows user**; no administrator rights are needed.
- The installer then runs a setup step that installs **Ollama** (runs AI models on your PC), **FFmpeg** (builds the video), a **Piper** voice and a starter AI model. It uses `winget` when available and otherwise downloads the official installers. This needs internet and can take several minutes. The log is saved to `%TEMP%\YouTubeAIStudio-setup.log`.
- Switches (for silent or customised installs): `/NOMODEL` skips the model download, `/NOPIPER` skips the Piper voice (Windows voices are used), `/ARABIC` also fetches an Arabic voice, `/VERYSILENT` for a silent install.

Your data lives in `%LocalAppData%\YouTubeAIStudio` and is **not** removed by uninstalling.

## 2. First start
Open the app and read **Start here**. Then:

1. **Preflight Check**: confirms Ollama, the model, FFmpeg and a voice are ready, and tells you how to fix anything that is not.
2. **AI Models**: shows installed models, recommends models that fit your PC's memory, and lets you download one. Choose the model used for topics, research, scripts and fact-checking.
3. **My Channels**: create a channel with its language, tone and rules.
4. **Settings / AI Providers** (optional): save keys for picture makers, stock media or web search. See [Configuration](CONFIGURATION.md).

## 3. Make your first video
Open **Automation**, pick the channel, choose a length (30 seconds to 60 minutes), a voice and, if you like, a topic of your own (otherwise an idea is chosen for you). Press start and watch the steps. When the run reaches **Review**, check the script (each sentence is marked as backed by a source or not), watch the preview and approve what you want.

## 4. Make it automatic
Open **Automation Schedule**: switch automation on for a channel, choose how often, the time, how many videos each time and the daily cap. While the app is open it makes the videos by itself, one at a time, and tells you when one is ready. See [Automation](AUTOMATION.md).

## 5. Upload (optional)
The **Publishing Center** prepares a folder with the video, subtitles, thumbnail, title, description with credits, tags and a checklist. Optional upload to YouTube is **private only** and needs your own Google sign-in ([Configuration](CONFIGURATION.md#youtube-upload-optional)).

## Uninstall
Use Windows **Installed apps**. To remove your data as well, delete `%LocalAppData%\YouTubeAIStudio`. Ollama and its models are separate programs and are removed separately.

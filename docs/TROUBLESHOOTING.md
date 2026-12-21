# Troubleshooting

Start with **Preflight Check** and **Logs and Diagnostics** in the app. They explain most problems in plain words.

| Message or symptom | What to do |
|---|---|
| Model not installed / Ollama not running | Start Ollama, then run `ollama pull <model>` or download the model on **AI Models**; press **Resume** |
| Slow generation | A larger model on a PC without a graphics card is slow. Use a shorter video, or choose a smaller model on **AI Models** |
| "No source text could be found" | Use a plainer topic (the name of the thing), or add your own sources or reference text |
| "The sources give only N usable facts" | Use a broader topic, add a reference text, or choose a shorter length |
| Piper voice "needs newer Piper" | Use the older voice files for Piper 2023.11.14, or switch to a Windows voice |
| "Choose a voice first" | Select a voice on the Automation page; a voice is required |
| Daily limit reached | Review what is waiting, try tomorrow, or raise the cap in **Automation Schedule** |
| Channel is paused | Resume the channel on **My Channels** |
| Video does not play in the review player | Some codecs are not supported by the built-in player: press **Open in player** |
| Pictures missing | No free picture was found or there is no internet: scenes use a plain background. Add pictures in **Storyboard** or switch on a picture maker |
| Windows SmartScreen warning at install | The installer may be unsigned. Verify the SHA-256 from the release notes, then choose *More info > Run anyway* if it matches |
| Antivirus flags a file | Rarely, packaged tools trigger false positives. Verify the hash and report it |
| Installer could not install Ollama or FFmpeg | See `%TEMP%\YouTubeAIStudio-setup.log`; install the tool from its official site and run **Preflight Check** again |

## Where things are
- App data, logs and keys: `%LocalAppData%\YouTubeAIStudio`
- Installer log: `%TEMP%\YouTubeAIStudio-setup.log`

## Reporting a problem
Open an [issue](../../../issues/new/choose) with the app version, what you did, and the relevant lines from **Logs and Diagnostics**. Remove keys and personal data first.

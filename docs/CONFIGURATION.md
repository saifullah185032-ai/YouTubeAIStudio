# Configuration

Everything works with **no keys**. Keys and extra tools only add options.

## AI models (text)
Text generation runs locally through **Ollama**; there is no cloud text model. On **AI Models** you can see installed models, download new ones and choose which model each task uses: topics, research, script, fact-check, SEO and translation.

| Model | Download | Memory needed (approx.) | Note |
|---|---|---|---|
| qwen2.5:1.5b | 1.0 GB | 3 GB | Testing only; often breaks the output format |
| llama3.2:3b | 2.0 GB | 4.5 GB | Fast, decent English |
| qwen2.5:3b | 1.9 GB | 4.5 GB | Good with many languages |
| gemma3:4b | 3.3 GB | 5.5 GB | Good quality for its size, multilingual |
| qwen2.5:7b | 4.7 GB | 8 GB | Better writing and format; slow on 8 GB PCs without a graphics card |
| llama3.1:8b | 4.9 GB | 9 GB | Strong English writing |
| gemma3:12b | 8.1 GB | 12 GB | High quality |
| qwen2.5:14b | 9.0 GB | 14 GB | Very good quality |
| qwen2.5:32b | 20 GB | 28 GB | Excellent quality |

Sizes are estimates. The page recommends models for your PC's memory.

**How the model is used**
- The model you chose is used. It is never swapped silently.
- A missing model stops the run immediately with instructions, instead of failing minutes later.
- Only after the chosen model really fails because it is too slow or runs out of memory does a run fall back to a smaller installed model, and it says so.
- A model that never starts answering, or stops answering, is given up after a few minutes and the step is tried again.

## Voices
| Voice | Cost | Notes |
|---|---|---|
| **Piper** | Free, local | Needs `piper.exe` and compatible voices (the installer sets up a starter voice). Some newer Piper voice files need a newer Piper than the one shipped; use the older voice copies if you see "needs newer Piper". |
| **Windows built-in voices** | Free, local | Work out of the box |

A voice is required for automatic runs. If the chosen voice fails during a run, another voice is used.

## Keys
Open **Settings** or **AI Providers**. Keys are stored **encrypted for your Windows user** and are never shown again in full. You can save **several keys per service** (separate them with `;`, a comma or a new line). When one key hits a limit it is rested for a while and the next key is used, so one empty quota does not stop a run.

| Service | Used for | Key needed? |
|---|---|---|
| Wikipedia, Wikimedia Commons, Openverse, NASA, Europe PMC | Sources and free pictures or clips | No |
| DuckDuckGo search, Pollinations | Web search, picture maker | Optional |
| Tavily, Brave Search | Better web search | Yes (free plans may exist) |
| Pexels, Pixabay | Stock pictures and clips | Yes (free) |
| Gemini, Hugging Face, Together AI, OpenAI, Cloudflare Workers AI, AI Horde | Optional AI picture makers | Most need a key |
| Google OAuth client | Optional YouTube upload | Yes, your own |

Free tiers and prices of third-party services change; check each provider.

## Picture makers (AI Providers)
For scenes with no free licensed picture, **Automatic** tries the makers you switched on, from the top, and the first one that is ready and works makes the picture. Reorder them with the arrows and test each one. Available makers include: your own pictures folder (any tool), **Stable Diffusion on this PC** (AUTOMATIC1111, Forge or SD.Next running with `--api` on `http://127.0.0.1:7860`), Cloudflare Workers AI, AI Horde, OpenAI image models, Pollinations, Gemini, Hugging Face and Together AI. A picture prompt leaves your PC only when an online maker is used.

## YouTube upload (optional)
1. In Google Cloud Console create a project, enable the YouTube Data API v3 and create an **OAuth client of type "Desktop app"**.
2. Paste the client ID and secret into the app (they are stored encrypted) or place the client file as the app asks, then press **Sign in**.
3. Uploads are always **private**, and the app passes a flag so realistic synthetic media can be disclosed in YouTube Studio.

Google may restrict videos uploaded through API projects that have not passed its compliance audit; check Google's current rules for your project.

## Data and backups
Everything lives in `%LocalAppData%\YouTubeAIStudio` (database, scripts, media, keys, logs). Deleted items wait 30 days in the **Data and Recycle Bin** and can be restored. Back up that folder to keep your work.

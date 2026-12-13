<p align="center"><img src="images/logo.png" width="110" alt=""></p>
<h1 align="center">Keyscribe</h1>
<p align="center">Highlight text in any Windows app, press a key, and it's rewritten in place.<br>Or press a key and just say it.</p>
<p align="center"><a href="../../releases/latest"><b>Download for Windows</b></a> &nbsp;·&nbsp; <a href="https://usmaaan.com/tools/keyscribe/"><b>See it in action</b></a></p>

<iframe width="560" height="315" src="https://www.youtube.com/embed/DfNHFBLLsjM?si=n5HIZCgTbwZItLHf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<p align="center"><a href="https://www.youtube.com/watch?v=DfNHFBLLsjM">Watch the video (47 seconds)</a></p>

![The quick keys for highlighted text, and voice typing](images/quick-keys.png)

## What it does

- **Write in any language, get clear English.** Roman Urdu, Urdu, Hindi, Spanish and more. Rough English gets tidied up too.
- **Change the tone.** Professional, casual or shorter, with one key.
- **Translate** into any language.
- **Voice typing.** Press `Ctrl+Alt+D`, speak, and press it again. Your words are typed at the cursor, cleaned up or exactly as you said them.
- **Reply and ask.** Highlight a message someone sent you to draft a reply, or to have it explained.
- **Your own commands**, such as `/email` or `/bullets`.

It works anywhere you can select and paste text: browsers, WhatsApp, Slack, Word, Outlook and more. If there's no text box to type into, the result is copied, and Keyscribe tells you to press `Ctrl+V` where you want it.

## Get started

1. Download the zip from [Releases](../../releases/latest).
2. Right-click it and choose **Extract All**. Don't run it from inside the zip.
3. Open the **Keyscribe** folder and double-click **Keyscribe.exe**.
4. Settings opens. Click **Get a free key** next to Groq, sign in, copy the key, and paste it in with **Add key**.

Now highlight some text and press `Ctrl+Shift+Space`.

Windows may say it **protected your PC**, because the app isn't signed with a paid certificate. Choose **More info**, then **Run anyway**. Only do this if you downloaded it from this page.

Keyscribe needs Windows 10 or 11. It runs in the tray next to the clock.

## Shortcuts

| Press | To |
| --- | --- |
| `Ctrl+Shift+Space` | Rewrite the highlighted text |
| `Ctrl+Alt+D` | Start and finish voice typing |
| `Ctrl` twice | Open the quick keys for highlighted text |
| `Ctrl+Alt+Space` | Say what to do with the text |
| `Ctrl+Alt+R` | Reply to a message, or ask about it |
| `Ctrl+Shift+/` | See every command |

You can change them all in **Settings > Shortcuts**.

## AI services

You use your own key, so you need one from any of these. If one is busy, the next one you have a key for takes over.

| Service | | Voice typing |
| --- | --- | --- |
| Groq | Free available | Yes |
| Gemini | Free available | Yes |
| OpenRouter | Free available, 50 requests a day | |
| ChatGPT | Paid | Yes |
| Claude | Paid | |
| DeepSeek | Paid | |
| Grok | Paid | |
| Mistral | Paid | |

Free use has limits, and the services can change them. A ChatGPT or Claude subscription doesn't include a key: those are billed separately.

![AI settings](images/ai.png)

## Your privacy

- The text you select and the speech you dictate go straight to the AI service you chose, not to us. If that one is busy, Keyscribe tries the next one you have a key for. Google says it may use what you send on its free plan to improve its products.
- Your recording is never saved on your PC.
- Your keys stay on your PC, in `%LOCALAPPDATA%\Keyscribe\.env`. That file isn't encrypted, so don't share it.
- There's no account, and Keyscribe collects nothing about you.

## Remove it

Switch off **Start with Windows** in Settings, choose **Quit** from the tray icon, then delete the Keyscribe folder, its Start menu shortcut and `%LOCALAPPDATA%\Keyscribe`.

## Licence

Copyright © 2026 UsmaanShafiq. All rights reserved.

Free to use, at home and at work. You may not sell it, change it, publish copies of it or present it as your own. See [LICENSE.txt](LICENSE.txt). Parts made by others are listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).

<p align="center">
  <a href="https://radegenstudios.com/Yuzu-Chan/"><img src="https://radegenstudios.com/Yuzu-Chan/share.png?v=2" alt="Yuzu" width="100%"></a>
</p>

<h1 align="center">Project Yuzu</h1>

<p align="center">A fox-girl AI VTuber who co-streams with you. She talks, listens, plays Minecraft, reads chat and remembers.</p>

<p align="center">
  [<a href="https://radegenstudios.com/Yuzu-Chan/">Website</a>] [<a href="https://radegenstudios.com/Yuzu-Chan/alpha/">Alpha access</a>] [<a href="https://github.com/reyshea/Project-Yuzu/releases">Patch notes</a>] [<a href="https://radegenstudios.com/dev-log/">Dev log</a>] [<a href="https://github.com/reyshea/Project-Yuzu/issues">Report a bug</a>]
</p>

<p align="center">
  <a href="https://github.com/reyshea/Project-Yuzu/releases"><img src="https://img.shields.io/github/v/release/reyshea/Project-Yuzu?include_prereleases&style=flat&label=version&labelColor=21140f&color=f58a24" alt="Latest version"></a>
  <a href="https://radegenstudios.com/Yuzu-Chan/alpha/"><img src="https://img.shields.io/badge/status-closed_alpha-a3460f?style=flat&labelColor=21140f" alt="Closed alpha"></a>
  <a href="https://www.youtube.com/@RadegenStudios"><img src="https://img.shields.io/badge/RadegenStudios-c4302b?style=flat&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://x.com/RadegenStudios"><img src="https://img.shields.io/badge/%40RadegenStudios-2d2e30?style=flat&logo=x&logoColor=white" alt="Twitter / X"></a>
</p>

<p align="center">
  <a href="https://radegenstudios.com/Yuzu-Chan/"><img src="images/button_windows.png" alt="Download for Windows 10/11" width="32%"></a>
  <a href="https://radegenstudios.com/Yuzu-Chan/alpha/"><img src="images/button_alpha.png" alt="Get alpha access" width="32%"></a>
  <a href="https://www.youtube.com/@RadegenStudios"><img src="images/button_youtube.png" alt="Watch on YouTube" width="32%"></a>
</p>

> Inspired by [Neuro-sama](https://www.youtube.com/@Neurosama)

> [!NOTE]
> Yuzu is in closed alpha, so the download needs a key from me. Read the [alpha page](https://radegenstudios.com/Yuzu-Chan/alpha/) and DM me on Discord to get one. She's free during the alpha.
>
> This repo is for patch notes and bug reports. The code is private.

When I stream, most of the time it's just me talking to chat. I wanted someone else in the room. Not a bot that says "thanks for the follow!" every five minutes, more like a friend on the couch who has opinions about the game and isn't afraid to tell me I'm bad at it.

So that's Yuzu. She can be wrong, dodge a question, go quiet for a bit, or roast me. She runs on your own PC with an app called the Desk, where you turn each part of her on and off.

> [!TIP]
> You don't have to stream. She's fine just hanging out while you play.

![Minecraft from Yuzu's view](images/minecraft.jpg)

<p align="center"><sub>Minecraft from Yuzu's view</sub></p>

## Latest updates

- [v0.24.13: Minecraft, soundboard, avatar moves, live subtitles](https://github.com/reyshea/Project-Yuzu/releases/tag/v0.24.13-alpha)
- [v0.24.9: first installer, setup wizard, in-app updates](https://github.com/reyshea/Project-Yuzu/releases/tag/v0.24.9-alpha)
- [All releases](https://github.com/reyshea/Project-Yuzu/releases)

## Current progress

Checked means it's in the version you can download. Unchecked means it's planned for the next update.

- [x] Brain
  - [x] Talks with you by voice
  - [x] Reads and answers Twitch chat
  - [x] Talks in your Discord server
    - [ ] Texts with you in Discord DMs
    - [ ] Joins your private and group calls
  - [x] Plays Minecraft (Java) as her own player
    - [x] Mines, builds, fights and sets her own goals
    - [x] Her view can go on stream through OBS
    - [ ] Talks later about what you did together
  - [x] Looks at your screen, if you let her
  - [x] Keeps her own opinions and grudges
  - [x] Asks later how things went, like a vet appointment you mentioned
  - [x] Keeps the stream going when you say "brb"
    - [ ] Host mode, where the whole stream is her show
  - [x] Memory
    - [x] Saved on your PC
    - [x] Names, running jokes and past streams
    - [x] Memory page to read and delete what she knows
- [x] Ears
  - [x] Push-to-talk, also with a controller
  - [x] Hands-free
  - [x] You can interrupt her
  - [x] Learns your voice
- [x] Mouth
  - [x] Free local voice on an NVIDIA card
  - [x] OpenAI voice
  - [x] Plainer free voice that needs no graphics card
  - [x] Soundboard with your own clips, and she decides when to use it
  - [x] Live subtitles for OBS
- [x] Body
  - [x] Works with VTube Studio
  - [x] Face, brows, ears and tail follow her mood
  - [x] Nods, tilts, bounces and uses your model's hotkeys
- [x] Twitch moderation
  - [x] Spam bots and copycat accounts
  - [x] Spoiler guard
  - [x] Timeouts and bans by voice
  - [x] Thanks for follows, subs, raids and bits
  - [x] Can run as only a mod bot
  - [ ] Word filter

## The Desk

![The Desk](images/desk.jpg)

<p align="center"><sub>My current build, with a sample chat</sub></p>

## What she can run on

Her brain works with your own key for:

- [x] [OpenAI](https://platform.openai.com/), which is what she's tuned on. Usually a few cents an hour of chatting.
- [x] [Anthropic Claude](https://www.anthropic.com/)
- [x] [Google Gemini](https://aistudio.google.com/)
- [x] [Groq](https://groq.com/)
- [x] [OpenRouter](https://openrouter.ai/)
- [x] [xAI Grok](https://x.ai/)

Or without one of those:

- [x] [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/), free on your own PC
- [x] [RunPod](https://www.runpod.io/), on a GPU you rent

## What you need

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Sound | A mic, and headphones so she doesn't hear herself |
| Space | About 20 GB |
| Graphics card | NVIDIA with 8 GB of video memory for the free local voice. AMD and Intel work with the other voices. |

Your settings, keys and her memories stay on your PC. What she hears and sees goes to the AI service you pick so she can answer.

> [!WARNING]
> She's unfinished. She'll mishear you, repeat herself and sometimes crash. If something breaks, [tell me here](https://github.com/reyshea/Project-Yuzu/issues).

---

<p align="center">Made by Hit (Reyshea) at <a href="https://radegenstudios.com/project-yuzu/">Radegen Studios</a></p>

# Yuzu VTuber AI

Personal AI co-host (“Yuzu”) for Twitch chat, Discord voice, mic conversation, screen vision, and TTS/RVC voice.
Currently built for the owner’s Windows PC. A more portable release may come later.


## New to the code? 

On release: Read docs/CODEMAP.md first — module map, spoken-reply flow, and “where to change what”.
Requirements


## Requirements

Python 3.12 for the bot (.venv); RVC often uses a separate 3.12 env (see RVC_* paths in config.py)

Windows recommended for full runtime (VB-CABLE, mic/desktop loopback, RVC paths, Tk UI)

ffmpeg on PATH or configured in config.py

Local RVC CLI install (paths in config.py)
API keys in a .env file next to the scripts.(Exe release will streamline this)

-Note this is an update page, real repo is private until beta release-


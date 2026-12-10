# Simply AI

**Local AI on your Windows PC.** Simply AI Chat is a chat app that works with your files, folders, tools and MCP
servers. Behind it, one shared model hub picks the AI models that suit your PC, downloads and checks them, and runs
them for every application on the PC. Nothing has to leave your PC. You can add cloud models (Claude, OpenAI,
Gemini, GitHub Copilot and others) when you want them.

## Download

**[Download Simply AI for Windows (64-bit)](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest/download/SimplyAI-win64.msi)**

Latest version: **0.1.3**. No account is needed to download.
[All versions and release notes](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases).

**Needs:** Windows 10 or 11, 64-bit. A graphics card (NVIDIA, AMD or Intel) makes the models much faster, but it
is not required. The models themselves are downloaded after installing. They take from a few hundred MB to many
GB, and Simply AI suggests the ones that fit your PC.

![Simply AI Chat's New chat screen: chats grouped by project, the message box, and suggestions under it](images/new-chat.png)

## Simply AI Chat

A chat window for the models on your PC, and for cloud models if you add them.

- **Auto mode** picks a model for each message (code, writing, maths, other languages, images) from what is
  installed and how it runs on your PC.
- **Rich answers:** code you can copy, save or run in a sandbox, tables, maths, diagrams and live previews.
- **Works in a folder:** the assistant can read, search, write and edit files and run commands there, asking you
  first, with *Undo*.
- **Projects:** chats are grouped by folder, and a folder can have its own instructions and reference files.
- **Your material:** files, images, whole folders, zips, Word and PDF documents, and document libraries the model
  searches and cites.
- **MCP servers and skills:** GitHub, Linear, Notion, Sentry, Hugging Face and more, set up in a click.
- **Voice:** speak your messages, and hear answers read aloud.

![An answer in Simply AI Chat with code, a table, a diagram and maths](images/simplyai-chat.png)

All the settings are in one window:

![The Settings window, on the page for setting up MCP servers](images/settings-mcp.png)

## Simply AI Manager

An icon in the notification area that runs the Simply AI service, and a window to choose and download models.

![The tray menu: open the manager, start, stop or restart the service, start with Windows](images/tray-menu.png)

- **Suggests models for your PC**, from its graphics card, memory and disk, for everything or for one task, and
  says why.
- **Downloads are safe and polite:** they are checked before use, continue after an interruption or a restart, can
  be paused at any time, and wait while you are busy with other work, on a low battery or on a metered connection.
- **One copy of each model** for every application on the PC, including models that other apps already
  downloaded.

![The Manager's list of models: size, how each runs on this PC, its speed, and what it is suggested for](images/manager-models.png)

Pick a task to see the models Simply AI recommends for it, and the reasons:

![Models suggested for one task, with the recommended one marked](images/manager-suggestions.png)

**Browse Hugging Face** finds more models and shows which ones run on your PC:

![The Hugging Face browser: models, their sizes and which versions run on this PC](images/hf-browser.png)

**Share models on your network**, so that other PCs can use this PC's models, or use the models of another PC:

![The network settings: share this PC's models, or use a Simply AI on another PC](images/manager-network.png)

## Installing

1. [Download the installer](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest/download/SimplyAI-win64.msi)
   and double-click it.
2. Windows may show *Windows protected your PC*, because the installer is not code-signed yet. Click
   **More info**, then **Run anyway**.
3. Follow the setup pages. At the end, Simply AI Manager starts and suggests models for your PC.

It installs for every user of the PC in `C:\Program Files\Simply AI`, with Start menu shortcuts and a desktop
shortcut for Simply AI Chat. A newer version installs over an older one. Your models and settings are kept when you
upgrade or uninstall.

**For IT administrators:** silent install from an administrator prompt:

```
msiexec /i SimplyAI-win64.msi /qn /norestart
```

`INSTALLFOLDER="D:\Apps\Simply AI"` installs somewhere else, and `DESKTOPSHORTCUT=0` leaves out the desktop
shortcut. To uninstall silently, use `msiexec /x SimplyAI-win64.msi /qn /norestart`.

**Checking the download:** every file on the releases page has a `.sha256` file next to it. In PowerShell,
`Get-FileHash SimplyAI-win64.msi` should show the same value.

## For developers

Each release also has `SimplyAI-<version>-win64.zip`, the Simply AI SDK: a DLL with a C interface and a C++14
wrapper, the service with an OpenAI-compatible API on `127.0.0.1`, and CMake support
(`find_package(SimplyAI CONFIG)`).

## Licence

Simply AI is released under the MIT licence. It includes llama.cpp and other open-source components under their
own licences. AI models come with their own licences, which the Manager shows for each model.

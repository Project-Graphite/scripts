<p align="center"><img src=".images/icon.png" width="96" alt="scripts"></p>

<h1 align="center">scripts</h1>

<p align="center">Small Windows scripts that fix one annoying thing each and don't need a repository of their own.</p>

| Script | What it does |
| :--- | :--- |
| [Sonar Volume Guard](sonar-volume-guard) | Keeps chosen apps muted on SteelSeries Sonar's output devices, and holds chosen microphones at a fixed level |

## Sonar Volume Guard

![The Sonar Volume Guard window, drawn with example apps and devices](.images/sonar-volume-guard.svg)

I'd set my microphone where I wanted it, get on a call, and the app would helpfully change it for me. I couldn't find a
setting in Windows that told it to leave my microphone alone, so I wrote a small program that puts the volume right
back.

It's for PCs with SteelSeries Sonar. Pick the microphones that call apps shouldn't touch and the level to keep them at.
It also does the opposite job: pick the apps that should stay silent on Sonar's output devices, and it holds them at 0.
Until you change it, that's Discord on Sonar's Microphone and Stream devices.

```mermaid
flowchart LR
    Run["Run Sonar Volume Guard.cmd"] --> Window[Pick apps, devices and microphones]
    Window -->|Save and run at startup| Watcher[Hidden watcher]
    Watcher -->|every 3 seconds| Mute[Checked apps at 0 volume]
    Watcher -->|10 times a second| Hold[Checked microphones held at your level]
```

**Use it:** double-click `Sonar Volume Guard.cmd`, check what you want, then press **Save and run at
startup**. It copies itself to `%LOCALAPPDATA%\SonarVolumeGuard`, adds a shortcut to your Startup folder
and starts watching straight away. Run the file again to change the lists, or press **Remove** to
uninstall. Apps it muted stay muted until you raise them in the volume mixer.

Needs Windows with Windows PowerShell 5.1. Nothing to install.

---

Part of [Project Graphite](https://project-graphite.com).

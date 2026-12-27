<p align="center"><img src=".images/icon.png" width="96" alt="scripts"></p>

<h1 align="center">scripts</h1>

<p align="center">Small Windows scripts for everyday tasks.</p>

| Script | What it does |
| :--- | :--- |
| [Sonar Volume Guard](sonar-volume-guard) | Keeps chosen apps muted on SteelSeries Sonar's output devices, and holds chosen microphones at a fixed level |

## Sonar Volume Guard

![The Sonar Volume Guard window, drawn with example apps and devices](.images/sonar-volume-guard.svg)

Sonar Volume Guard keeps your microphone at the level you choose, even when a call app changes it. It requires SteelSeries Sonar.

You can also keep selected apps muted on Sonar output devices. By default, it mutes Discord on Sonar's Microphone and Stream devices.

```mermaid
flowchart LR
    Run["Run Sonar Volume Guard.cmd"] --> Window[Pick apps, devices and microphones]
    Window -->|Save and run at startup| Watcher[Hidden watcher]
    Watcher -->|every 3 seconds| Mute[Checked apps at 0 volume]
    Watcher -->|10 times a second| Hold[Checked microphones held at your level]
```

**Use it:** double-click `Sonar Volume Guard.cmd`, choose your apps and devices, then press **Save and run at startup**. The script copies itself to `%LOCALAPPDATA%\SonarVolumeGuard`, adds a Startup shortcut and starts monitoring immediately.

Run the file again to change your choices or press **Remove** to uninstall. Muted apps stay muted until you raise their volume in the volume mixer.

Needs Windows with Windows PowerShell 5.1. Nothing to install.

---

Part of [Project Graphite](https://project-graphite.com).

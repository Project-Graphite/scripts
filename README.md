# Scripts

Small single-file scripts that don't need a repository of their own. Each one lives in its own folder.

| Script | What it does |
| :--- | :--- |
| [Sonar Volume Guard](sonar-volume-guard) | Keeps chosen apps muted on SteelSeries Sonar's output devices, and holds chosen microphones at a fixed level |

## Sonar Volume Guard

![The Sonar Volume Guard window, drawn with example apps and devices](.images/sonar-volume-guard.svg)

A Windows script for PCs that use SteelSeries Sonar. Pick the apps that should stay silent on Sonar's
output devices (Discord by default, on Sonar's Microphone and Stream devices). Then pick the
microphones that call apps should not be able to turn down, and the level to keep them at.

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

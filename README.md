<p align="center"><img src="assets/icon.png" width="112" alt="CMac icon"></p>

<h1 align="center">CMac</h1>
<p align="center"><b>Uninstall a Mac app, down to the roots.</b><br>
Swift · SwiftUI · macOS 13 or later</p>

<p align="center"><img src="promo.gif" width="720" alt="CMac promo"></p>

> 🇮🇩 Aplikasi macOS untuk menghapus aplikasi beserta sisa filenya. Semua dipindahkan ke Trash, jadi masih bisa dikembalikan.

## About

Dragging an app to the Trash leaves caches, preferences, containers and
background services behind. CMac lists them next to the app, shows how much
space they take, and moves the ones you tick to the Trash.

## Features

- Finds apps in `/Applications` and `~/Applications`
- Finds related files in `~/Library` and `/Library` by bundle identifier
- Leaves name-only matches and shared group containers unticked
- Never lists Apple apps; asks for the administrator password only for system files
- Nothing is deleted permanently
- Overview with donut charts by type and by app, free disk space, and last opened dates

## Screenshots

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Not covered

Installer receipts, login items added in System Settings, system extensions,
Homebrew records, and leftovers of apps removed earlier.

## Availability

Download [CMac.dmg](CMac.dmg) (version 1.1.0, Apple silicon and Intel), open it and drag CMac to Applications.

The app is not notarized by Apple, so macOS blocks the first launch. Open System Settings, Privacy & Security, and choose Open Anyway.

## Source code

The code lives in a private repository. Access can be arranged on request.

<p><img src="assets/source/private-repo.png" width="720" alt="Private source repository on GitHub"></p>

## Author

**Alvin Ahmad** · [github.com/qalvinahmad](https://github.com/qalvinahmad)

<p align="center">
  <img src="assets/icon.png" alt="Virtual Master Icon" width="96" />
</p>

# Virtual Master v3.0 (Android APK)

[Tiếng Việt](README.md)

Android APK packaged from HTML/JS (`virtual master.html`), simulating a virtual machine launcher with 4 system apps, a 50-app Play Store catalog, `localStorage` persistence, and Three.js mini 3D scenes (with Canvas 2D fallback).

## Key Structure

* `virtual master.html`: VM launcher, create/delete virtual machines (`Android 7.1.2`, `9.0`, `12.0`), desktop, floating ball, and 54 interactive apps.
* `assets/icon.png`: App icon.
* `*.png`: App icons in the root folder (`ICON_DIR = './'`).

## Build & Run

* Package `virtual master.html` + `.png` assets using an HTML-to-APK tool.
* Virtual machines, installed apps, notes, chats, and streaks are stored locally in `localStorage` (`vm_master_v3_50apps_full_v1`).

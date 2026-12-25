<div align="center">

# ⚡ Apex FOV Manager — Field of View & Sensitivity Toolkit

### ⚡ PowerShell Quick Install

[**Open Apex FOV Manager →**](https://Gopalchalak.github.io/apex-fov-manager/)

[![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-6366f1?style=for-the-badge&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Apex FOV Manager keeps every Apex Legends setting in one tidy place: field of view, mouse sensitivity, ADS multipliers, DPI and resolution. Preview the exact visual effect of each change before you launch the game, then save profiles for different setups and monitors.

## 🖥 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the setup
- **Privileges:** standard user

## Features

**Find your true FOV.** Compare horizontal and vertical field of view across resolutions and aspect ratios, and see how each setting changes the on-screen scope.

**Dial sensitivity in one pass.** Adjust hipfire, ADS and per-scope multipliers together, with a live eDPI readout and a clear conversion for your mouse DPI.

**Preview before you apply.** An interactive viewport shows how your chosen FOV frames the scene, so you can pick a setup that feels fast without feeling distorted.

**Save profiles per setup.** Keep separate profiles for home, tournament and laptop play. Switch between them in one click and export a clean settings summary.

**Measure your aim baseline.** Built-in tracking and flick tests give you a quick score for each profile so you can compare setups with numbers instead of guesswork.

## Highlights

- **FOV calculator** — Compare horizontal and vertical field of view
- **Sensitivity panel** — Hipfire, ADS and per-scope multipliers
- **Scope preview** — See how a setting frames the scene
- **Profile manager** — Save and switch setups instantly
- **Aim baseline** — Tracking and flick test scores

## Tech Stack

Apex FOV Manager is built on a modern, performance-first foundation chosen for one reason: your tools should feel instant the moment you open them. Every layer of the stack is tuned for fast lookups, smooth rendering, and an interface that stays out of the way of the work.

**Frontend.** A crisp React and TypeScript interface styled with Tailwind CSS. Vite delivers fast iteration and compact production assets.

**Backend.** A Node.js Express service exposes profile storage, FOV calculations and sensitivity conversion endpoints with input validation.

**Data layer.** PostgreSQL keeps saved profiles and test history, while Redis caches frequently used weapon and scope multipliers.

**Visualization.** Interactive canvas views and simple charts preview FOV framing and tracking consistency without heavy dependencies.

**Deployment.** Docker-based builds and a CI workflow run checks and tests on every change before shipping a fresh release.

Every choice in this stack serves the same goal: a tool that feels as sharp as the game it measures.

## FAQ

**Do I need an account?** No. Profiles and test history are stored locally, so you can start tuning your setup immediately.

**Does it change my game files automatically?** It prepares a clean settings summary and profile you can apply yourself, keeping full control over every value.

**Is this affiliated with Respawn?** No. Apex FOV Manager is an independent project and is not endorsed by or affiliated with Respawn Entertainment.

**Which resolutions are supported?** Any 16:9, 16:10, 21:9 or 4:3 resolution. The preview updates its layout so you can compare aspect ratios.

**Can I save different profiles?** Yes. Keep separate profiles for different mice, DPI values, monitors and play styles.

**What does it cost?** Nothing. Every calculator, profile slot and aim test is included for free.

**Does it include aim tests?** Yes. Tracking and flick tests give you a quick baseline score for every profile you create.

**Something looks off — what do I do?** Double-check your resolution and DPI values, then open an issue with a screenshot and the profile details.

## License

Apex FOV Manager is released under the MIT License, giving you the freedom to use, modify, and distribute the software for both personal and commercial projects. The full license text is included in the repository so you always know exactly where you stand.

In practice, that means you can run it locally, tailor it to your own workflow, or build on top of it without asking permission first. Attribution is appreciated, and keeping the original license notice intact helps the project keep growing.

This project is provided as-is, without warranty of any kind, express or implied. The maintainers are not liable for any claims, damages, or other liability arising from its use.

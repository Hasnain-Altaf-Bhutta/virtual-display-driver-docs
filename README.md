<div align="center">

# Virtual Display Driver

**Educational guide and reference notes for virtual display setups on Windows**

![Guide](https://img.shields.io/badge/Guide-Unofficial-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows-informational)

</div>

---

A virtual display driver creates a software-defined monitor, so a PC can render resolutions and refresh rates without a physical screen plugged in. Common use cases include headless servers, game streaming with Sunshine/Moonlight, VR desktop views and multi-monitor remote work.

> **Unofficial guide repository:** This repository is an independent guide maintained for learning purposes. It is not affiliated with the original developers or trademark owners. For full guides and updates, visit [Virtual Display Driver](https://virtualdisplaydriver.com/).

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Start](#quick-start)
- [How to Use](#how-to-use)
- [Documentation](#documentation)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Links](#links)
- [Disclaimer](#disclaimer)

## Overview

A virtual display driver creates a software-defined monitor, so a PC can render resolutions and refresh rates without a physical screen plugged in. Common use cases include headless servers, game streaming with Sunshine/Moonlight, VR desktop views and multi-monitor remote work.

## Features

- Headless PC setups without a physical monitor
- Custom resolutions and refresh rates for streaming
- Works alongside Sunshine/Moonlight game streaming
- Useful for VR desktops and remote work
- Verification checklists for clean installs

## Quick Start

1. Use a supported 64-bit Windows build with Administrator privileges.
2. Install the virtual display adapter and confirm it appears in Device Manager.
3. Set your resolution and refresh rate in Windows Display Settings.
4. Confirm the GPU rendering your virtual display session.

Full details are in the [Installation Guide](docs/installation.md).

## How to Use

- Set the virtual display as Primary or Extended, depending on your streaming setup.
- Match the virtual display resolution to your streaming client.
- Use clean screenshots from your own system when documenting issues.

See the [Usage Guide](docs/usage.md) for more detail.

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | Step-by-step setup |
| [Usage](docs/usage.md) | Everyday use and tips |
| [FAQ](docs/faq.md) | Common questions, answered |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |

## FAQ

**Why use a virtual display?**
It lets a headless or streaming PC render at the resolution and refresh rate your client needs.

**Which resolutions can I use?**
Common modes include 1920x1080 @ 60Hz and 2560x1440 @ 120Hz, subject to your GPU and driver.

**Where are the full guides?**
Step-by-step walkthroughs are maintained on the website below.

More answers are in the [FAQ](docs/faq.md).

## Troubleshooting

- **Black screen on stream:** Check the virtual display is set as Primary or Extended cleanly and matches the encoder resolution.
- **Custom resolution missing:** Re-check configuration syntax, remove trailing spaces, and restart the adapter in Device Manager.
- **Driver signature warning:** Only use clean, verified driver packages and review Windows security prompts carefully.
- **Cursor stuck or wrong scaling:** Align Windows DPI scaling between the virtual display and your client device.

## Links

- [Virtual Display Driver](https://virtualdisplaydriver.com/) — guide website

## Disclaimer

This is an independent educational guide. All trademarks and software belong to their respective owners. Always download software from official sources and follow the applicable terms and local laws.

# Virtual Display Driver — Educational Guide & Reference Notes

Technical documentation, configuration checklists, and troubleshooting notes for **Virtual Display Driver (VDD)** setups on Windows. Full walkthroughs and updated guides are hosted at [virtualdisplaydriver.com](https://virtualdisplaydriver.com/).

## Overview

A virtual display driver creates a software-defined monitor so a PC can render resolutions and refresh rates without a physical screen plugged in. Common use cases include headless servers, game streaming (Sunshine/Moonlight), VR desktop views, and multi-monitor remote work.

This repository keeps concise, educational reference notes and verification steps. For detailed setup guides, resolution tables, and troubleshooting articles, visit [virtualdisplaydriver.com](https://virtualdisplaydriver.com/).

## Clean Visual Standards

All screenshots inside `docs/screenshots/` follow strict documentation rules:
- Captured directly from clean local test systems.
- Free of external watermarks, third-party site names, competitor logos, or unrelated browser bars.
- Cropped strictly to the relevant Windows settings panel, Device Manager entry, or display output.

### Included Visuals

- `docs/screenshots/vdd-device-manager-status.webp` — Virtual display adapter status under Device Manager.
- `docs/screenshots/vdd-resolution-settings.webp` — Custom resolution and scaling options in Windows Display Settings.
- `docs/screenshots/vdd-refresh-rate-check.webp` — Active refresh rate and adapter properties verification.

## Basic Setup & Verification Checklist

1. **Check Windows Architecture & Permissions:** Confirm you are running a supported 64-bit Windows build with Administrator privileges before installing or testing display adapters.
2. **Verify Adapter Installation:** Open Device Manager → **Display adapters** and confirm the virtual display adapter shows as active without a yellow warning icon (Code 39 or Code 43).
3. **Set Resolution & Refresh Rate:** Go to Windows **Display Settings** → **Advanced display** and select a supported mode (for example, `1920x1080 @ 60Hz` or `2560x1440 @ 120Hz`) before enabling higher custom modes.
4. **Confirm GPU Assignment:** On dual-GPU systems (integrated + dedicated), verify that the intended GPU is rendering the virtual display session for smooth streaming performance.

## Common Issues & Quick Fixes

- **Black Screen or No Signal on Stream:** Check that the virtual display is set as **Primary** or **Extended** cleanly and matches the encoder resolution of your streaming client.
- **Custom Resolution Missing:** Re-check the configuration file syntax, verify there are no trailing spaces or invalid refresh rates, and restart the display adapter from Device Manager.
- **Driver Signature Warning:** Only use clean, verified driver packages and review Windows security prompts carefully before proceeding.
- **Cursor Stuck or Wrong Scaling:** Align Windows DPI scaling (`100%` or `125%`) between the virtual display and your client device.

## Documentation & Attribution

- Full educational guides and troubleshooting notes: [https://virtualdisplaydriver.com/](https://virtualdisplaydriver.com/)
- Note: This repository provides independent educational documentation and verification notes. All trademarks and upstream open-source driver code belong to their respective maintainers.

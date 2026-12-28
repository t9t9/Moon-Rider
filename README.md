# Moon Rider

**[Play in your browser](https://t9t9.github.io/Moon-Rider/)** · [Mobile edition](https://t9t9.github.io/Moon-Rider/mobile.html) · [Watch or download the 30-second trailer](https://github.com/t9t9/Moon-Rider/releases/tag/v1.1) · [MP4 · 1080p60](https://github.com/t9t9/Moon-Rider/releases/download/v1.1/Moon-Rider-30s-FHD60-v2.mp4)

Two rivals, three crater jumps and 3.2 km of lunar rock stand between you and the finish gate at Tycho Base. Take the inside line through the canyon, then save enough boost to clear the rim.

<a href="https://t9t9.github.io/Moon-Rider/"><img src="preview.gif" width="800" height="450" alt="Moon Rider gameplay showing a close pass, the cockpit, a rocket-assisted jump and a dusty landing"></a>

## The race

The play link automatically opens the compact edition on phones and tablets. For a specific build, choose [desktop](https://t9t9.github.io/Moon-Rider/desktop.html) or [mobile](https://t9t9.github.io/Moon-Rider/mobile.html).

You start at the back of a three-rover grid. The orange gates mark the route through Tycho Canyon. Blue lightning cells recharge your rockets, but chasing one can leave you out of position for the next ramp. Line up early and aim for the middle of the landing zone. A precise touchdown puts extra charge back in the battery.

Switch into the cockpit to judge the gap between rivals. After the finish, watch your best passes and landings from new angles, save a photo or export a slow-motion highlight reel with music and engine sound. MP4 export requires browser support for H.264 and AAC encoding.

## Controls

| Action | Keyboard |
| --- | --- |
| Start or race again | Enter |
| Accelerate | W or ↑ |
| Steer | A / D or ← / → |
| Brake | S or ↓ |
| Boost | Shift or Space |
| Cycle chase, wide and cockpit views | C |
| Pause or resume | Esc or P |
| Restart | R |
| Mute | M |

On touchscreens the rover accelerates automatically. Steer with your left thumb and brake or boost with your right. Select **ENGLISH** or **한국어** on the title screen.

## Seven moments from Tycho Canyon

Click any image to open the full 1920 × 1080 capture.

[![Launching between two rivals under the orange gate](screenshots/01-launch.jpg)](screenshots/01-launch.jpg)

| A wheel-to-wheel pass | Closing in from the cockpit |
| --- | --- |
| [![The white and yellow rovers racing side by side](screenshots/02-close-pass.jpg)](screenshots/02-close-pass.jpg) | [![Gloved hands steering past the blue rover](screenshots/03-cockpit.jpg)](screenshots/03-cockpit.jpg) |
| **Lunar gravel on touchdown** | **Full boost up the ramp** |
| [![Dust and gravel thrown from the rear tire](screenshots/04-ejecta.jpg)](screenshots/04-ejecta.jpg) | [![Twin blue-white rocket plumes on the approach to the ramp](screenshots/05-boost.jpg)](screenshots/05-boost.jpg) |
| **Over the crater** | **The final straight** |
| [![A side view of the rover in flight above the crater](screenshots/06-crater.jpg)](screenshots/06-crater.jpg) | [![The illuminated finish gate at Tycho Base](screenshots/07-finish.jpg)](screenshots/07-finish.jpg) |

## Behind the wheel

Moon Rider is a single-player arcade racer with two computer-controlled rivals. The rover, pilot and cockpit were modeled in Blender. A 120 Hz WebAssembly simulation drives the race, and Three.js renders the canyon with WebGPU and WGSL or WebGL 2. The replay system records vehicle motion so the camera can move independently of the original drive.

The mobile edition uses lighter models and textures and prepares terrain in 96 m sections. Start with **AUTO** graphics quality and select **PERF** for a lower rendering load.

## Offline play

Download [index.html](https://github.com/t9t9/Moon-Rider/releases/download/v1.1/index.html) for the full build or [mobile.html](https://github.com/t9t9/Moon-Rider/releases/download/v1.1/mobile.html) for the compact build. Open the file in a browser that allows local HTML games. Each file includes the game, assets and soundtrack. No server or installation is required.

This repository contains the playable builds, preview and screenshots. The [release](https://github.com/t9t9/Moon-Rider/releases/tag/v1.1) includes the full 30-second trailer with stereo sound. See [Credits](CREDITS.md) for attribution and third-party notices.

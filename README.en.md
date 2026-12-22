# LapLoupe

LapLoupe is an app for analyzing track driving recorded with GPS loggers such as DigSpice. Overlay a best lap with another lap to compare braking points and corner-exit speeds alongside onboard video.

[Try it in your browser](https://oud0n.github.io/laploupe/) · [Download](#download) · [User guide](https://oud0n.github.io/laploupe/help/?lang=en) · [日本語](README.md)

## Screenshots

| Compare driving lines and speed by lap | Edit the gauges overlaid on onboard video |
| --- | --- |
| ![Lap comparison](public/help/img/d2/desktop-en-2.webp) | ![Gauge layout editor](public/help/img/f1/desktop-en-1.webp) |

## Main features

- **Lap comparison** — Overlay up to four laps' driving lines and speed graphs to identify where the time gap grows.
- **Corner analysis** — Compare speed and braking through each corner, and see longitudinal and lateral G in graphs.
- **Onboard video** — Synchronize video with a driving log and follow track position and speed alongside the footage.
- **Video export** — Choose gauges such as speed and G, arrange them as you like, and save them in your video.
- **Lap timer** — See the gap to your best lap while driving and hear the time announced each lap.
- **Library** — Store driving logs and videos together and revisit past runs.
- **Log conversion** — Export driving logs in formats including GPX, NMEA, CSV, VBO and KML.

## Supported devices and formats

The desktop app can import driving logs from DigSpice IV over USB. The iPhone and iPad lap timer supports the device's GPS, DigSpice, RaceBox and Drogger.

| Log type | Supported input formats |
| --- | --- |
| DigSpice | .bnx4, .bon4, .binx, .bon, .dtb |
| AiM | .xrk, .xrz, CSV |
| RaceChrono / MoTeC | CSV |
| Garmin and others | FIT, TCX |
| iRacing | .ibt |
| Other | GPX, NMEA, VBO, CSV with latitude and longitude |

## Download

| Platform | Download |
| --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6826272937) |
| Mac (Apple silicon) and Windows (x64) | [GitHub Releases](https://github.com/oud0n/laploupe/releases/latest) |
| Android (beta) | [Download the APK from GitHub Releases](https://github.com/oud0n/laploupe/releases) |
| Browser (Chrome, Edge) | [Run without installation](https://oud0n.github.io/laploupe/) |

The browser version supports log analysis, conversion, and logger configuration. Use an app version for onboard-video synchronization and export.

## User guide

The [user guide](https://oud0n.github.io/laploupe/help/?lang=en) describes how to use LapLoupe on each device, with screenshots.

[Compare laps](https://oud0n.github.io/laploupe/help/d2-compare.html?lang=en) · [Synchronize video and logs](https://oud0n.github.io/laploupe/help/e2-sync.html?lang=en) · [Export video with gauges](https://oud0n.github.io/laploupe/help/e4-export.html?lang=en)

- [Use DigSpice on a Mac (Japanese)](https://oud0n.github.io/laploupe/digspice-mac.html)
- [Overlay gauges on onboard video](https://oud0n.github.io/laploupe/dashware-mac.en.html)
- [Analyze AiM and RaceStudio logs](https://oud0n.github.io/laploupe/racestudio-mac.en.html)
- [Compare driving logs and laps](https://oud0n.github.io/laploupe/track-analyzer-mac.en.html)
- [Time laps on iPhone](https://oud0n.github.io/laploupe/help/b1-timer.html?lang=en&device=iphone)
- [Connect a GPS logger over Bluetooth](https://oud0n.github.io/laploupe/help/a3-devices.html?lang=en&device=iphone)
- [Create a gymkhana course](https://oud0n.github.io/laploupe/help/i1-course.html?lang=en&device=iphone)

## Bugs and suggestions

Please use [GitHub Issues](https://github.com/oud0n/laploupe/issues). When reporting an issue, include your device, OS, app version, and the steps that led to it.

## Support development

You can support development through [LapLoupe Development Support on BOOTH](https://oud0n.booth.pm/items/9330371).

## License

LapLoupe 2.0 and later, as well as exported videos, images, and analysis results, may be used commercially. Redistribution of the app itself is prohibited. [Full Terms of Use (Japanese)](LICENSE)

LapLoupe is an unofficial app and is not affiliated with any GPS logger manufacturer.

# Rangewise for Excel on Mac

Monte Carlo simulation, forecasting, optimization and about 150 analysis tools inside Excel for Mac. Everything
runs on your Mac; nothing is sent anywhere unless you turn on update checks. Up to version 1.3.2 it was called Stochast.

**[Download page](https://joserbo97.github.io/stochast-releases/)** · [All versions](https://github.com/joserbo97/stochast-releases/releases) ·
[Help and feedback](https://github.com/joserbo97/stochast-releases/issues) · [Privacy](https://joserbo97.github.io/stochast-releases/privacy.html)

This repository holds the download page and the installers. To install, download the package for your Mac's chip from the
latest release (`Rangewise-<version>-apple-silicon.pkg` or `Rangewise-<version>-intel.pkg`) and open it; to remove Rangewise, open `Uninstall-Rangewise.pkg`. Each release lists the installers'
SHA-256 so you can check your download:

```bash
shasum -a 256 ~/Downloads/Rangewise-*.pkg
```

Needs macOS 13.5 or later (Apple silicon or Intel; so far tested on Apple silicon only) and Excel for Microsoft 365, version 16.50 or later. The installer
is not yet signed by Apple, so macOS asks you to allow it once under System Settings › Privacy & Security ›
**Open Anyway**.

© 2026 Soulbridge Corp. See [LICENSE](LICENSE), which also lists the third-party software included. Rangewise is not
made or endorsed by Microsoft.

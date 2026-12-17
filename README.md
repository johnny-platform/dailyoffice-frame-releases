# Daily Office Frame — firmware releases

Compiled firmware for an e-ink frame that shows the Daily Office from the
Book of Common Prayer (2019), Anglican Church in North America, using the
[dailyoffice2019.com](https://www.dailyoffice2019.com) API.

This repository holds only signed release binaries (see Releases). Frames
check here nightly and install a newer release when its signature matches
the key built into them. The source code is kept separately.

Hardware: ESP32-S3 (16 MB flash, 8 MB PSRAM), Waveshare 7.5" e-Paper V2,
MAX98357A amplifier, EC11 rotary encoder.

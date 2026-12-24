# Videos for the BMW CIC iDrive

Watch your own videos on the factory iDrive screen of a BMW with the CIC HIGH head unit
(about 2009–2013), played from a USB stick in the glovebox. No extra box or dongle, and nothing
in the car is opened or permanently changed.

By Kaminski. Built on [AAPlugin](https://github.com/josemalm32/bmw-cic-androidauto) by josemalm32.

## What it does
- A **Videos** entry under CD/Multimedia. Plug in a stick with a `Videos` folder and the list opens by itself.
- Full-screen playback on the iDrive with sound through the car's speakers.
- Controller: push = pause/play, turn = 10 s per click, push left/right = −/+60 s, push up/down =
  picture size. Steering-wheel up/down buttons skip ±30 s.
- A time bar with the title at the bottom of the screen.
- Each video resumes where you left off, even after the car is turned off.
- Picture sizes: Fit, Fill, Stretch, 16:9.

## Tested on
**2011 X5 (E70 LCI), iDrive software HmiMain B1107-501-1121A.** It should work on other CIC HIGH
cars, but none has been tested yet. The installer checks your iDrive's video chip software and
won't change a version it doesn't know. The steering-wheel buttons only work on iDrive versions
the plugin knows. Reports from other cars are welcome
in Issues.

## Install
1. Download `Videos-<version>-usb.zip` from [Releases](../../releases).
2. Extract everything to the root of an empty FAT32 USB stick.
3. With the iDrive running, plug the stick into the glovebox USB. An install screen shows,
   then the iDrive restarts (about a minute).

To update, do the same with a newer zip.

## Uninstall
1. Download `Videos-<version>-uninstall-usb.zip` from [Releases](../../releases).
2. Extract everything to the root of an empty FAT32 USB stick (not your install stick).
3. With the iDrive running, plug it into the glovebox USB. A screen shows the steps, then the
   iDrive restarts (about a minute). Leave the stick in until it restarts.

It removes only Videos. Everything else on the iDrive, including the community CarPlay, stays
as it is. The report is `AAUNINSTALL.TXT` on the stick.

## Your videos
The iDrive's video chip only plays one format: H.264 (Main, no B-frames) up to 720×480 with
AAC stereo sound, in an MP4. Most videos need converting first, and the converter does it for you
(Mac and Windows, free, uses ffmpeg). It's in the `Converter` folder of the zip, and also on its
own as `Videos-Converter-<version>.zip` in [Releases](../../releases). Steps are in its
`HOW-TO-CONVERT.txt`.

Put the converted files in a `Videos` folder on a FAT32 stick (4 GB per file at most, up to
64 videos).

## Safety
Video plays whether the car is parked or moving. **Don't watch while driving.** In most places
it's illegal for the driver to have video in view. Use it while parked, or for passengers
where the law allows.

## License
Free for noncommercial use: [PolyForm Noncommercial 1.0.0](LICENSE.md).
Required Notice: Copyright (c) 2026 josemalm32 (https://github.com/josemalm32).
Videos add-on and converter: Copyright (c) 2026 Kaminski. Selling it, or devices or install
services that include it, needs written permission from josemalm32.
This project contains no BMW software. Use at your own risk.

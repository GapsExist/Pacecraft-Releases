# Pacecraft

**On-screen overlays for iRacing, on your monitor, your stream and in VR.**

Pacecraft is a free Windows app, currently in beta. It reads live data from the sim and shows it in clear overlays while you drive: who is around you, how your lap is going, how much fuel you need and when to pit.

## [Download the latest beta](../../releases)

Download the file ending in **-beta.zip**, under **Assets**. You don't need the "Source code" files: they only hold this page.

## What it does

More than 60 overlays, each with its own look and settings:

- **Timing:** lap delta, sectors, mini sectors, lap times and reference laps
- **Racing:** relatives, standings, race battle, overtaking aids, blind spot alert and radar
- **Track:** track maps, corner names and a corner-by-corner map
- **Car:** pedal and steering traces, shift lights, RPM, G-force, tyres, car balance and damage
- **Fuel and pits:** fuel calculator, pit speed, pit timers, and a race strategy planner that can set up your stops if you ask it to
- **Race control:** flags, penalties, incidents and weather

You can also:

- Make **layouts** for different cars, series and session types, and Pacecraft picks the right one
- Place overlays **in your VR headset** by looking at them
- Add overlays to **OBS** for streaming
- Control Pacecraft with keys or **wheel buttons**
- Have it open by itself when you start an iRacing session

Pacecraft is made to be light on your PC. Overlays update at most 60 times a second, with a 30 option for slower PCs, and only the monitor or VR overlays you are using run.

## What you need

- Windows 11 (Windows 10 should work, but hasn't been tested)
- iRacing, in borderless or windowed mode
- For VR: iRacing started in OpenXR mode. So far it has only been tried on a Pimax Dream Air.

Other sims are planned.

## Getting started

1. Download the zip and unzip the whole folder somewhere you will keep it. Don't run Pacecraft from inside the zip.
2. Open the folder and double-click **Pacecraft**.
3. Windows may warn about an "unknown publisher", because the beta isn't signed yet. Choose **More info**, then **Run anyway**.
4. Start iRacing. Your overlays appear once you are in a session.

You start with five overlays. Add more on the **Layouts** page, and drag them into place while they are unlocked. **Ctrl + Shift + F9** locks and unlocks them. Track maps draw themselves after your first clean lap of each track.

## Good to know

- **Each beta has an end date**, shown on the Home page. After that, download a newer one here.
- **Your settings and laps stay on your PC.** Settings are in `Documents\Pacecraft`. Pacecraft has no account and doesn't send your data anywhere.
- **It doesn't change iRacing's files.** It only sends commands to iRacing, for your pit stops, if you set up the race strategy planner.

## Found a problem?

Open an [issue](../../issues) and say what you were doing, which car and track, and what you expected. If you can, attach `pacecraft.log` from `Documents\Pacecraft`, saved before you start Pacecraft again. Issues are public, so read through the log first.

## Legal

© 2026 Pacecraft. All rights reserved. The beta is free to use for testing; please share a link to this page rather than the file. It is provided as it is, without any warranty. Licences for the open-source parts are in the `Licences` folder of the download.

Pacecraft is not affiliated with or endorsed by iRacing. iRacing® is a registered trademark of iRacing.com Motorsport Simulations, LLC. Car maker names and logos are trademarks of their owners and only show which maker built each car.

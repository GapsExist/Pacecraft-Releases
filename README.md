# Pacecraft

**Overlays, telemetry analysis and coaching for iRacing, on your monitor, your stream and in VR.**

Pacecraft is a free Windows app, currently in beta. While you drive, it shows live information in clear overlays: who is around you, how your lap is going, how much fuel you need and when to pit. Afterwards, it helps you get faster: compare your laps, see how consistent you are, and get coaching on what to work on next.

## [Download the latest beta](../../releases)

Under **Assets**, download **Pacecraft-Setup-…-beta.exe** and run it. You don't need the "Source code" files: they only hold this page.

## What it does

### Overlays

77 overlays, each with its own look and settings:

- **Timing:** lap delta bars and traces, sectors, mini sectors, lap times, lap timer and reference laps
- **Racing:** relatives, standings, race battle, overtaking aids, faster-class warning, blind spot alert and radar
- **Track:** track maps, corner names and a corner-by-corner delta map
- **Car:** pedal and steering traces, shift and RPM lights, G-force, tyres and brakes, hybrid energy, car balance and damage
- **Fuel and pits:** fuel calculator and warning, pit speed, pit timers, pit loss, and a race strategy planner that can set up your stops if you ask it to
- **Race control:** flags, penalties, incidents and weather
- **Coaching:** a summary after each lap, a cue as you leave each corner, and braking and throttle points from your reference lap
- **Pitwall:** a full-screen race engineer view for a second monitor

### Analysis and coaching

- **Telemetry comparison:** put up to three laps side by side, with charts, a track map, corners, sectors and a 3D track showing car balance, ABS and traction control
- **Consistency assessment:** a score for how steady your laps are, the corners that vary most, and how you compare with other drivers in your iRating band
- **Coaching:** your typical lap against your best, corner by corner, with the time there is to gain, how the car behaved, your brake and throttle technique, and the one or two things to work on first. It also tracks how you are getting on over your sessions, and the habits that keep coming up across all your cars and tracks
- Every lap is recorded in detail and kept on your PC. You can share a lap as a file with a friend

### Also

- Make **layouts** for different cars, classes, series and session types, and Pacecraft picks the right one
- **Leagues and driver tags:** your own league classes and colours, and tags for drivers you race with
- Place overlays **in your VR headset**, and have them show only when you look at them
- Add overlays to **OBS** for streaming
- Control Pacecraft with keys or **wheel buttons**, including a rotary switch on your wheel
- Have it open by itself when you start iRacing
- **Update and restart** from inside the app when a new version is out

Pacecraft is made to be light on your PC. Each overlay only updates as often as it needs to (smooth graphics up to 60 times a second, tables and information less often), with a 30 a second option for slower PCs, and only the overlays you are using run.

## What you need

- Windows 11 (Windows 10 should work, but hasn't been tested)
- iRacing, in borderless or windowed mode
- For VR: iRacing started in OpenXR mode. So far it has been tried on a Pimax Dream Air and on a Meta Quest 3 through Virtual Desktop.

Other sims are planned.

## Getting started

1. Download **Pacecraft-Setup-…-beta.exe** and double-click it.
2. Windows may say "Windows protected your PC", because the beta isn't signed yet. Choose **More info**, then **Run anyway**.
3. Choose where to install it and which shortcuts you want. It installs just for you, so it doesn't need administrator rights.
4. Start iRacing. Your overlays appear once you are in a session.

You start with five overlays. Add more on the **Layouts** page, and drag them into place while they are unlocked. **Ctrl + Shift + F9** locks and unlocks them. Track maps draw themselves after your first clean lap of each track.

To remove Pacecraft, use **Settings > Apps > Installed apps** in Windows. You can keep your settings and laps, or remove everything.

**Prefer not to install?** The **Pacecraft-…-beta.zip** has the same app in a folder: unzip the whole folder and double-click **Pacecraft**. A zip copy stays a zip copy when it updates. To change to the installed version later, run the installer the same way.

**Coming from the 0.0.1 beta?** Quit it, run the installer, open Pacecraft once, then delete the old 0.0.1 folder. Your settings and laps in `Documents\Pacecraft` stay where they are. From 0.0.2 on, **Update and restart** in Settings, About keeps you up to date.

## Good to know

- **Each beta has an end date**, shown on the Home page. After that, update from inside the app or download a newer one here.
- **Your settings and laps stay on your PC**, in `Documents\Pacecraft`, with a daily backup. Pacecraft has no account of its own and doesn't send your data anywhere, apart from the services you choose to connect.
- **It doesn't change iRacing's files.** It only sends commands to iRacing, for your pit stops, if you set up the race strategy planner.

## Found a problem?

In Pacecraft, go to **Settings > About > Report a problem**. It saves a report file (with names taken out) and opens Pacecraft's [Discord](https://discord.gg/TYWfK6kyW2). Post in **#bug-reports**: say what happened and what you expected, and attach the file. You can also open an [issue](../../issues) here; issues are public, so read through the file first.

## Legal

© 2026 Gaps Exist. All rights reserved. The beta is free to use for your own sim racing, and you are welcome to show it in videos and streams. Please share an invite to [Pacecraft's Discord](https://discord.gg/TYWfK6kyW2) rather than the file. Pacecraft may not be copied, changed, passed on, decompiled or reverse engineered, except where the law gives you that right. It is provided as it is, without any warranty. Licences for the open-source parts are in the `Licences` folder of the download.

Pacecraft is not affiliated with or endorsed by iRacing or Garage 61. iRacing® is a registered trademark of iRacing.com Motorsport Simulations, LLC. Garage 61 is a trademark of its owner. Car maker names and logos are trademarks of their owners and only show which maker built each car.

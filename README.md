<p align="center">
  <img src="docs/images/hero.png" alt="WarRig for OrcaSlicer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/RuntimeRangerVS/WarRigOrcaslicerPlugin/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/RuntimeRangerVS/WarRigOrcaslicerPlugin?label=download&color=ff7a12"></a>
  <img alt="Plugin" src="https://img.shields.io/badge/plugin-1.8.6-ff7a12">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2%20%2F%20Q2C-ff7a12">
  <img alt="OrcaSlicer" src="https://img.shields.io/badge/OrcaSlicer-2.5%20or%20newer-555">
  <img alt="WarRig" src="https://img.shields.io/badge/WarRig-V1.5-555">
  <img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-555">
</p>

# WarRig for OrcaSlicer

Every option of the [WarRig Firmware Mod](https://github.com/RuntimeRangerVS/WarRig-Firmware-QidiQ2-) inside
OrcaSlicer, for the QIDI Q2 and Q2C: a **WarRig** tab with the live print, objects and BOX, and a **WarRig panel** in
Prepare for the choices of a single print. Settings are shared with the printer screen and WarRig Companion.

> **Unofficial.** Not made, endorsed or supported by QIDI or the OrcaSlicer team. Use it at your own risk - see the
> [Disclaimer](#disclaimer). On a printer without WarRig, or on the stock screen, the plugin changes nothing.

## What's new in 1.8.6

- **Material Z offsets** (Before print) - PLA, PETG, TPU, ABS / ASA and PA / PC each have their own, and you can add
  others such as PLA Silk or PETG-CF. Added to the plate's offset at print start; the first material of the print
  counts. Needs print macros 109 (on the printer: Settings > Updates > Re-install print macros).
- **Plate Z offsets** are now limited to -0.2 to +0.2 mm, like the printer screen (was 0.5). If you set a plate beyond
  that before, check it: the old value stays saved until you change it.

## Install

You need a Q2 or Q2C with the newest WarRig, OrcaSlicer 2.5 or newer, and both on the same home network.

1. Download **WarRig_OrcaPlugin.zip** (plugin 1.8.6) from the
   [latest release](https://github.com/RuntimeRangerVS/WarRigOrcaslicerPlugin/releases/latest)
   or [here](download/WarRig_OrcaPlugin.zip).
2. In OrcaSlicer: **Plugins** > **Install local plugin**, pick the zip. Or unzip it so the `WarRig` folder is in
   `%APPDATA%\OrcaSlicer\orca_plugins\`.
3. Start OrcaSlicer and say **Yes** when it asks for access. No WarRig tab? Switch the plugin on in the Plugins window.
4. **Connect:** Wi-Fi icon next to the printer in Prepare > **Octo/Klipper** > the printer's address, for example
   `192.168.0.66`.
5. **Access code on?** Type it in WarRig > Plugin settings > **Access code**.
6. **Set up:** WarRig > Plugin settings > **Set up** adds the start G-code, the WR plate, the print start step and
   object labels to your profiles. Save a built-in profile as your own first.

The plugin looks for a new release once a day and asks before installing it.

## The WarRig tab

<p align="center"><img src="docs/images/overview.png" alt="Overview" width="100%"></p>

| Page | What's on it |
|---|---|
| **Overview** | The print with Pause and Stop, objects map with speed and Skip, temperatures, BOX and EXT spool, last print, health report |
| **Before print** | Build plate, bed mesh and map, Z tilt, keep filament in head, faster and anti-ooze start, preheat, heat soak, Z offsets per plate and material |
| **During print** | Quiet mode, runout sensor, power-loss resume, TPU speed, timelapse, chamber pre-heat, pause at layer, measured PA |
| **After print** | Filament in head, light off, clean air, auto power off, part ready alert |
| **Filament & BOX** | Slots and grams left, spool assignments, Sync from box, feed, pull back, eject, purge per material, Spoolman |
| **Presets & night mode** | Preheat presets, night mode, drying on the bed |
| **System** | Board fan, filament & movement, sounds, backups, tuning results, maintenance |
| **Air system** | Air modes, live fan speeds, polar cooler |
| **History** | Last prints and totals |

On a Q2C, which has no chamber heater, the chamber options are hidden.

<details>
<summary><b>More pictures</b></summary>

| | |
|---|---|
| **Before print**<br><img src="docs/images/print_start.png" alt="Before print"> | **During print**<br><img src="docs/images/printing_after.png" alt="During print"> |
| **After print**<br><img src="docs/images/after_print.png" alt="After print"> | **Filament & BOX**<br><img src="docs/images/filament_box.png" alt="Filament and BOX"> |
| **Presets & night mode**<br><img src="docs/images/presets_night.png" alt="Presets and night mode"> | **System**<br><img src="docs/images/system.png" alt="System"> |
| **Air system**<br><img src="docs/images/air_system.png" alt="Air system"> | **History**<br><img src="docs/images/history.png" alt="History"> |
| **Plugin settings**<br><img src="docs/images/plugin_settings.png" alt="Plugin settings"> | |

</details>

## The WarRig panel

Press **Open the WarRig panel in Prepare** on the Overview, then go to Prepare. It shows what the next print will use,
and lets you pick for **this print only**: bed mesh, Z tilt, reload filament, after the print, polar cooler and the BOX
slot for each colour. With no slot picked, filament 1 prints from S1, 2 from S2 and so on.

The choices are written into the file when you slice, so they also work from a USB stick. After the start, the printer
reports what it really used: green when it matches, amber with the reason when it doesn't.

<details>
<summary><b>Picture of the panel</b></summary>
<p align="center"><img src="docs/images/panel.png" alt="WarRig panel" width="300"></p>
</details>

## Safety

- Everything is locked when the printer isn't running WarRig or is on the stock screen.
- System switches only change while the printer is idle. Anything that restarts Klipper asks first.
- Skip an object asks first and can't be undone for that print. Stop asks twice.
- Temperatures are held to the printer's own limits. Only home network and Tailscale addresses are accepted.

## Help

<details>
<summary><b>Common questions</b></summary>

- **OrcaSlicer asks for an access code to connect** - that window is for other printer brands. Use **Octo/Klipper**.
- **"Access code needed"** - type the printer's code (Settings > Network on the printer) in Plugin settings.
- **"Restart OrcaSlicer once"** - access to the printer was refused. Restart OrcaSlicer and say yes.
- **"The printer is on the stock screen"** - switch WarRig back on at the printer. The tab unlocks in about a minute.
- **"Filament box stopped" (or another part)** - the printer stopped itself to be safe. Check the message first, then
  press **Restart the printer**.
- **The panel doesn't open** - it's in the Prepare tab. OrcaSlicer hides plugin panels on other tabs.
- **Sync from box doesn't change the filaments** - run it from **Plugins > WarRig sync filaments from box**. Check the
  colours in Prepare afterwards: OrcaSlicer can't set them from a plugin yet.

</details>

<details>
<summary><b>How it talks to the printer</b></summary>
<p align="center"><img src="docs/images/ecosystem.png" alt="How the plugin talks to the printer" width="100%"></p>

The printer is the hub. The plugin uses WarRig Link (records in the printer's own Moonraker database) and Klipper's
saved variables, the same as the printer screen and WarRig Companion. No extra service is needed.

</details>

## License

Free software under the **GNU AGPL v3.0**, the same licence as OrcaSlicer. If you share a changed version, it must stay
under the same licence with its source. See [LICENSE](LICENSE).

## Disclaimer

WarRig for OrcaSlicer is an unofficial plugin. It is not made, endorsed or supported by QIDI or by the OrcaSlicer
team. QIDI and OrcaSlicer are the names of their owners.

**Use it at your own risk.** The plugin is provided "as is", without warranty of any kind. The developer takes no
responsibility for any damage to your printer, its parts, the build plate, filament, prints, your computer or anything
else, or for failed prints, lost data or any other loss, however it happens. It changes how your printer starts and
runs prints - check your settings before printing and don't leave a print unattended. Using it may affect your
warranty with QIDI.

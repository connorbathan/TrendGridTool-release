# Trend Grid Tool

A Windows desktop tool for **Siemens Desigo CC** sites. It shows which points are trended and which aren't, lets you filter and multi-select points, and builds **offline trend logs** in the field panels over BACnet, in bulk. It is in the style of the Siemens Trend Grid. There is no AI in it.

This repository holds the **built releases only** (the installer and update files). Get the newest one from the [Releases](../../releases) page.

## Install

1. Download `TrendGridTool-win-Setup.exe` from the latest release and run it. It installs for your Windows user and needs no administrator rights.
2. A portable zip (`TrendGridTool-win-Portable.zip`) is also attached if you prefer not to install.
3. The installer is **not code-signed**, so Windows SmartScreen may warn the first time. Choose *More info*, then *Run anyway*.

Requires 64-bit Windows 10 or 11. The .NET runtime is included.

## Updates

The installed app checks this repository when it starts and shows a bar when a newer version exists. Nothing downloads or installs until you click **Update and restart**. Your projects and settings live in your AppData and are never touched by an update.

## What it does

- **Scan** the whole site or chosen panels (`all`, or `7001, 7003-7005`) and list every point with its trend status: not trended, trended in the panel, online trend only, or can't be trended locally.
- **Filter** with a box on every column. Plain words must all match, `*` and `?` are wildcards, `re:pattern` is a regular expression, `-word` excludes, and double quotes keep spaces. Sort columns (numbers sort naturally: 2, 3, 23, 30) and pick which columns to show.
- **Find devices** with a Who-Is, including devices on other networks. It shows whether each device can hold trend logs and where its logs would go.
- **Build trend logs** from presets or your own settings: rate (15 min, 1 hour, 30 s, change of value, custom seconds), buffer size by samples or days, notification threshold and class, and a naming pattern with a live preview. Review everything in the *To build* list and the build window before pressing Go. Nothing is written to a panel until you do.
- **History warning:** shows how much history each buffer holds at its rate (samples x seconds between samples). A warning appears when it is under a number of days you set (2 by default), and a stronger one under 8 hours. It is a warning only and never blocks a build.
- **Verify and report:** reads logs back (read-only), checks their settings, the logged point, and that samples are arriving. Export to Excel or PDF.
- **Projects** are saved as `.tgproj` files, by default in `C:\TrendGridTool\Projects`. No passwords are stored in them.

## Where logs go

- A point on a field panel gets its trend log in that panel.
- A field-bus (MS/TP) device logs in the panel it hangs off.
- A **3rd party device** can't hold trend logs itself. When you add its points to the build list you choose the Siemens panel that will hold them. The log records the point in the other device across BACnet.
- New logs get no tag in Desigo (the description is left empty). The tool remembers the logs it builds (panel, number and name) in the project file and only ever removes those. Logs made by versions before 0.4.1 carry the description `Created by Trend Grid Tool` and are still recognised. Open the same project to remove logs later; a lost project means the tool can't tell which logs are its own.

## What it will not do

- It never creates online trends in Desigo.
- It does not build Trend View Definitions (charts).
- The Desigo connection (optional) is read-only: it only sends GET requests to learn which points already have an online trend.

## Networking

The tool binds one IP address and UDP port 47808. Pick an address no other BACnet software on the PC is using, or that software will be unable to start.

## Third-party software

See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the libraries used and their licenses.

## Support

Open an issue on this repository.

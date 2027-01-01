<p align="center">
 <img width="1448" height="1086" alt="vpinos_transparent" src="https://github.com/user-attachments/assets/1643c2d9-0068-491a-a7ec-98cfe80d4963" />
</p>

<h1 align="center">VPinOS</h1>

<p align="center">
  A minimal, appliance-style Linux for virtual pinball cabinets and desktop PCs.<br>
  Boots fast, brings up a GPU-accelerated display, and launches
  <a href="https://github.com/vpinball/vpinball">Visual Pinball</a> and the
  <strong>vpinfe</strong> frontend.<br>
  Also plays Visual Pinball in <a href="#vr">VR</a>
  on standalone headsets like the Meta Quest 3, streamed over USB or Wi-Fi with
  <a href="https://github.com/WiVRn/WiVRn">WiVRn</a>.
</p>

<p align="center">
  <a href="../../actions/workflows/build-iso.yml"><img src="../../actions/workflows/build-iso.yml/badge.svg" alt="Build VPinOS ISO"></a>
  <a href="../../releases"><img src="https://img.shields.io/badge/download-latest%20release-4aa8ff" alt="Latest release"></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/playlist?list=PLCu9W14IS_rs"><strong>Watch the videos on YouTube</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://discord.com/channels/652274650524418078/1555201704574582844"><strong>Join the Discord channel</strong></a>
</p>

> [!NOTE]
> **3 sample tables are bundled directly in the ISO** (Fair Fight, Mars
> Trek, Halley Comet) — no network needed to see them, live or installed.
> A 4th table (Cyclopes) is available but not bundled; fetching it
> requires re-enabling `vpinos-fetch-tables.service`, which is off by
> default. See [Sample tables](#sample-tables) for details.

---

## What it is

VPinOS is a custom Debian 13 (trixie) image, built with
[live-build](https://live-team.pages.debian.net/live-manual/), that ships as
a single hybrid ISO. It is **not** a general-purpose desktop. The whole point
is a machine that goes from power-on to pinball with as little OS in the way
as possible:

- **Base:** Debian trixie with `trixie-backports` enabled. The **Linux 7.1
  kernel**, a current **Mesa (26.1)** and current **AMD GPU firmware** come
  from backports so recent GPUs work out of the box (see
  [Requirements](#requirements)); everything else is stock trixie.
- **Display:** [Hyprland](https://hyprland.org/) as the compositor,
  with the launched program as its only Wayland client.
- **Graphics:** open-source Mesa Vulkan drivers (AMD, Intel, NVIDIA via
  NVK) on the Linux 7.1 kernel, so VPinball's BGFX renderer runs with a
  real GPU.
- **Apps:** `vpinball` and `vpinfe` (a pinball frontend/launcher), plus
  Google Chrome for vpinfe's local UI.
- **VR (optional):** play VPinball in a standalone headset
  such as a Meta Quest 3, streamed from the VPinOS machine with
  [WiVRn](https://github.com/WiVRn/WiVRn). Installed on demand from the
  menu, not part of the ISO. See [VR](#vr).
- **Account:** one hardcoded appliance user, `vpinos` (password `vpinos`),
  in the `video`, `input`, `audio`, `render`, `dialout`, `plugdev` and
  `sudo` groups. The apps run
  as this user, not as root.

## Live vs. installed

The same image runs two ways. Everything is identical except where it lives
and whether changes survive a reboot.

|                       | **Live** (boot the USB stick)                    | **Installed** (on the machine's disk)              |
|-----------------------|--------------------------------------------------|----------------------------------------------------|
| How you get it        | Write the ISO to a USB stick and boot it         | Run the installer from the live session ("Install VPinOS") |
| Storage               | Read-only image, changes held in RAM             | Normal read-write install                          |
| Changes persist?      | **No** &mdash; everything resets on reboot, unless you boot "save settings to USB" ([below](#saving-settings-on-the-live-usb)) | Yes |
| Login                 | Console autologin as `vpinos` on tty1            | Console autologin as `vpinos` on tty1              |
| Start the menu        | automatic on login                               | automatic on login                                 |
| `sudo`                | Passwordless (live session default)              | Asks for the `vpinos` password, except the launcher the menu uses |
| Updating VPinOS       | Not useful (lost at reboot) &mdash; use a newer ISO | Menu &rarr; Update VPinOS, or `sudo apt update && sudo apt upgrade` |
| Good for              | Trying it, hardware checks, running the installer | Daily use                                         |

The **live** session is the way to try VPinOS on a machine without touching
its disks. To make it permanent, pick **Install VPinOS** from
the menu and follow the prompts (language, keyboard, partitioning, summary).

### Saving settings on the live USB

To keep your settings on the stick across reboots, pick
**Live system (amd64, save settings to USB)** at the boot menu. The first
time, VPinOS makes a partition (`vpinos-data`) in all the free space on the
stick after the image, before the menu comes up. From then on, booting the
same entry brings back:

- VPinOS Configuration (screens, table rotation), Console Rotation, GPU
  Driver and Boot on startup (`/etc/vpinos`)
- VPinball and VPinFE settings, and your tables (`/home/vpinos`)
- Wi-Fi and other network connections

Pick that entry on every boot: the boot menu waits, and the normal
**Live system** entry starts without the saved settings (and doesn't touch
them). The main menu says whether settings are being saved, and why not if
they aren't. **Tools &rarr; System &rarr; Reset Saved Settings** clears them and reboots.

Good to know:

- It needs a stick written from the ISO as in [Using an ISO](#using-an-iso)
  (dd, balenaEtcher, or Rufus in **DD Image mode**) with at least 1 GB free
  after the image. Rufus's default ISO Image mode formats the whole stick
  as one FAT32 partition and copies the files onto it, so there's no free
  space left, and the settings can't go on the partition VPinOS boots from.
  Write the stick again in DD mode. Ventoy, a DVD or a virtual machine's CD
  can't save settings either. The menu says which case applies.
- Only settings are kept, not installed software: VR components, VPX Editor, vpxtool,
  Pinscape-Cross, the PinOne Config Tool, the SSF Speaker Test and DOF Test tables and updates are still lost at reboot. Install VPinOS for those.
- Writing the ISO to the stick again removes the saved settings.
- Settings saved on the stick aren't copied when you install VPinOS from it.

### The menu

The menu launches automatically on login — a plain numbered shell prompt
("Quit to shell" drops to a normal shell, e.g. for debugging — running
`vpinos-menu` by hand brings it back). The top level differs slightly
between the live session and an installed system:

```
live session                      installed system
--------------------------------  --------------------------------
1) Setup/Configuration            1) Setup/Configuration
2) Frontends                      2) Frontends
3) Tools                          3) Tools
4) Testing                        4) Testing
5) Install VPinOS                 5) Update VPinOS
6) Custom                         6) Custom          (only with your own entries)
q) Quit to shell                  q) Quit to shell
s) Shutdown                       s) Shutdown
r) Reboot                         r) Reboot
```

"Update VPinOS" (installed systems only) runs the same full update as
`sudo apt update && sudo apt upgrade`, right in the console, then restarts
the menu. See [Updates](#updates).

"Setup/Configuration" groups everything that configures the system rather than runs it,
in three submenus:

```
1) VPinOS
     1) Console Rotation: normal
     2) GPU Driver: default
     3) VPinOS Configuration
     4) Network Settings
     5) Remote Control: off
     6) Sound Cards
     7) Boot on startup: menu   (installed, or live with saved settings)
     8) Shutdown on exit: off   (installed, or live with saved settings)
2) VPX
     1) VPX Addon Plugins
     2) VR                      (see VR below)
     3) Capture Media
          1) Capture missing media
          2) Recapture everything
     4) VPXMedia
          1) Send table list
          2) Download media
          3) Undo last download
          4) Cabinet profile
3) VPinFE
     1) VPinFE Map Controls
     2) VPinFE Manager
```

"VPinOS Configuration" (`vpinos-config` — was "Monitor Detection" until it
grew past just monitors) starts a local web server and opens it in a
windowed Chrome (`127.0.0.1:1112`, this machine only, stopped as soon as
you close the browser): identify which
output name (`DP-2`, `HDMI-A-1`, ...) is which physical screen, assign each
one a role (Table/Backglass/DMD) and refresh rate, set VPinball
Mode/Rendering Options, and save straight into
`hyprland.conf`/`VPinballX.ini`.

"Network Settings" runs `nmtui`, NetworkManager's own text UI — edit or
activate Ethernet/Wi-Fi connections, and set the system hostname. Not
Wi-Fi-specific despite the common association.

"Remote Control" turns VPinOS Remote on or off: a web page on port 7777
that works as a remote for the cabinet from a phone. Turn it on and the menu
shows the address to open, e.g. `http://192.168.1.50:7777`, and **Show QR
code** shows it as a QR code to scan. The page shows the menu as it is on
the cabinet's screen; tap an item, or use the arrow/OK/Back pad. When
something else has the screen (a table, VPinFE, an update waiting for
Enter, Network Settings, a "y/N" question), the pad and a row of keys press
real keys on the cabinet, and a text box types text, such as a Wi-Fi
password (US keyboard layout). **Launch** presses Visual Pinball's Launch
Ball key. Shutdown and Reboot are under the power button (press and hold).
Once on, the remote starts at every boot until you turn it off. There's no
password: anyone on the same network can use it, so leave it off on a
network you don't trust.

"Sound Cards" lists every sound card with its speaker setup, and which one
is the default, the card everything plays through unless it's set to
another one:

```
1) HDMI Audio: off
2) Microphone - no output: on
3) USB Sound - Analog Surround 7.1: on [default]
```

Select a card to:

- **Make default.** A card that is off is switched on first, and a card
  without a speaker setup asks for one.
- **Speaker setup:** stereo, surround 5.1 or 7.1, and whatever else the card
  offers. Setups marked "(not connected)" are ones the card doesn't detect
  anything plugged into.
- **Switch off** a card nothing plays through, such as a graphics card's HDMI
  audio. A card that is off is gone for VPinball, VPinFE and everything
  else. **Switch on** brings it back.

All of it holds after a reboot. The default card can't be switched off
(make another card the default first), and the last card that's on stays on.
If the default card is unplugged, the card used in its place shows
"on [default for now]". VPinOS Configuration's Sound Output sets the same
default card and speaker setup. A sound device picked in Visual Pinball's
own settings is used instead of the default.

"Shutdown on exit" shuts the cabinet down the first time the Boot on
startup program is exited after power-on.

"VPinFE Manager" shows where to open VPinFE's web Manager from a phone or
computer, with a QR code. The Manager is there while VPinFE runs.

"Capture Media" records each table's attract mode as frontend media: for
the Playfield and every other screen set up in `VPinballX.ini`, a video
(`(Screen) <table>.f4v`) and a still (`(Screen) <table>.webp`) in the table's
`medias/` folder, at the resolution each screen really runs at. "Capture
missing media" only makes what a table doesn't have yet (or all of it again
when its `.vpx` or `.directb2s` changed); "Recapture everything" redoes every
table. Replaced files are moved to the table's `medias.replaced/` folder,
never deleted. Exit Game (Esc) stops a run.

"VPXMedia" gets wheels, logos, game info and help, audio, toppers, DMD art
and loading images from the [VPXMedia](https://media.vpinplay.com) library.
It needs a free account there. Nothing happens on its own:

1. **Send table list** scans your tables and sends their names and the
   media they already have (never file paths or file contents), then shows
   a link. The first time, it asks for your account's username and password
   (only the account's key is kept, so you log in again only if the key
   stops working) and for this cabinet's profile name.
2. Open the link on a phone or PC, check the matches, pick the media and
   click **Send to cabinet**.
3. **Download media** shows what it will add and replace, asks, then
   downloads and checks every file.

Files a download replaces are moved to `.vpxmedia-backup/` in the tables
folder, never deleted. The last 3 downloads are kept, and **Undo last
download** puts them back. **Cabinet profile** is the name this cabinet syncs
under (for example `basement`), so one account can sync several cabinets.
Give each cabinet its own: two cabinets on one profile replace each other's
table lists. A reinstalled cabinet can pick its old profile. Both Capture
Media and VPXMedia cover every table in the folders listed in
`VPinballX.ini`'s `[Frontend] TableFolders`, or `~/tables` when that isn't
set.

"VPinFE Map Controls" runs `vpinfe --gamepadtest`, vpinfe's own
controller-mapping mode.

"Boot on startup" (installed systems, or a live USB that
[saves its settings](#saving-settings-on-the-live-usb)) lets
you pick a program to launch automatically on boot instead of this menu, e.g.
VPinFE or the VPX Mini-Frontend for a setup that should go straight to a
frontend, or one of [your own menu entries](#your-own-menu-entries) with
`BOOT="yes"`. Quitting that
program (or it exiting for any other reason) always falls back to this menu,
never a dead end.

"Testing" groups things you run to try the system out, rather than
configure it:

```
1) VPX Tables
     1) Example Table
     2) SSF Speaker Test
     3) DOF Test
2) Sound
     1) Speaker Test
     2) Rattle Test
3) Monitor Test
4) SSH Password Authentication: off   (live session only)
```

"SSF Speaker Test" plays the
[SSF Speaker Test table](https://github.com/superhac/vpx-ssf-test-table), for
checking that a cabinet's 7.1 Surround Sound Feedback (SSF) speakers are
wired and configured correctly: it plays a test sound on one speaker at a
time (the flippers step through them) and shows the active speaker on the
backglass. Set VPinball's playfield sound output to SSF on a 7.1 device for
it to reach every speaker; the table's README lists the settings. It isn't
in the image, so the first time you pick it the menu offers to install it
(about 9 MB, needs internet). On a live USB it's gone after a reboot. It
works on amd64 and arm64.

"DOF Test" plays the
[DOF Test table](https://github.com/superhac/vpx-dof-test-table), for testing
DirectOutput Framework (DOF) toys one at a time: the flipper buttons step
through DOF events E901 to E990, only the selected one is on, and the
backglass shows its number. The events come from the **pinupmenu** entry of
your DOF Config Tool export, and VPinball's DOF plugin has to be enabled
(`Enable = 1` under `[Plugin.DOF]` in `VPinballX.ini`). Like SSF Speaker Test it isn't in the image, so
the first time you pick it the menu offers to install it (about 8 MB, needs
internet), and on a live USB it's gone after a reboot.

"Speaker Test" checks a cabinet's speaker wiring without Visual Pinball.
With more than one sound output it asks which one first. It plays noise
bursts or a steady tone on one speaker at a time, and shows where that
speaker is and the pitch next to the typical ranges of bass shakers,
subwoofers, exciters and speakers. Left/Right picks the speaker, `n` plays
noise bursts (easiest to place), `b`, `m` and `h` play a low, mid or high
tone, Up/Down slide the tone, `+` and `-` change the volume, Space pauses
and `q` stops. It plays the channels the output is set up with now: for all
eight, pick a 7.1 profile in VPinOS Configuration (Sound Output).

"Rattle Test" plays a slow 20–200 Hz sweep to find what buzzes in a
cabinet: hold the tone where something rattles, then press on things until
it stops. It asks for the output and then for one channel or all of them.
Space holds the tone, Left/Right move it 1 Hz, Enter goes on with the
sweep, `+` and `-` change the volume, `q` stops.

Both sound tests start quiet (-24 dB), never get louder than -6 dB, and go
silent 60 seconds after the last key.

"Monitor Test" shows a test pattern on every screen at once: colour bars,
gray steps, a circle, and a red line along the very edge, so a side the
monitor cuts off shows. Each screen names its role from VPinOS
Configuration (Table, Backglass, DMD), its connector, the monitor, and its
resolution, refresh rate and rotation. Any key or a click closes it.

"Frontends" holds the table browsers:

```
1) VPinFE
2) VPX Mini-Frontend
3) ...                 (your own entries with SECTION="frontends")
```

"VPX Mini-Frontend" is Visual Pinball's own built-in frontend (what VPinball
opens when it's started without a table). It lists the tables in the folders
set by `TableFolders` under `[Frontend]` in `VPinballX.ini`; if that's missing
or empty, the menu sets it to `/home/vpinos/tables` before starting it, and
leaves any value you set yourself alone.

"SSH Password Authentication" (live session only) turns password logins
over SSH on or off, for reaching a live session from another machine while
testing.

"Tools" holds the utilities that aren't part of setting up or playing:

```
1) System
     1) System Info (Debug)
     2) Monitor Adjustments (DDC/CI)
     3) Volume
     4) Reset Saved Settings   (live USB that saves its settings only)
2) VPX
     1) VPX Editor
     2) vpxtool
     3) PuP Layer Editor
3) DOF
     1) Pinscape-Cross
     2) PinOne Config Tool
4) VPMU App
5) ...                 (your own entries with SECTION="tools")
```

"System Info (Debug)" shows the VPinOS version, the video driver and the
GPUs it detected, display, CPU, memory and sound devices. It also saves the
same report as a timestamped text file in the `vpinos` home directory, so
you can attach it to a bug report or read it over SSH.

"VPX Editor" opens the Visual Pinball table editor in a window. It's
amd64-only and isn't in the image (about a 530 MB download), so the first
time you pick it the menu offers to install it, which needs internet. On a
live USB it's gone again after a reboot, even one that saves its settings:
those keep your settings and files, not installed programs.

"vpxtool" opens a command prompt in your tables folder with
[vpxtool](https://github.com/francisdb/vpxtool), a command-line tool for
`.vpx` files: show a table's info or ROM name, check a file, extract or
compare its script, unpack it. The menu lists the common commands, and
`vpxtool --help` lists them all. Type `exit` to go back to the menu. Like
VPX Editor it isn't in the image, so the first time you pick it the menu
offers to install it (about 6 MB, needs internet), and on a live USB it's
gone after a reboot. It works on amd64 and arm64.

"PuP Layer Editor" edits a PuP pack's `screens.pup`. It shows each
screen's layers over the screen's own image or video. A layer can be
dragged, resized, set by percentage or nudged with the arrow keys, and its
Active mode can be changed. Saving keeps a timestamped backup of the
original file. It isn't in the image, so the first time you pick it the
menu offers to install it, which needs internet.

"Pinscape-Cross" opens [Pinscape-Cross](https://github.com/superhac/pinscape-cross)
in a window: the configuration tool for a Pinscape Pico controller board,
including its firmware updates. Plug the board in over USB; no extra setup
is needed for VPinOS to reach it. Like VPX Editor it's amd64-only and isn't
in the image, so the first time you pick it the menu offers to install it,
which needs internet. It's a small download itself, but it brings the
WebKitGTK libraries it needs along with it, up to about 180 MB in all. On a
live USB it's gone after a reboot.

"PinOne Config Tool" opens the
[PinOne Config Tool](https://github.com/philipellisis/arduino-virtual-pinball-board)
in a window: the configuration tool for a PinOne or PinOneX controller
board (buttons, plunger, accelerometer, outputs), including its firmware
updates. Plug the board in over USB; no extra setup is needed for VPinOS to
reach it. ESP32 boards can't be flashed with it on Linux, because upstream
only includes the ESP32 flasher for Windows. Like Pinscape-Cross it's
amd64-only and isn't in the image, so the first time you pick it the menu
offers to install it (about 135 MB, needs internet). It's upstream's
AppImage, run as it is; installing it also brings in the small `libfuse2t64`
library it needs. Updates come with Update VPinOS, not from the tool
itself. On a live USB it's gone after a reboot. SUPER+Q closes it.

"Volume" sets the volume of the current sound output without a keyboard's
volume keys, in `alsamixer`: Left/Right picks a bar, Up/Down changes it,
`m` mutes, Esc goes back to the menu. The volume keys (on a multimedia
keyboard) change the same volume and show the new level on screen for 2
seconds. They set every channel to one level, though, so a balance set per
channel here is lost at the next key press: for a lasting balance between
speakers, use the volume knobs on the amplifiers.

"Reset Saved Settings" appears only on a live USB that
[saves its settings](#saving-settings-on-the-live-usb). After you confirm,
it clears everything saved on the stick and reboots.

"GPU Driver" picks one of three drivers:

- **Default**: the open-source drivers (Mesa/NVK on NVIDIA hardware, RADV
  on AMD, Intel's own driver).
- **NVIDIA proprietary**: NVIDIA's current driver, for RTX 20/GTX 16 and
  newer.
- **NVIDIA legacy**: NVIDIA's 580 driver, for GTX 750 to 10-series and
  Titan V (Maxwell, Pascal, Volta).

Both NVIDIA drivers are precompiled into the image. A change takes effect
on the very next launch, live or installed, with no reboot. On NVIDIA cards
the matching NVIDIA driver is **recommended**: testers report poor pinball
performance with NVK. NVK/nouveau stays the default because it needs no
setup. Both NVIDIA drivers need Secure Boot turned off. See
[NVIDIA video card support](#nvidia-video-card-support).

"VR" streams VPinball to a standalone VR headset. See
[VR](#vr) below.

"Shutdown" asks for confirmation, then powers the machine off.

## Your own menu entries

You can add your own programs and scripts to the menu. Each entry is a
small text file in `~/.config/vpinos/menu.d/` (create the folder if it isn't
there). Updates never touch this folder, so your entries stay. For example,
a VPX Mini-Frontend that only shows a second table collection:

```
# ~/.config/vpinos/menu.d/kiki-frontend.conf
NAME="VPX Mini-Frontend - Kiki"
HELP="Visual Pinball's table browser with only the Kiki tables."
COMMAND="/home/vpinos/kiki-tables/kiki-frontend.sh"
SECTION="frontends"
BOOT="yes"
```

| Key | What it does |
|---|---|
| `NAME` | The menu label. Required |
| `HELP` | The help line shown under the menu |
| `COMMAND` | The full path to the program or script, starting with `/`. It must be executable (`chmod +x`). It runs with no arguments, as the `vpinos` user. Required |
| `SECTION` | Where it appears: `custom` (the default: a **6) Custom** item on the main menu), `frontends` (after VPX Mini-Frontend) or `tools` (after Volume) |
| `LAUNCH` | How it runs: `none` (the default) runs it in the console, for commands and scripts. `vpinball` runs it fullscreen like Visual Pinball (for a VPX build, or a script that runs one). `kiosk` runs any other graphical program fullscreen. `windowed` and `x11` give it a window (`x11` for programs that only work under X11) |
| `BOOT` | `yes` also offers it in Setup/Configuration > VPinOS > Boot on startup |

Write each value in double quotes on one line, with no double quotes inside
it. The file name (without `.conf`) may only use letters, digits, `.`, `_`
and `-`. Entries are sorted by `NAME`. The menu comes back when the program
exits, also when it was started by Boot on startup.

If a script starts a graphical program itself (`LAUNCH="none"`), it has to
start it through `vpinos-launch` and wait for it, not in the background
(no `&`, `nohup` or `setsid`):

```sh
#!/bin/sh
# kiki-frontend.sh: the VPX Mini-Frontend with only ~/kiki-tables.
VPX_INI="$HOME/.local/share/kiki/VPinballX.ini"
mkdir -p "${VPX_INI%/*}"
cp "$(/usr/libexec/vpinos/vpinos-vpx-prefdir)/VPinballX.ini" "$VPX_INI"
. /usr/libexec/vpinos/vpinos-ini.sh
ini_put Frontend TableFolders /home/vpinos/kiki-tables
/usr/bin/vpinos-launch vpinball /opt/vpinball/VPinballX_BGFX -Ini "$VPX_INI"
```

Settings you change inside that front end go to its copy of the ini, which
the script replaces on the next run. Change settings from the normal VPX
Mini-Frontend instead.

An entry that's missing something is left off the menu. Run
`/usr/libexec/vpinos/vpinos-custom-menu check` (for example over SSH) to see
each entry and why one was skipped.

## Releases

Prebuilt ISOs are published on the
[**Releases**](../../releases) page.

- A release is created **only when a version tag** (`v1.2.3`, matching the
  version stamped into the image) is pushed. The `Build VPinOS ISO` GitHub
  Actions workflow builds the image from a clean checkout and attaches it.
- Each release contains:
  - `live-image-amd64.hybrid.iso` &mdash; the image (roughly 2&nbsp;GB)
  - `live-image-amd64.packages` &mdash; every package and version in the image
  - `live-image-amd64.contents` / `.files` &mdash; the full file listing
- Pushes to `main` and manual runs build the image and upload it as a
  short-lived workflow artifact for verification, but do not create a release.
- The version shown on the boot splash, in the installer, on the login
  banner and in `/etc/os-release` all come from that one file:
  [`config/includes.chroot/etc/os-release`](config/includes.chroot/etc/os-release).

### Using an ISO

1. Download `live-image-amd64.hybrid.iso` from the latest release.
2. Write it to a USB stick (this **erases** the stick), for example:
   ```bash
   sudo dd if=live-image-amd64.hybrid.iso of=/dev/sdX bs=4M status=progress conv=fsync
   ```
   or use a tool such as balenaEtcher. Double-check `/dev/sdX` first.
   With **Rufus**, pick **DD Image mode** when it asks: its default ISO
   Image mode boots, but can't [save settings](#saving-settings-on-the-live-usb).
3. Boot the target machine from the stick. The image carries both BIOS
   (syslinux) and UEFI (GRUB) boot files.
4. Run `vpinos-menu`. To install, choose "Install VPinOS".

### Requirements

- x86-64 PC with a Vulkan-capable GPU. The image ships the **Linux 7.1
  kernel, Mesa 26.1 and current AMD GPU firmware from Debian's
  trixie-backports** (trixie's own 6.12 kernel and Mesa 25.0 are too old for
  the newest cards). By default VPinOS uses the **open-source Mesa
  drivers**, all included, so no driver install is needed:
  - **AMD** &mdash; Mesa RADV
  - **Intel** &mdash; Mesa Intel Vulkan
  - **NVIDIA** &mdash; the open-source NVK driver (Mesa) with NVIDIA's GPU
    firmware, for Turing (RTX 16/20-series) and newer cards. It runs on
    real NVIDIA hardware, but testers report **poor performance** with it
    for pinball, so on NVIDIA one of NVIDIA's drivers (below) is
    recommended instead. Older NVIDIA cards (Maxwell, Pascal, Volta
    &mdash; e.g. GTX 900/10-series) have no working Vulkan driver in Mesa:
    use the **NVIDIA legacy** driver for those. Kepler and older (e.g.
    Quadro K-series, GTX 600/700 except the 750) aren't supported.

    **Recommended for NVIDIA:** NVIDIA's own driver, included in the image
    and switched on from the menu ("GPU Driver"): **NVIDIA proprietary**
    for RTX 20/GTX 16 and newer, **NVIDIA legacy** for GTX 750 to
    10-series. See [NVIDIA video card support](#nvidia-video-card-support).
- **How to tell if your GPU is being used:** run `vulkaninfo --summary`. If
  the device is `llvmpipe` (or `lavapipe`), Vulkan is falling back to
  software rendering on the CPU &mdash; the GPU isn't supported, and it will
  be far too slow for pinball.
- The installer sets up a **UEFI** boot (GRUB EFI). Installing onto a
  BIOS-only machine has not been tested.
- A network connection is needed to update, and for the 4th sample table
  (not bundled, see [Sample tables](#sample-tables) below), but not
  otherwise to run.
- **A network connection is required to complete installation via
  Calamares.** The image ships without apt package indices (see the
  `lb config` command's `--apt-indices false` further down) to keep the
  ISO smaller, so the installer refreshes them from the network
  (`apt-get update`, via `update_db: true` in
  `config/includes.chroot/etc/calamares/modules/packages.conf`) before it
  can remove the live-only packages during install. No connection at that
  point means installation fails with a "Package Manager error". Connect
  via "Network Settings" (`nmtui`, see below) from the live session
  *before* launching the installer.

### NVIDIA video card support

Besides the open-source NVK driver above (the default, no install needed),
every amd64 VPinOS install also carries two NVIDIA drivers. You switch to
one at runtime from the console menu (`vpinos-menu` &rarr; "Setup/Configuration" &rarr;
"VPinOS" &rarr; "GPU Driver"). Neither is used unless you pick it.

| Your card | Pick |
|---|---|
| GeForce 16, 20, 30, 40, 50 series (Turing and newer) | **NVIDIA proprietary** |
| GeForce 750/750 Ti, 900 series, 10 series, Titan V (Maxwell, Pascal, Volta) | **NVIDIA legacy** |
| GeForce 600/700 series except the 750, and older (Kepler and earlier) | Not supported |

Both need **Secure Boot turned off** in the firmware setup: the modules
aren't signed, and the menu refuses to switch while Secure Boot is on.

#### NVIDIA proprietary

"GPU Driver" &rarr; "NVIDIA proprietary". It is
NVIDIA's **615.71.09** driver from NVIDIA's own apt repository, using
NVIDIA's open-source kernel module (NVIDIA no longer ships the closed one
on this driver branch). The kernel module comes prebuilt for the exact
VPinOS kernel (package `vpinos-nvidia-modules-<kernel>`), so nothing is
compiled on your machine, and newer tested driver versions arrive through
the normal update (see [Updates](#updates)). That open kernel
module supports Turing and newer GPUs:

| Architecture       | Year | GeForce series                          |
|--------------------|------|------------------------------------------|
| Turing             | 2018 | GeForce 16 series, GeForce 20 series     |
| Ampere              | 2020 | GeForce 30 series                        |
| Ada Lovelace        | 2022 | GeForce 40 series                        |
| Blackwell           | 2025 | GeForce 50 series                        |

Older cards aren't supported by this driver; use NVIDIA legacy (below).
The proprietary driver has been confirmed working well with
Hyprland/Wayland on real NVIDIA hardware by multiple testers &mdash; see
`notes/nvidia-proprietary.md` for the investigation history.

#### NVIDIA legacy

"GPU Driver" &rarr; "NVIDIA legacy". NVIDIA's **580.x** driver series is
the final branch to support the Maxwell, Pascal and Volta architectures,
which the current driver above dropped. VPinOS ships **580.196.07**, with
NVIDIA's closed kernel module prebuilt for the exact VPinOS kernel
(packages `vpinos-nvidia-legacy` and `vpinos-nvidia-legacy-modules-<kernel>`).
It's installed in its own directory (`/usr/lib/vpinos/nvidia-legacy`), next
to the current driver, so switching between the two needs no reinstall and
no reboot.

| Architecture | GeForce and other cards |
|---|---|
| Maxwell (GMxxx) | GeForce GTX 750/750 Ti, GeForce 900 series (GTX 950, 960, 970, 980, 980 Ti), and the matching Quadro, Tesla and mobile GPUs |
| Pascal (GPxxx) | GeForce 10 series (GT 1030, GTX 1050, 1060, 1070, 1080, 1080 Ti), and the matching Quadro and Tesla GPUs |
| Volta (GVxxx) | TITAN V, Quadro GV100 and related Volta compute cards |

The 580 driver also runs on Turing and newer cards, but on those use NVIDIA
proprietary, which is newer and supports VR hardware encoding. Tested on a
GTX 1050, a GTX 1060 and a GTX 1650.

Limitation: **no VR hardware encoding (NVENC)** with the legacy driver.
WiVRn encodes on the CPU instead (not yet tested with a headset).

## VR

VPinOS can stream VPinball to a standalone VR headset, such as a
**Meta Quest 3**, using [WiVRn](https://github.com/WiVRn/WiVRn). VPinball
renders the table through OpenXR on the PC's GPU, and WiVRn encodes it
and sends it to the headset over **USB** or **Wi-Fi**. It has been
confirmed working on real hardware by testers; if you hit a problem, please
[report it](../../issues).

The VR menu is under **Setup/Configuration &rarr; VPX &rarr; VR**. Nothing
VR-related is in the ISO. Everything is installed on demand from that menu,
so installations without a headset don't carry it.

### Setting it up

1. **Headset:** turn on **Developer Mode** for the headset (Meta Horizon
   phone app), and install the **WiVRn app** on it. The app's version must
   **match the WiVRn version on the VPinOS machine**, which Setup/Configuration &rarr; VPX &rarr; VR &rarr; Setup shows
   once installed.
2. **VPinOS machine:** `vpinos-menu` &rarr; **Setup/Configuration** &rarr; **VPX** &rarr; **VR** &rarr; **Setup** &rarr;
   **Install VR components**. This needs a network connection. It installs
   WiVRn and xrizer (from the VPinOS apt repository), adb, and the video
   encoder libraries that match your GPU.
3. **NVIDIA cards:** for hardware encoding (NVENC), also set **GPU Driver**
   to **NVIDIA proprietary**. It's in the VR menu's Setup too. Without it,
   WiVRn falls back to slower software encoding. With **NVIDIA legacy**
   (GTX 750 to 10-series) it always uses software encoding. AMD and Intel use VAAPI
   hardware encoding with the default driver.

On the **live** USB the VR components are lost at every reboot, like
anything else installed there, so install VPinOS to keep them.

### Playing

```
              VR
==============================
Components: installed
Server: stopped   Headset (USB): connected
Encoder: nvenc   VPX VR: off

1) Setup
2) Start VR server
3) Stop VR server
4) WiVRn Dashboard
5) Connect headset over USB
6) Pair new headset (Wi-Fi)
7) Launch VPinball Example Table
8) Show server log
```

- **Start VR server** starts WiVRn and turns VR on in VPinball
  (`[PlayerVR] AskToTurnOn = 0` in `VPinballX.ini`, which it creates if
  VPinball hasn't run yet). **Stop VR server** stops WiVRn and puts that
  setting back to what it was before. While the server is running, every
  table you launch (from VPinFE too) opens in the headset.
- **Over USB:** plug the headset in, accept the "Allow USB debugging"
  prompt inside it the first time, then use **Connect headset over USB**.
  That starts the WiVRn app on the headset and connects it.
- **Over Wi-Fi:** the headset finds the VPinOS machine by itself on the same
  network. A new headset has to be paired once: **Pair new headset**, then
  enter the PIN shown when the headset asks.
- **WiVRn Dashboard** opens WiVRn's own settings app (starting the VR
  server first). Close it with SUPER+Q to get back to the menu.
- **Launch VPinball Example Table** does all of the above and opens the
  example table, as a quick test.

Other VR settings (refresh rate, table position, passthrough, ...) are
VPinball's own, in the `[PlayerVR]` section of
`~/.local/share/VPinballX/10.9/VPinballX.ini` (VPinball 10.8 used `10.8/`).

## Sample tables

`~/tables` ships pre-populated with 3 of the 4 tables from
[`superhac/vpinos-test-tables`](https://github.com/superhac/vpinos-test-tables)
&mdash; Fair Fight, Mars Trek and Halley Comet (143.2&nbsp;MB) &mdash;
fetched at build time, not committed into this repo. The 4th table,
Cyclopes (103.3&nbsp;MB), is left out: bundling all 4 (246.5&nbsp;MB)
would push the ISO over GitHub's 2&nbsp;GB release-asset limit.

A systemd service, `vpinos-fetch-tables.service`, can instead download
the full current set from the network on boot &mdash; **not enabled by
default for now**, since the bundled tables already populate `~/tables`
and its own idempotency check would just no-op against that. Re-enable
it (`systemctl enable vpinos-fetch-tables.service` in
`0200-enable-kiosk.hook.chroot`) to go back to download-on-boot instead
of bundling, e.g. if the upstream table set changes enough that the
bundled copies go stale.

## Updates

Since 1.1, VPinOS itself is a package. The menu, launcher, configuration
tool, helper scripts, sudoers rules and systemd units are `vpinos-core`,
built in [`vpinos/vpinos-packages`](https://github.com/vpinos/vpinos-packages).
`vpinball`, `vpinfe` and the VPX addon plugins are packages too, built in
[`vpinos/deb-package-builder`](https://github.com/vpinos/deb-package-builder).
All of them are published from one signed apt repository,
[`vpinos/deb-repo`](https://github.com/vpinos/deb-repo), whose source and
public key are part of the image. So on an **installed** system, either pick
**Update VPinOS** from the menu or run:

```bash
sudo apt update && sudo apt upgrade
```

That picks up new VPinOS, vpinball, vpinfe and plugin releases plus
Debian security updates, with no reinstall. Use `apt upgrade`, not
`apt-get upgrade`: `apt-get upgrade` won't install new packages, so it holds
back an update that adds a dependency. A newly built ISO always contains
whatever is currently published.

**Your settings are never touched by an update:**
`/etc/vpinos/hyprland.conf` (including the monitor layout set in VPinOS
Configuration), `/etc/vpinos/hyprland-installer.conf`, the boot mode and GPU
driver choices, and `~/.config/vpinfe/` (settings and theme) are written
once, at install, and left alone after that. A changed default for any of
them only reaches new installs.

The kernel, Mesa and the NVIDIA driver are held at fixed versions by a frozen
backports snapshot and exact-version apt pins, so a normal update never
changes them by accident. When VPinOS moves to a newer kernel or NVIDIA
driver, that arrives through the same update as well (packages
`vpinos-platform`, `vpinos-kernel` and the prebuilt NVIDIA modules). Reboot
afterwards. If you update by hand rather than from the menu, run
`sudo apt update && sudo apt upgrade` **twice** after a kernel/driver release:
the first run installs the new pins, the second the new kernel/driver. The
previous kernel stays in the GRUB menu as a fallback.

**Upgrading from 1.0.x:** there is no upgrade path. Systems installed from a
1.0.x ISO need a fresh install from 1.1 or newer (back up your tables,
`~/.config/vpinfe/` and `VPinballX.ini` first). After that, updates come
through apt.

### Backports (kernel, Mesa, GPU firmware)

The kernel (7.1), Mesa, GPU firmware and Hyprland come from
`trixie-backports`, but from a **frozen snapshot**, not the live backports
mirror. `/etc/apt/sources.list.d/vpinos-backports.list` points at one fixed
[snapshot.debian.org](https://snapshot.debian.org/) date, and
`/etc/apt/preferences.d/vpinos-backports.pref` prefers that snapshot for
those packages. The kernel is also pinned by its exact package name
(`linux-image-7.1.13+deb13-amd64`), and the NVIDIA driver by its exact version
(`/etc/apt/preferences.d/vpinos-nvidia-repo.pref`). Notes:

- **`sudo apt upgrade` does not move the kernel, Mesa, firmware or the NVIDIA
  driver on its own.** They only change when VPinOS publishes a new
  `vpinos-platform`/`vpinos-kernel` (see [Updates](#updates)). Everything else
  follows normal trixie and trixie-security updates.
- The snapshot replaced the live mirror because the live mirror's kernel
  packages were caught mid-transition more than once, which broke builds.
- The NVIDIA kernel modules come prebuilt for the exact kernel
  (`vpinos-nvidia-modules-<kernel>`, and `vpinos-nvidia-legacy-modules-<kernel>`
  for the legacy driver), so an installation never needs DKMS or a compiler.
- Backports are opt-in in Debian. To take any other package from the
  snapshot, ask for it explicitly: `sudo apt install -t trixie-backports <package>`.

## Security notes

VPinOS is a single-purpose pinball image and ships with a **known default
password** (`vpinos` / `vpinos`) and an **SSH server** installed for remote
maintenance. On any VPinOS installation that is reachable from a network, change the
password after installing (`passwd`), and don't expose it to the internet.

## Building from source

You need Docker; everything else happens inside the `vpinos-builder`
container defined by the [`Dockerfile`](Dockerfile).

```bash
docker build -t vpinos-builder .

docker run --rm --privileged --ulimit nofile=65536:65536 -v "$PWD:/work" -w /work vpinos-builder lb clean
docker run --rm --ulimit nofile=65536:65536 -v "$PWD:/work" -w /work vpinos-builder \
  lb config \
    --distribution trixie \
    --architectures amd64 \
    --binary-images iso-hybrid \
    --archive-areas "main contrib non-free non-free-firmware" \
    --bootappend-live "boot=live components username=vpinos" \
    --apt-indices false

# NOT --backports true -- trixie-backports comes from
# config/archives/vpinos-backports.list instead, pinned to a frozen
# snapshot.debian.org timestamp (the live mirror's kernel packaging
# proved unreliable). See notes/vpinos.md step 2 for the full story,
# including why config/archives/vpinos-backports.pref pins by
# `origin snapshot.debian.org`, not just by release/suite name.
#
# --apt-indices false -- drops /var/lib/apt/lists (the downloaded
# Packages/Release/Translation indices for every configured repo,
# ~168M) from the shipped image after live-build's own final
# `Apt chroot update` re-sync against the real mirrors. A
# chroot-stage hook can't do this: that re-sync runs in the later
# binary stage, after every chroot hook, and silently repopulates
# whatever a hook deletes. Nothing at runtime needs it --
# network-manager + systemd-timesyncd are already present, so
# `apt-get update` works normally the first time anyone installs
# something on a real installation. See notes/vpinos.md for the full story.

# Fix ownership of the generated config only -- never `chown -R` the whole
# project: it corrupts cache/bootstrap and the built image ends up with its
# base system owned by the wrong user.
docker run --rm -v "$PWD:/work" -w /work vpinos-builder sh -c \
  'for d in config auto local .build; do [ -e "$d" ] && chown -R '"$(id -u):$(id -g)"' "$d"; done; true'

docker run --rm --privileged --ulimit nofile=65536:65536 -v "$PWD:/work" -w /work vpinos-builder lb build
```

The ISO lands in the project root as `live-image-amd64.hybrid.iso`. Always
run the full `lb clean` &rarr; `lb config` &rarr; `lb build` cycle after
editing anything under `config/`; a bare `lb build` silently reuses stale
stages. The [GitHub Actions workflow](.github/workflows/build-iso.yml) runs
this same sequence.

## Repository layout

| Path | What it is |
|------|------------|
| `config/package-lists/` | Debian packages installed into the image |
| `config/archives/` | apt preferences: kernel, Mesa and AMD firmware come from trixie-backports |
| `config/hooks/live/` | Scripts run inside the image at build time (user creation, branding, adding NVIDIA's apt repo, installing vpinos-core/vpinball/vpinfe, base services) |
| `config/includes.chroot/` | Files copied verbatim into the image: apt source and key, Calamares branding, `os-release`, `base-version`. The menu, launcher, Hyprland config and units come from the `vpinos-core` package ([`vpinos/vpinos-packages`](https://github.com/vpinos/vpinos-packages)) |
| `config/bootloaders/` | Boot splash and GRUB background artwork |
| `Dockerfile` | The reproducible build environment |
| `.github/workflows/build-iso.yml` | CI build and tag-triggered release |

`chroot/`, `binary/`, `cache/`, `.build/` and `dist/` are build output and
are not committed.

## Status

Released and actively developed. The build, live boot, launch path
(Hyprland &rarr; vpinball / vpinfe) and installer work end to end, and
installed systems get every new release through **Update VPinOS** (see
[Updates](#updates)). Please [report problems](../../issues) or drop by the
[Discord channel](https://discord.com/channels/652274650524418078/1555201704574582844).

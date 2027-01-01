<p align="center">
  <img src="phorepoc.png" width="820" alt="Phorepoc">
</p>

<p align="center"><b>A mobile operating system for hardware you can buy today, with its roots in Symbian.</b></p>

<p align="center">
  <a href="https://github.com/Phorepoc/adaptation-pc/releases/latest">Try it in VirtualBox</a> ·
  <a href="https://github.com/Phorepoc/adaptation-pinephone/releases/latest">On a PinePhone</a> ·
  <a href="https://github.com/Phorepoc/pdk">Build it</a>
</p>

---

**Phorepoc OS** is an open-source operating system for phones and PCs. It grew out of Symbian, the system that ran on hundreds of millions of phones. In 2010 Nokia and the Symbian Foundation released Symbian's source code and then shut the project down, and that code sat untouched for years.

Phorepoc starts from that source and builds it with a modern compiler. Phorepoc OS runs on any x86-64 PC or virtual machine and on the PINE64 PinePhone, in 32 and 64 bit, with the Symbian^3 interface and its apps, networking with modern TLS, and OpenGL ES on the GPU through Mesa. It runs apps made for Symbian^3, and it keeps going where Symbian stopped: Catalogue for apps, drivers and codecs, a developer shell, a modern web engine.

Phorepoc does two things at once. It **preserves** Symbian: the 2010 source builds again, and apps made for Symbian^3 keep running. And it **evolves** it: new interfaces, ports of modern open-source software (OpenSSL, WebKit, NetSurf, Mesa, Qt, GTK), new hardware, and an app store, added in a way that keeps those older apps working.

Phorepoc is the whole project around it: the operating system, the tools to build and debug it (the pdk and PhoneLab), and services like the Cloud Companion.

<p align="center">
  <img src="phone.png" width="760" alt="Phorepoc OS on a PinePhone: the home screen, the Menu, Applications and Calculator">
  <br><sub>Phorepoc OS on a PinePhone, in the built-in Etesian theme.</sub>
</p>

<table>
  <tr>
    <td><img src="img/about.png" width="400" alt="The About screen: Phorepoc is a free and open-source operating system built from the Symbian platform"></td>
    <td><img src="img/music-player.png" width="400" alt="The Music player library"></td>
  </tr>
  <tr>
    <td align="center"><sub>About.</sub></td>
    <td align="center"><sub>Music player.</sub></td>
  </tr>
</table>

## The operating system and devices

- [**Phorepoc OS for PCs**](https://github.com/Phorepoc/adaptation-pc) [![release](https://img.shields.io/github/v/release/Phorepoc/adaptation-pc?label=)](https://github.com/Phorepoc/adaptation-pc/releases/latest): a VirtualBox appliance and a bootable ISO for QEMU and real PCs. The easiest way to try it.
- [**Phorepoc OS for the PinePhone**](https://github.com/Phorepoc/adaptation-pinephone) [![release](https://img.shields.io/github/v/release/Phorepoc/adaptation-pinephone?label=)](https://github.com/Phorepoc/adaptation-pinephone/releases/latest): a microSD card image. Boot Phorepoc OS on the phone, take the card out and its own system is back.
- [**core**](https://github.com/Phorepoc/core): everything that is the same on every device, built for an architecture, never for a device.
- [**adaptation-x32**](https://github.com/Phorepoc/adaptation-x32) and [**adaptation-a64**](https://github.com/Phorepoc/adaptation-a64): the kernel on x86-64 (64-bit CPU, 32-bit pointers, SMP) and the Allwinner A64 drivers shared by every A64 board.
- [**tls**](https://github.com/Phorepoc/tls): TLS 1.2 and 1.3 through OpenSSL, built into Phorepoc OS, and an mbedTLS drop-in for older Symbian phones.
- [**mesa-symbian**](https://github.com/Phorepoc/mesa-symbian): OpenGL ES 1.1/2.0 and EGL through Mesa, in software on any board or on the Mali-400 GPU of the A64.

## Catalogue and apps

- [**Catalogue**](https://github.com/Phorepoc/catalogue) [![release](https://img.shields.io/github/v/release/Phorepoc/catalogue?label=)](https://github.com/Phorepoc/catalogue/releases/latest): the software store. It reads the index, shows what's there by category with search, checks each download's SHA-256 and installs it. Drivers, codecs, web engines and apps get onto a device this way, not by being built into the image.
- [**index**](https://github.com/Phorepoc/index): the list of software Catalogue offers. Add yours with a pull request.
- [**webengine**](https://github.com/Phorepoc/webengine): the plug-in interface between the browser and its web engines. The browser draws pages with whichever engine you install from Catalogue:
  - [**webkit-symbian**](https://github.com/Phorepoc/webkit-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/webkit-symbian?label=)](https://github.com/Phorepoc/webkit-symbian/releases/latest): WPE WebKit 2.54 with JavaScriptCore, behind the browser-control API apps have used since 2010.
  - [**netsurf-symbian**](https://github.com/Phorepoc/netsurf-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/netsurf-symbian?label=)](https://github.com/Phorepoc/netsurf-symbian/releases/latest): NetSurf, a small, fast engine with https and JavaScript (QuickJS-ng), for devices with little memory.
- [**codecpack**](https://github.com/Phorepoc/codecpack) [![release](https://img.shields.io/github/v/release/Phorepoc/codecpack?label=)](https://github.com/Phorepoc/codecpack/releases/latest): FFmpeg and OpenH264 video and AAC support, installed from Catalogue.

<table>
  <tr>
    <td><img src="img/catalogue-app.png" width="220" alt="Catalogue on the phone: the welcome banner, Free and Open Source Symbian Software"></td>
    <td><img src="img/catalogue-web-desktop.png" width="560" alt="The Catalogue website: download Catalogue, browse apps by category"></td>
  </tr>
  <tr>
    <td align="center"><sub>Catalogue on the phone.</sub></td>
    <td align="center"><sub>The <a href="https://phorepoc.github.io/index/">Catalogue website</a>.</sub></td>
  </tr>
  <tr>
    <td><img src="img/catalogue-web-phone.png" width="220" alt="The Catalogue website on a phone"></td>
    <td><img src="img/catalogue-web-listing.png" width="560" alt="A Catalogue listing: Etesian, with its pictures"></td>
  </tr>
  <tr>
    <td align="center"><sub>The website on a phone.</sub></td>
    <td align="center"><sub>A listing, with pictures and each file's SHA-256.</sub></td>
  </tr>
</table>

## Games on the PinePhone

Title screens and menus of commercial Symbian^3 games running natively on the PinePhone, 3D through OpenGL ES. The phone's status bar and keys are in each shot, turned to landscape.

<table>
  <tr>
    <td><img src="shots/games/dungeonhunter2-2.jpg" width="380" alt="Dungeon Hunter 2 title screen on the PinePhone"></td>
    <td><img src="shots/games/dungeonhunter2-3.jpg" width="380" alt="Dungeon Hunter 2 3D main menu on the PinePhone"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dungeon Hunter 2, title screen.</sub></td>
    <td align="center"><sub>Dungeon Hunter 2, the 3D menu.</sub></td>
  </tr>
  <tr>
    <td><img src="shots/games/gtracing-2.jpg" width="380" alt="GT Racing: Motor Academy title screen on the PinePhone"></td>
    <td><img src="shots/games/fruitninja-1.jpg" width="380" alt="Fruit Ninja menu on the PinePhone"></td>
  </tr>
  <tr>
    <td align="center"><sub>GT Racing: Motor Academy, title screen.</sub></td>
    <td align="center"><sub>Fruit Ninja, menu.</sub></td>
  </tr>
  <tr>
    <td><img src="shots/games/bigroll-3.jpg" width="380" alt="The Big Roll in Paradise title screen with 3D balls on the PinePhone"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center"><sub>The Big Roll in Paradise, title screen, through the <a href="https://github.com/Phorepoc/phecompat">phecompat</a> compatibility profiles.</sub></td>
    <td></td>
  </tr>
</table>

## Compatibility

- [**Proteus**](https://github.com/Phorepoc/proteus) [![release](https://img.shields.io/github/v/release/Phorepoc/proteus?label=)](https://github.com/Phorepoc/proteus/releases/latest): like Rosetta, but for Symbian. It translates existing Symbian software built for ARM, apps and games alike, so it runs on the x86-64 PC edition. An app installed from an ARM SIS starts like any other; Proteus runs its ARM code in user space, with the program's own SecureId and capabilities.
- [**qt-symbian**](https://github.com/Phorepoc/qt-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/qt-symbian?label=)](https://github.com/Phorepoc/qt-symbian/releases/latest): Qt 4.8.7, so Qt apps made for Symbian^3 keep running. A Catalogue package, never part of an image.
- [**cxxrt**](https://github.com/Phorepoc/cxxrt): the modern C++ runtime (libstdc++, C++17/20) and the POSIX functions ported libraries need.

## Interfaces

Phorepoc OS starts with the Symbian^3 interface. Other shells install from Catalogue and are chosen in Settings, Device, UI shell.

- [**etesian-ui**](https://github.com/Phorepoc/etesian-ui): a home screen, lock screen and its own phone, messages, calendar and feeds for the Symbian^3 UI, styled in the Etesian design language (the N9's look, re-envisioned).
- [**hildon-ui**](https://github.com/Phorepoc/hildon-ui) [![release](https://img.shields.io/github/v/release/Phorepoc/hildon-ui?label=)](https://github.com/Phorepoc/hildon-ui/releases/latest): the Maemo / Leste Hildon widgets and home and status plug-ins, on [**gtk-symbian**](https://github.com/Phorepoc/gtk-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/gtk-symbian?label=)](https://github.com/Phorepoc/gtk-symbian/releases/latest) (GTK 2), [**glib-symbian**](https://github.com/Phorepoc/glib-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/glib-symbian?label=)](https://github.com/Phorepoc/glib-symbian/releases/latest) and [**dbus-symbian**](https://github.com/Phorepoc/dbus-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/dbus-symbian?label=)](https://github.com/Phorepoc/dbus-symbian/releases/latest), with the [**hildon-theme-alpha**](https://github.com/Phorepoc/hildon-theme-alpha) [![release](https://img.shields.io/github/v/release/Phorepoc/hildon-theme-alpha?label=)](https://github.com/Phorepoc/hildon-theme-alpha/releases/latest) theme.
- [**orbit-ui**](https://github.com/Phorepoc/orbit-ui) [![release](https://img.shields.io/github/v/release/Phorepoc/orbit-ui?label=)](https://github.com/Phorepoc/orbit-ui/releases/latest): Orbit, the Hb interface and Qt home screen of Symbian^4, published in 2010 and never shipped on a phone. On the PC edition for now.
- [**clutter-symbian**](https://github.com/Phorepoc/clutter-symbian): Clutter and Cogl on OpenGL ES. The libraries build and a test program draws a Clutter stage; not released yet.

<table>
  <tr>
    <td><img src="shots/applications.png" width="380" alt="The Symbian^3 Applications folder in landscape: Calculator, Clock, Notepad, Recorder, Search, Logs, Camera, Pebble"></td>
    <td><img src="shots/terminal.png" width="380" alt="The Terminal app running the Symbian shell"></td>
  </tr>
  <tr>
    <td align="center"><sub>The Symbian^3 Applications folder, landscape, on the PC edition.</sub></td>
    <td align="center"><sub>Terminal, the developer shell, on the PC edition.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="shots/etesian.png" width="760" alt="Etesian on a PinePhone: the lock screen, the applications, the open apps and the events"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Etesian on a PinePhone: lock screen, applications, open apps and events.</sub></td>
  </tr>
</table>

## The developer kit

- [**pdk**](https://github.com/Phorepoc/pdk) [![release](https://img.shields.io/github/v/release/Phorepoc/pdk?label=)](https://github.com/Phorepoc/pdk/releases/latest): `phe` builds Phorepoc OS from source (components, resources, ROMs, skins, icons, SIS packages), and PhoneLab puts a running phone's screen, files and log in your browser.
- [**toolchain**](https://github.com/Phorepoc/toolchain): the Linux build images: GCC x32, Arm GNU 14.2 and the Symbian host tools built from the 2010 source.

## Beyond Phorepoc

- [**Cloud Companion**](https://github.com/Phorepoc/cloud-companion) [![release](https://img.shields.io/github/v/release/Phorepoc/cloud-companion?label=)](https://github.com/Phorepoc/cloud-companion/releases/latest): a server you run yourself that brings the modern internet to legacy phones: a cloud browser, your mail, messages and calendar.
<p align="center">
  <img src="img/cloud-companion.png" width="760" alt="The Cloud Companion web desktop: a Chats window with a text conversation in front, partly over the cloud browser showing the Wikipedia article on Symbian and a Files window, with the dock on the left">
  <br><sub>Cloud Companion: a desktop in your browser, with your messages, files and the cloud browser in overlapping windows.</sub>
</p>

- [**dav-sync**](https://github.com/Phorepoc/dav-sync): syncs contacts and calendars with any CalDAV or CardDAV server, in small C99.
- [**tailscale-symbian**](https://github.com/Phorepoc/tailscale-symbian): a small Tailscale client in plain C99. An early prototype.

## PhoneLab

<p align="center">
  <img src="phonelab.png" width="760" alt="PhoneLab in a browser: a phone running Phorepoc OS on the live screen, its files, keypad and log">
</p>

Every Phorepoc OS development image has a debug link, and PhoneLab turns it into a workbench in your browser: the live screen you can tap on, one-step flashing with a report of each boot, the full log of every boot, the phone's files and a shell, and a REST API and MCP server so scripts and AI agents can do all of it too. It runs anywhere with one `docker run`, and it works with stock Nokia Symbian phones as well. See the [pdk](https://github.com/Phorepoc/pdk).

## Where it is heading

These are plans, not features yet:

- **Any screen size.** Make the existing Symbian^3 UI stack resolution-independent, so it runs at the display's real size (720x1440 on the PinePhone) instead of a 360x640 screen with every pixel doubled. S60 apps that assume a fixed screen keep working in a scaled compatibility mode.
- **Screen size changing at run time on the PC.** When the VM window is resized, the window server and its apps lay themselves out again, and S60 apps can be shown as fixed-size windows on the larger screen.

## Try it

The easiest way is VirtualBox. Download an `.ova` file (32 or 64 bit) from the [latest PC release](https://github.com/Phorepoc/adaptation-pc/releases/latest) and import it with **File > Import Appliance**.

If you have a PinePhone, download an SD card image (32 or 64 bit) from the [latest PinePhone release](https://github.com/Phorepoc/adaptation-pinephone/releases/latest) and flash it to a microSD card with [balenaEtcher](https://etcher.balena.io).

<details>
<summary>Where things are</summary>

Phorepoc OS is built in layers, and each repository only knows about the ones below it:

| Layer | Repositories |
|---|---|
| Boards: one device each | [adaptation-pc](https://github.com/Phorepoc/adaptation-pc), [adaptation-pinephone](https://github.com/Phorepoc/adaptation-pinephone) |
| Chips: kernel ports and drivers | [adaptation-x32](https://github.com/Phorepoc/adaptation-x32), [adaptation-a64](https://github.com/Phorepoc/adaptation-a64) |
| Optional layers | [tls](https://github.com/Phorepoc/tls), [mesa-symbian](https://github.com/Phorepoc/mesa-symbian), [cxxrt](https://github.com/Phorepoc/cxxrt), [webkit-symbian](https://github.com/Phorepoc/webkit-symbian), [codecpack](https://github.com/Phorepoc/codecpack) |
| The operating system | [core](https://github.com/Phorepoc/core), built for an architecture, never for a device |
| The tools | [pdk](https://github.com/Phorepoc/pdk) (the `phe` command, PhoneLab, the CI pipeline) and [toolchain](https://github.com/Phorepoc/toolchain) (the compilers) |

So bringing Phorepoc OS to a new device means writing a board repository, plus a chip repository if nobody has done that chip yet. You don't change core or the pdk. The pdk's [docs/layering.md](https://github.com/Phorepoc/pdk/blob/main/docs/layering.md) explains how.

If you're curious about where it all started, [symbian-2010](https://github.com/Phorepoc/symbian-2010) is the 2010 release with as few changes as possible, booting in the Symbian QEMU from [qemu-syborg](https://github.com/Phorepoc/qemu-syborg). The `oss.*` repositories are untouched mirrors of the 2010 source packages.

</details>

## Licences and contributing

Phorepoc's own apps, services and tools are licensed under AGPL-3.0-only, with commercial licences available separately; the SDK tools and runtime add the Phorepoc Build Output Exception 1.0, so applications built with them are not covered by the AGPL. Within the Symbian-derived repositories (core, the adaptations, codecpack), Phorepoc-authored and modified Symbian files are licensed under EPL-2.0 with GPL-2.0-or-later as a Secondary License; unmodified Symbian files remain under EPL-1.0. Ported projects retain their original licences: Mesa is MIT, OpenSSL and mbedTLS are Apache-2.0 and FFmpeg is LGPL.

Phorepoc was started by Kyriakos Bompotis. Contributions are very welcome, and each repository's README explains how to get going.

<sub>Phorepoc is an independent project, not affiliated with Nokia or the Symbian Foundation, and ships no Nokia firmware files.</sub>

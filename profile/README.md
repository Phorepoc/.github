<p align="center">
  <img src="phorepoc.png" width="820" alt="Phorepoc">
</p>

<p align="center"><b>A mobile operating system for hardware you can buy today, with its roots in Symbian.</b></p>

<p align="center">
  <a href="https://github.com/Phorepoc/adaptation-pc/releases/latest">Try it in VirtualBox</a> ·
  <a href="https://github.com/Phorepoc/adaptation-pinephone/releases/latest">On a PinePhone</a> ·
  <a href="https://phorepoc.github.io/index/">Catalogue</a> ·
  <a href="https://github.com/Phorepoc/pdk">Build it</a>
</p>

---

**Phorepoc OS** is an open-source operating system for phones and PCs. It grew out of Symbian, the system that ran on hundreds of millions of phones. In 2010 Nokia and the Symbian Foundation released Symbian's source code and then shut the project down, and that code sat untouched for years.

Phorepoc starts from that source and builds it with a modern compiler. Phorepoc OS runs on x86-64 PCs and virtual machines and on the PINE64 PinePhone, each as a 32-bit and as a fully 64-bit system. It has the Symbian^3 interface and its apps, networking with OpenSSL 3.5 and TLS 1.3, and OpenGL ES through Mesa. It runs apps made for Symbian^3, and it keeps going where Symbian stopped: Catalogue for apps, drivers and codecs, modern web engines, a Unix-like command line, virtual machines.

Phorepoc does two things at once. It **preserves** Symbian: the 2010 source builds again, and apps made for Symbian^3 keep running. And it **evolves** it: new interfaces, ports of modern open-source software (OpenSSL, WebKit, NetSurf, Mesa, Qt, GTK), new hardware, and an app store, added in a way that keeps those older apps working.

Phorepoc is the whole project around it: the operating system, the tools to build and debug it (the pdk and PhoneLab), and services like the Cloud Companion.

<p align="center">
  <img src="phone.png" width="760" alt="Phorepoc OS on a PinePhone: the home screen, the Menu, Applications and Calculator">
  <br><sub>Phorepoc OS on a PinePhone, in the built-in Haze theme.</sub>
</p>

## What is new

December 2026, up to [v0.28.0 for PCs](https://github.com/Phorepoc/adaptation-pc/releases/tag/v0.28.0) and [v0.27.0 for the PinePhone](https://github.com/Phorepoc/adaptation-pinephone/releases/tag/v0.27.0):

- **64 bit on both devices.** The kernel, the system and its apps as native 64-bit code, for x86-64 PCs and for the PinePhone's ARM processor. Every release now has a 32-bit and a 64-bit image.
- **Open applications, live.** The view of the open applications shows each program as it runs, films and 3D included, when ALFRED draws the interface (a developer setting).
- **The display's own resolution.** A developer setting draws the interface pixel for pixel instead of doubled. Programs made for a fixed screen size are enlarged to fit.
- **Virtual machines on the phone.** The 64-bit PinePhone image runs Linux in a virtual machine, with a console, a screen, disks and a network, and has an app to manage the machines.
- **OpenSSL 3.5 everywhere.** All secure connections use it, and they follow the authorities the user allows in the certificate manager. The browser's padlock shows the certificates of a page.
- **A command line that feels familiar.** zsh and about 100 commands in the Terminal app, among them vim, awk, less, top, ssh, scp and wget.
- **Messages, calls and mail.** Multimedia messages, e-mail, ringing and alert tones, the SIM card's PIN, and a 4G sign when the phone is on 4G. Incoming calls and text messages work on a PinePhone; outgoing ones are so far tested with a simulated modem only.
- **Films, photos and sound.** Videos plays films, those of older phones too, Photos shows pictures upright, and the Recorder records.
- **A web engine for every image.** NetSurf is in Catalogue for all four: PC and PinePhone, 32 and 64 bit.
- **A start-up animation**, and another one can be chosen in the Control Panel.

<table>
  <tr>
    <td><img src="shots/open-applications.png" width="380" alt="The open applications: the browser, the Menu and the Calendar side by side as small pictures"></td>
    <td><img src="shots/netsurf-x64.png" width="380" alt="The browser with NetSurf showing the Wikipedia article on Symbian"></td>
  </tr>
  <tr>
    <td align="center"><sub>The open applications.</sub></td>
    <td align="center"><sub>The browser with NetSurf.</sub></td>
  </tr>
  <tr>
    <td><img src="shots/terminal-zsh.png" width="380" alt="The Terminal app with zsh"></td>
    <td><img src="shots/menu-x64.png" width="380" alt="The Menu in landscape"></td>
  </tr>
  <tr>
    <td align="center"><sub>Terminal with zsh.</sub></td>
    <td align="center"><sub>The Menu.</sub></td>
  </tr>
</table>

<p align="center"><sub>All four on the 64-bit PC image, v0.28.0.</sub></p>

## The operating system and devices

- [**Phorepoc OS for PCs**](https://github.com/Phorepoc/adaptation-pc) [![release](https://img.shields.io/github/v/release/Phorepoc/adaptation-pc?label=)](https://github.com/Phorepoc/adaptation-pc/releases/latest): a VirtualBox appliance, a machine for VMware Workstation and a bootable ISO, in 32 and 64 bit. The easiest way to try it.
- [**Phorepoc OS for the PinePhone**](https://github.com/Phorepoc/adaptation-pinephone) [![release](https://img.shields.io/github/v/release/Phorepoc/adaptation-pinephone?label=)](https://github.com/Phorepoc/adaptation-pinephone/releases/latest): microSD card images, in 32 and 64 bit. Boot Phorepoc OS on the phone, take the card out and its own system is back.
- [**adaptation-headless**](https://github.com/Phorepoc/adaptation-headless): Phorepoc OS without a display. Small images of the kernel, a serial line and little else, for bringing up new boards and for devices such as routers.
- [**core**](https://github.com/Phorepoc/core): everything that is the same on every device, built for an architecture, never for a device.
- The kernel on each processor: [**adaptation-x32**](https://github.com/Phorepoc/adaptation-x32) (x86-64 with 32-bit pointers), [**adaptation-x64**](https://github.com/Phorepoc/adaptation-x64) (x86-64 with 64-bit pointers), [**adaptation-arm64**](https://github.com/Phorepoc/adaptation-arm64) (64-bit ARM) and [**adaptation-x86**](https://github.com/Phorepoc/adaptation-x86) (32-bit PCs, early). [**kernel-lp64**](https://github.com/Phorepoc/kernel-lp64) is what the 64-bit ones share.
- [**adaptation-a64**](https://github.com/Phorepoc/adaptation-a64): the drivers shared by every board with an Allwinner A64. [**modem-eg25**](https://github.com/Phorepoc/modem-eg25) is telephony and mobile data for the PinePhone's modem, and [**pheusb**](https://github.com/Phorepoc/pheusb) the USB host stack.
- [**tls**](https://github.com/Phorepoc/tls): TLS 1.2 and 1.3 through OpenSSL 3.5, built into Phorepoc OS. For older Symbian phones there is a drop-in with mbedTLS.
- [**mesa-symbian**](https://github.com/Phorepoc/mesa-symbian): OpenGL ES 1.1/2.0 and EGL through Mesa, in software on any board or on the Mali-400 GPU of the A64.

## Catalogue and apps

- [**Catalogue**](https://github.com/Phorepoc/catalogue) [![release](https://img.shields.io/github/v/release/Phorepoc/catalogue?label=)](https://github.com/Phorepoc/catalogue/releases/latest): the software store. It reads the index, shows what's there by category with search, checks each download's SHA-256 and installs it. Drivers, codecs, web engines and apps get onto a device this way, not by being built into the image.
- [**index**](https://github.com/Phorepoc/index): the list of software Catalogue offers. Add yours with a pull request.
- [**s60-browser-shell**](https://github.com/Phorepoc/s60-browser-shell) [![release](https://img.shields.io/github/v/release/Phorepoc/s60-browser-shell?label=)](https://github.com/Phorepoc/s60-browser-shell/releases/latest): the browser, with tabs, private tabs, themes and downloads. It draws pages with whichever engine is installed from Catalogue, through the plug-in interface [**webengine**](https://github.com/Phorepoc/webengine):
  - [**wpewebkit-symbian**](https://github.com/Phorepoc/wpewebkit-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/wpewebkit-symbian?label=)](https://github.com/Phorepoc/wpewebkit-symbian/releases/latest): WPE WebKit 2.54 with JavaScriptCore, behind the browser-control API apps have used since 2010. For the 32-bit images.
  - [**netsurf-symbian**](https://github.com/Phorepoc/netsurf-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/netsurf-symbian?label=)](https://github.com/Phorepoc/netsurf-symbian/releases/latest): NetSurf, a small, fast engine with https and JavaScript (QuickJS-ng). For every image, and in a package of its own for older Nokia phones.
- [**codecpack**](https://github.com/Phorepoc/codecpack) [![release](https://img.shields.io/github/v/release/Phorepoc/codecpack?label=)](https://github.com/Phorepoc/codecpack/releases/latest): FFmpeg and OpenH264 video and AAC support, installed from Catalogue.
- [**camera-a64**](https://github.com/Phorepoc/camera-a64) [![release](https://img.shields.io/github/v/release/Phorepoc/camera-a64?label=)](https://github.com/Phorepoc/camera-a64/releases/latest): the PinePhone's two cameras, with drivers ported from Linux.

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
    <td><img src="img/catalogue-web-listing.png" width="560" alt="A Catalogue listing: the WebKit web engine, its ARM and x32 files with their SHA-256"></td>
  </tr>
  <tr>
    <td align="center"><sub>The website on a phone.</sub></td>
    <td align="center"><sub>A listing, with each file's SHA-256.</sub></td>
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

- [**SoP64**](https://github.com/Phorepoc/SoP64): runs 32-bit ARM Symbian apps on the 64-bit ARM system, directly on processors that can still do it and translated on those that cannot.
- [**Proteus**](https://github.com/Phorepoc/proteus) [![release](https://img.shields.io/github/v/release/Phorepoc/proteus?label=)](https://github.com/Phorepoc/proteus/releases/latest): like Rosetta, but for Symbian. It translates existing Symbian software built for ARM, apps and games alike, so it runs on the 32-bit PC image. An app installed from an ARM SIS starts like any other; Proteus runs its ARM code in user space, with the program's own SecureId and capabilities.
- [**phecompat**](https://github.com/Phorepoc/phecompat) [![release](https://img.shields.io/github/v/release/Phorepoc/phecompat?label=)](https://github.com/Phorepoc/phecompat/releases/latest): profiles for single apps that were made for other screens and keys.
- [**qt-symbian**](https://github.com/Phorepoc/qt-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/qt-symbian?label=)](https://github.com/Phorepoc/qt-symbian/releases/latest): Qt 4.8.7, so Qt apps made for Symbian^3 keep running. A Catalogue package, never part of an image.
- [**jrt-symbian**](https://github.com/Phorepoc/jrt-symbian) and [**phejrt**](https://github.com/Phorepoc/phejrt) [![release](https://img.shields.io/github/v/release/Phorepoc/phejrt?label=)](https://github.com/Phorepoc/phejrt/releases/latest): Java ME. The first is the 2010 runtime around it, built into the images; the second is the virtual machine, from Catalogue, for the 32-bit PC image so far.
- [**cxxrt**](https://github.com/Phorepoc/cxxrt): the modern C++ runtime (libstdc++, C++17/20) and the POSIX functions ported libraries need.

## Interfaces

Phorepoc OS starts with the Symbian^3 interface. Other shells install from Catalogue and are chosen in Settings, Device, UI shell.

- [**etesian-ui**](https://github.com/Phorepoc/etesian-ui) [![release](https://img.shields.io/github/v/release/Phorepoc/etesian-ui?label=)](https://github.com/Phorepoc/etesian-ui/releases/latest): a home screen, app grid and open-apps view for the Symbian^3 UI, styled in the Etesian design language (the N9's look, re-envisioned). For every image, with [**etesian-theme**](https://github.com/Phorepoc/etesian-theme) [![release](https://img.shields.io/github/v/release/Phorepoc/etesian-theme?label=)](https://github.com/Phorepoc/etesian-theme/releases/latest), which also installs on older S60 phones.
- [**hildon-ui**](https://github.com/Phorepoc/hildon-ui) [![release](https://img.shields.io/github/v/release/Phorepoc/hildon-ui?label=)](https://github.com/Phorepoc/hildon-ui/releases/latest): the Maemo / Leste Hildon widgets and home and status plug-ins, on [**gtk-symbian**](https://github.com/Phorepoc/gtk-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/gtk-symbian?label=)](https://github.com/Phorepoc/gtk-symbian/releases/latest) (GTK 2), [**glib-symbian**](https://github.com/Phorepoc/glib-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/glib-symbian?label=)](https://github.com/Phorepoc/glib-symbian/releases/latest) and [**dbus-symbian**](https://github.com/Phorepoc/dbus-symbian) [![release](https://img.shields.io/github/v/release/Phorepoc/dbus-symbian?label=)](https://github.com/Phorepoc/dbus-symbian/releases/latest), with the [**hildon-theme-alpha**](https://github.com/Phorepoc/hildon-theme-alpha) [![release](https://img.shields.io/github/v/release/Phorepoc/hildon-theme-alpha?label=)](https://github.com/Phorepoc/hildon-theme-alpha/releases/latest) theme.
- [**orbit-ui**](https://github.com/Phorepoc/orbit-ui) [![release](https://img.shields.io/github/v/release/Phorepoc/orbit-ui?label=)](https://github.com/Phorepoc/orbit-ui/releases/latest): Orbit, the Hb interface and Qt home screen of Symbian^4, published in 2010 and never shipped on a phone. For the 32-bit PC image.

## In development

These have no release yet:

- [**hildon-desktop**](https://github.com/Phorepoc/hildon-desktop): the home screen, launcher, task switcher and window manager of Maemo 5, the system of the Nokia N900, as a shell for Phorepoc OS. It is drawn with [**clutter-symbian**](https://github.com/Phorepoc/clutter-symbian), Clutter and Cogl on OpenGL ES.
- [**qt6**](https://github.com/Phorepoc/qt6): Qt 6.12 for the 64-bit images. Widgets, Quick and Quick Controls run on the PC.

## The developer kit

- [**pdk**](https://github.com/Phorepoc/pdk) [![release](https://img.shields.io/github/v/release/Phorepoc/pdk?label=)](https://github.com/Phorepoc/pdk/releases/latest): `phe` builds Phorepoc OS from source (components, resources, ROMs, skins, icons, SIS packages), and PhoneLab puts a running phone's screen, files and log in your browser.
- [**toolchain**](https://github.com/Phorepoc/toolchain): the Linux build images: GCC x32, Arm GNU 14.2 and the Symbian host tools built from the 2010 source.

### PhoneLab

<p align="center">
  <img src="phonelab.png" width="760" alt="PhoneLab in a browser: a phone running Phorepoc OS on the live screen, its files, keypad and log">
</p>

Every Phorepoc OS development image has a debug link, and PhoneLab turns it into a workbench in your browser: the live screen you can tap on, one-step flashing with a report of each boot, the full log of every boot, the phone's files and a shell, and a REST API and MCP server so scripts and AI agents can do all of it too. It runs anywhere with one `docker run`, and it works with stock Nokia Symbian phones as well. See the [pdk](https://github.com/Phorepoc/pdk).

## Beyond Phorepoc

- [**Cloud Companion**](https://github.com/Phorepoc/cloud-companion) [![release](https://img.shields.io/github/v/release/Phorepoc/cloud-companion?label=)](https://github.com/Phorepoc/cloud-companion/releases/latest): a server you run yourself that brings the modern internet to legacy phones: a cloud browser, your mail, messages and calendar.

<p align="center">
  <img src="img/cloud-companion.png" width="760" alt="The Cloud Companion web desktop: a Chats window with a text conversation in front, partly over the cloud browser showing the Wikipedia article on Symbian and a Files window, with the dock on the left">
  <br><sub>Cloud Companion: a desktop in your browser, with your messages, files and the cloud browser in overlapping windows.</sub>
</p>

- [**dav-sync**](https://github.com/Phorepoc/dav-sync): syncs contacts and calendars with any CalDAV or CardDAV server, in small C99.
- [**tailscale-symbian**](https://github.com/Phorepoc/tailscale-symbian): a small Tailscale client in plain C99. An early prototype.

## Try it

The easiest way is VirtualBox. Download `phorepoc-pc-x64.ova` (64 bit) or `phorepoc-pc.ova` (32 bit) from the [latest PC release](https://github.com/Phorepoc/adaptation-pc/releases/latest) and import it with **File > Import Appliance**. The [readme](https://github.com/Phorepoc/adaptation-pc#try-it) has the steps for VMware, QEMU and real PCs; read its note about disks before starting a real PC with it.

If you have a PinePhone, download `phorepoc-pinephone-user-sdcard.img.gz` (32 bit) or `phorepoc-pinephone-arm64-armv8.0a-user-sdcard.img.gz` (64 bit) from the [latest PinePhone release](https://github.com/Phorepoc/adaptation-pinephone/releases/latest) and write it to a microSD card of 16 GB or more with [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://etcher.balena.io).

Which one? Catalogue has more for the 32-bit images so far: WebKit, Qt 4 and, on a PC, Proteus for ARM apps and Java. The 64-bit images are newer, and the one for the PinePhone has the virtual machines.

<details>
<summary>Where things are</summary>

Phorepoc OS is built in layers, and each repository only knows about the ones below it:

| Layer | Repositories |
|---|---|
| Boards: one device each | [adaptation-pc](https://github.com/Phorepoc/adaptation-pc), [adaptation-pinephone](https://github.com/Phorepoc/adaptation-pinephone), [adaptation-headless](https://github.com/Phorepoc/adaptation-headless) |
| Chips: drivers | [adaptation-a64](https://github.com/Phorepoc/adaptation-a64) |
| Architectures: kernel ports | [adaptation-x32](https://github.com/Phorepoc/adaptation-x32), [adaptation-x64](https://github.com/Phorepoc/adaptation-x64), [adaptation-arm64](https://github.com/Phorepoc/adaptation-arm64), [adaptation-x86](https://github.com/Phorepoc/adaptation-x86), [kernel-lp64](https://github.com/Phorepoc/kernel-lp64) |
| Optional layers | [tls](https://github.com/Phorepoc/tls), [mesa-symbian](https://github.com/Phorepoc/mesa-symbian), [pheusb](https://github.com/Phorepoc/pheusb), [modem-eg25](https://github.com/Phorepoc/modem-eg25), [jrt-symbian](https://github.com/Phorepoc/jrt-symbian), [webengine](https://github.com/Phorepoc/webengine), [etesian-theme](https://github.com/Phorepoc/etesian-theme) |
| The operating system | [core](https://github.com/Phorepoc/core), built for an architecture, never for a device |
| The tools | [pdk](https://github.com/Phorepoc/pdk) (the `phe` command, PhoneLab, the CI pipeline) and [toolchain](https://github.com/Phorepoc/toolchain) (the compilers) |

So bringing Phorepoc OS to a new device means writing a board repository, plus a chip repository if nobody has done that chip yet. You don't change core or the pdk. The pdk's [docs/layering.md](https://github.com/Phorepoc/pdk/blob/main/docs/layering.md) explains how.

If you're curious about where it all started, [symbian-2010](https://github.com/Phorepoc/symbian-2010) is the 2010 release with as few changes as possible, booting in the Symbian QEMU from [qemu-syborg](https://github.com/Phorepoc/qemu-syborg). The `oss.*` repositories are untouched mirrors of the 2010 source packages.

</details>

## Licences and contributing

Phorepoc's own apps, services and tools are licensed under AGPL-3.0-only, with commercial licences available separately; the SDK tools and runtime add the Phorepoc Build Output Exception 1.0, so applications built with them are not covered by the AGPL. Within the Symbian-derived repositories (core, the adaptations, codecpack), Phorepoc-authored and modified Symbian files are licensed under EPL-2.0 with GPL-2.0-or-later as a Secondary License; unmodified Symbian files remain under EPL-1.0. Ported projects retain their original licences: OpenSSL and mbedTLS are Apache-2.0, Mesa is MIT and FFmpeg is LGPL.

Phorepoc was started by Kyriakos Bompotis. Contributions are very welcome, and each repository's README explains how to get going.

<sub>Phorepoc is an independent project, not affiliated with Nokia or the Symbian Foundation, and ships no Nokia firmware files.</sub>

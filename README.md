<p align="center"><img src="banner.png" alt="awesome-djhardware-unchained" width="870"></p>

# awesome-djhardware-unchained [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome future-facing research, enhancements and projects for DJ hardware. It started with the
abandoned TORAIZ ecosystem (SP-16, SQUID, AS-1) and the DJS-1000, and now covers related devices such as the
RMX-1000 and EFX-1000, subcontroller support and integration (DDJ-XP1, DDJ-XP2, DDJ-SP1), CDJs and DJMs, PRO DJ
LINK, DIY builds, and repos sympathetic to the cause: pieces waiting to be put together in new ways.

Repo dedicated to Prometheus, Eris, and all those actively creating a better world by creating and collaborating,
not destroying and dividing.

Unofficial. Not affiliated with or endorsed by Pioneer DJ or AlphaTheta; product names belong to their owners. This list
links to projects; it hosts no firmware. Each project's licence is its own: many below state none, which means all
rights reserved (read and cite, don't copy).

## Contents

- [DJS-1000](#djs-1000)
- [TORAIZ SP-16](#toraiz-sp-16)
- [TORAIZ SQUID](#toraiz-squid)
- [TORAIZ AS-1](#toraiz-as-1)
- [CDJ and DJM](#cdj-and-djm)
- [RMX-1000 and EFX-1000](#rmx-1000-and-efx-1000)
- [DDJ Subcontrollers: DDJ-XP1, DDJ-XP2, DDJ-SP1](#ddj-subcontrollers-ddj-xp1-ddj-xp2-ddj-sp1)
- [Helper apps](#helper-apps)
- [PRO DJ LINK](#pro-dj-link)
- [3D printing](#3d-printing)
- [Other](#other)
- [See also](#see-also)
- [Contributing](#contributing)

## DJS-1000

- [djs1000-emulator](https://github.com/noturderek/djs1000-emulator) - DJS-1000 port of the SP-16 emulator. Unlicense.
- [DJS-1000 emulator (Commit Collective)](https://github.com/commit-collective/djs1000-emulator) - Runs the stock DJS-1000 and TORAIZ SP-16 applications with a virtual panel and scripted testing. The Linux backend runs natively on Linux, in WSL2 on Windows, or in a Lima VM on Apple Silicon. GPL-2.0-or-later.
- [Deckbench](https://github.com/commit-collective/deckbench) - Pro DJ Link test bench with simulated decks and a mixer, real-player monitoring, and repeatable test scenarios. MIT or Apache-2.0.
- [Rephrase](https://github.com/commit-collective/rephrase) - Live-remixing instrument: catches phrases of the set from LINE IN, cut on the input deck's beats over PRO DJ LINK, and plays them back on the pads on the master deck's bars. Runs from the boot menu. AGPL-3.0.
- [djsvisuals](https://github.com/DirtySecretz/djsvisuals) - DJS-1000 visuals.
- [app-template (feat/djs1000-v2)](https://github.com/jpanneton/app-template/tree/feat/djs1000-v2) - Starting point for your own apps on the DJS-1000 and SP-16, launched from a USB stick by the community boot menu: pads, keys, encoders, touch screen, LEDs, every audio output, DIN / USB MIDI, OpenGL ES; one build for both units. Branch of a fork of freesp16's app-template. AGPL-3.0.

## TORAIZ SP-16

- [sp16-emulator](https://github.com/noturderek/sp16-emulator) - Runs the SP-16's own firmware update on a computer, with a virtual panel. Unlicense.
- [PioneerSP16FirmwareResearch](https://github.com/mtaylortech/PioneerSP16FirmwareResearch) - Archived research notes: update format, `.prj` parser, MIDI chart, bit-exact models of four 1.60 effects, symbols and a QEMU board emulator. MIT / CC BY 4.0.
- [freesp16](https://github.com/freesp16/freesp16) - Free sampler and groovebox app that runs on the SP-16 from a USB stick, without flashing, and on Linux. AGPL-3.0. ([hdslave fork](https://github.com/hdslave/freesp16), [opensp: a copy of v0.5](https://github.com/mtslp/opensp))
- [DriftOS](https://github.com/hdslave/DriftOS) - Open-source sampler and groovebox OS for the SP-16 (and Linux). AGPL-3.0.
- [SPante](https://github.com/hdslave/SPante) - Network audio for the SP-16: paired 16-track RTP / L24 transport, receiver engine and test tools for DriftOS and DriftNet. Apache-2.0.
- [DriftNet](https://github.com/hdslave/DriftNet) - Mac app and 16-channel CoreAudio device for recording an SP-16 running DriftOS over SPante. Apache-2.0.
- [EMBER16](https://github.com/spember16/ember16) - App for the SP-16 that keeps the stock 1.60 look and workflow and adds features on top; runs from a USB stick, nothing flashed. AGPL-3.0. ([site and manual](https://github.com/spember16/ember16-site))
- [ember16-bridge](https://github.com/spember16/ember16-bridge) - EMBERLINE Bridge: receives EMBER16's network audio (VBAN or AES67-style RTP) on Windows or Mac and plays it to any audio device, for recording. AGPL-3.0.
- [hdslave-Synths-and-Drum-Machines](https://github.com/hdslave/hdslave-Synths-and-Drum-Machines) - Ten instruments and an effect for MPC Sample, macOS and Windows, with SP-16 editions of Slink, Reverie, Anvil and Cortex Filter. Own free-use plug-in licence.
- [sp16-tracker](https://github.com/adamcathersides/sp16-tracker) - WIP tracker mode for the SP-16, based on freesp16. AGPL-3.0.
- [bootmenu](https://github.com/freesp16/bootmenu) - Community boot menu: launch the official software or community apps from a USB stick; nothing installed on the unit.
- [newkernel](https://github.com/labestiaroot/newkernel) - RAM-only mainline Linux 6.12 LTS (real-time preemption, etnaviv) for the SP-16, started from a USB stick through the boot menu; power-cycle without the stick for stock. GPL-2.0.
- [track16](https://github.com/oldwired/track16) - Tracker-module player (MOD, S3M, XM, IT) to perform with: pad modes for mutes, loops and instruments, channels on OUT 3-8 and through the analog filter, MIDI out, pattern "rain" on the screen. Runs from the boot menu. GPL-3.0.
- [sp16plugins](https://github.com/hdslave/sp16plugins) - App-neutral standard for CLAP plug-ins on the SP-16, with a template, guides and a conformance kit. MIT.
- [kerf](https://github.com/hdslave/kerf) - Monophonic subtractive synth built to sp16plugins, tuned to the SP-16's i.MX 6 cores. No licence stated.
- [vibe-verb](https://github.com/nachtaktiv303/vibe-verb) - Stereo FDN hall reverb effect built to sp16plugins. MIT.
- [macro-osc](https://github.com/nachtaktiv303/macro-osc) - Polyphonic Plaits macro-oscillator synth (all 24 engines) built to sp16plugins. MIT.
- [PRO8-SP16](https://github.com/hdslave/PRO8-SP16) - SP-16 port of mtzvfilm's PRO-800 polysynth emulation for DriftOS, plus desktop CLAP / VST3 / AU. GPL-3.0.

## TORAIZ SQUID

- [squid-editor](https://github.com/oldwired/squid-editor) - Browser editor for `.prj` projects, with MIDI import / export and WebHID transfers. MIT.
- [squid-firmware](https://github.com/canadianblaken/squid-firmware) - Firmware 1.13 static analysis notes and an offline patcher. Flashing patched images can brick the unit.

## TORAIZ AS-1

- [ToraizDump](https://github.com/KnightHill/ToraizDump) - Dumps the 64-step sequencer over MIDI SysEx.
- [TORAIZ-AS-1-MIDI-Toolkit](https://github.com/TheMicronauts/TORAIZ-AS-1-MIDI-Toolkit) - MIDI cheat sheet (CC / NRPN), patch sheets and Cubase / Nuendo parts.
- [KnobKraft-orm](https://github.com/christofmuc/KnobKraft-orm) - Cross-platform MIDI SysEx librarian with a TORAIZ AS-1 adaptation. AGPL-3.0.
- [CtrlrPanelSequential](https://github.com/synthmutt/CtrlrPanelSequential) - Ctrlr editor panels for Sequential synths, including the AS-1. GPL-3.0.
- [m4l-AS1](https://github.com/m43d4k/m4l-AS1) - Max for Live MIDI effects for the AS-1, such as a bank / program changer (README in Japanese).

## CDJ and DJM

The players and mixers a TORAIZ sits next to.

### Emulators

Same approach as the TORAIZ emulators: the unit's own firmware under QEMU.

- [cdj3k-emu](https://github.com/nsaintot/cdj3k-emu) - CDJ-3000 with emulated controls, jog LCD, USB and DJ Link.
- [cdj3k-emu-windows](https://github.com/bazda999/cdj3k-emu-windows) - Windows port of cdj3k-emu.
- [cdj2000-emulator](https://github.com/cdj2k-revival/cdj2000-emulator) - CDJ-2000 on emulated processors.
- [cdj-nxs2-qemu](https://github.com/Stijn-Jacobs/cdj-nxs2-qemu) - CDJ-2000NXS2 with all three processors, its DSP's own sound, DJ Link MASTER / SYNC between two decks and MIDI controller input; seven older CDJs and XDJs experimental (Windows, Linux, macOS). GPL-2.0-or-later.
- [xdj-az-emu](https://github.com/Kyle-Hosman/xdj-az-emu) - XDJ-AZ developer emulator, built on cdj3k-emu, for building and testing AZ-MODS community mods without a deck. GPL-3.0.
- [xdj1000mk2-emulator](https://github.com/Typiqally/xdj1000mk2-emulator) - XDJ-1000MK2 research emulator for macOS: QEMU SH-4A, a C674x DSP model and a Rust desktop UI; firmware 1.45 boots and draws its screen. GPL-2.0.

### Firmware research

- [1500X-Research](https://github.com/DRCRecoveryData/1500X-Research) - CDJ-1500X firmware and GPL source analysis log.
- [xdj-rx-tools](https://github.com/thomas-alrek/xdj-rx-tools) - XDJ-RX firmware notes; the unmodified firmware boots to its UI in QEMU.
- [pioneer-dj-usb-shell](https://github.com/Thomas-Geraghty/pioneer-dj-usb-shell) - The USB debug shell in stock CDJ-2000NXS, CDJ-2000NXS2 and XDJ-1000MK2 firmware: command protocol, memory reads and writes, live patching (tested on an XDJ-1000MK2).
- [CDJHidProtocol](https://github.com/Swiftb0y/CDJHidProtocol) - CDJ-2000NXS2 HID protocol documentation, including the handshake that unlocks HID control and audio channels for software. GFDL-1.3.

### Mods

These change the software on a real unit. Read each project's warnings; a failed flash can brick the player.

- [cdj3k-mods](https://github.com/nsaintot/cdj3k-mods) - Quality-of-life features for the CDJ-3000.
- [cueline](https://github.com/feers77/cueline) - CDJ-2000NXS2 custom firmware UI in the CDJ-3000 style: 60 fps waveforms, KEY SHIFT / KEY SYNC, Link Cue previews; built by you from the official 1.87 update, back to stock any time; no Pioneer files included. Apache-2.0.
- [freedj-boot](https://github.com/audiodestrukt/freedj-boot) - Prototype community boot menu for the CDJ-3000 in the freesp16 style, tested in cdj3k-emu; not yet installable on a real deck. No licence stated.
- [xdj-az-mods](https://github.com/Kyle-Hosman/xdj-az-mods) - XDJ-AZ root and community mods.
- [az-mods-sdk](https://github.com/Kyle-Hosman/az-mods-sdk) - SDK for writing AZ-MODS community mods: header, build container, template mod, packer and guidelines. GPL-3.0.
- [az-mods-index](https://github.com/Kyle-Hosman/az-mods-index) - The reviewed list of community mod repositories an XDJ-AZ running AZ-MODS shows by default. MIT.
- [rx3-toolkit](https://github.com/Tratosca/rx3-toolkit) - XDJ-RX3 mods (stems, key shift, sample pads, 32-beat jump, extra browse columns) from a desktop app that prepares the rekordbox USB; nothing flashed.
- [xdj-rx2-mod](https://github.com/floracerflipit/xdj-rx2-mod) - XDJ-RX2 (1.43) RAM-only mod from a USB stick: FLAC and 32-bit WAV playback, and a Low-Band TAP FX that keeps the bass dry. MPL-2.0.
- [XZ-Mods](https://github.com/OpticMystic/XZ-Mods) - XDJ-XZ (firmware 1.26) mods from a Windows / Mac desktop app that prepares the USB: stems, 24 display themes, four decks, stem pad shortcuts, Beat Jump pages; beta. MIT.
- [xdj-xz-toolkit](https://github.com/OpticMystic/xdj-xz-toolkit) - The USB loader builder and on-player code behind XZ-Mods; firmware and keys not included. MIT.
- [xdj-rr-rrfx](https://github.com/DJJohanLi/xdj-rr-rrfx) - Unlocks 8 Beat FX on the XDJ-RR instead of the stock 3.
- [XDJ-700-PLUS](https://github.com/lowtrustsociety/XDJ-700-PLUS) - XDJ-700 firmware mod: FLAC (16/24-bit, up to 96 kHz) and 88.2/96 kHz WAV and AIFF, applied with an offline browser patcher. GPL-3.0.
- [xdj-mod-studio](https://github.com/inter55/xdj-mod-studio) - XDJ-700 mods (RGB waveforms, key shift, stems, beat jump pads, themes) from a Mac / Windows app; nothing flashed, power-cycle for stock.
- [xdj-1000-mk1-mods](https://github.com/xdj-1000-mk1-mods/xdj-1000-mk1-mods.github.io) - XDJ-1000 (MK1, firmware 1.13) mods from a USB stick: colour and 3-band waveforms, phase meter, beat-jump paging, stems mixer; one small flashed loader enabler, then mods in RAM only. MIT.
- [xdj-1000mk2-plus](https://github.com/spotdgtl/xdj-1000mk2-plus) - XDJ-1000MK2 firmware upgrade: new touch-screen look, the other player's waveform, key sync, all eight hot cues on one page, full-screen browsing, exFAT. MIT.
- [xdj-1000mk2-firmware-patcher](https://github.com/AudiEtoffe/xdj-1000mk2-firmware-patcher) - Offline browser patcher that turns the official XDJ-1000MK2 1.45 update into a "2.0": exFAT drives, 3-band waveforms, 32-beat loops, gated hot cues; 88.2 / 96 kHz experimental. GPL-2.0.
- [opusquadmods](https://github.com/robertpriewe/opusquadmods) - OPUS-QUAD custom firmware: four-deck waveforms, CDJ-3000-style side screens, stems, switchable mods.
- [DJM-900NXS2-PLUS](https://github.com/lowtrustsociety/DJM-900NXS2-PLUS) - DJM-900NXS2 firmware mod: records the mixer's output to a USB stick in its own USB socket, 16/24-bit WAV with markers and gapless file splits. GPL-3.0.

### USB drives and rekordbox

- [booth](https://github.com/jwilkins/booth) - Writes CDJ USB drives without rekordbox, in both the legacy and the newer on-drive format.
- [rbxport](https://github.com/chrisle/rbxport) - Music library manager with USB export and DJ Link.
- [Dubcrate](https://github.com/martincurkovic/Dubcrate) - Plans, burns and labels audio and MP3 CDs for CDJs from a rekordbox library, and syncs cues and waveforms to the CDJ-1000MK3's SD card (macOS, Linux, Windows). GPL-3.0-or-later.
- [dj-usb-tkit](https://github.com/haivala/dj-usb-tkit) - Local-first library manager: analyse, convert and export playlists to USB for CDJ / XDJ and Engine DJ players, and repair broken drives.
- [vdj-ui](https://github.com/teknopaul/vdj-ui) - Linux rekordbox alternative in C++ / Qt: playlists, beat grids, waveforms, "virtual pendrives" exported to Nexus-era sticks; also joins DJ Link as a virtual deck (become MASTER, sync MIDI gear such as a 909 to the CDJs, serve PC folders as a stick, pull live grid and cue edits). GPL-3.0.
- [rekordpod](https://github.com/spreadsheetrizzard/rekordpod) - Turns a Rockbox-capable iPod Classic (6th / 7th gen) into a "smart DJ drive": browse, preview, edit cues and grids, rate and build playlists on the iPod, written back to `export.pdb` + ANLZ; plugs into players as a USB stick. Legacy Device Library only. Rockbox fork (GPL).
- [reks](https://github.com/ninoman/reks-releases) - Library app: organise, analyse, prep sets, export USB sticks in both rekordbox formats with a dry run first; pre-alpha (CDJ-3000 tested). Releases repo.
- [XTraktor](https://github.com/donwildman/XTraktor) - Traktor playlists to a rekordbox USB (OneLibrary + `export.pdb`) with Traktor's grids, cues and waveforms; Linux and Windows.
- [duckbox](https://github.com/dprovder/duckbox) - DuckDB extension: an audio folder becomes a table, analysed, then `COPY`'d to a CDJ-ready USB.
- [seabass](https://github.com/KDE/seabass) - KDE DJ toolbox: reads and manages libraries across rekordbox, Traktor and other catalogs (OneLibrary read-only). GPL-2.0.
- [rekordbox-explorer](https://github.com/CarlosFranzetti/rekordbox-explorer) - Browses a rekordbox USB in the web browser, nothing uploaded.
- [dj-audio-toolkit](https://github.com/Averyano/dj-audio-toolkit) - Mirrors a FLAC / ALAC / hi-res WAV library to CDJ-safe AIFF for older players (CDJ-2000NXS, CDJ-900, XDJ-1000) and updates the playlists; also a lossless checker. MIT.
- [XDJCatalog](https://github.com/UmbertoEmonds/XDJCatalog) - Mac app that catalogs rekordbox sticks and CDs for the XDJ-R1 and publishes an offline phone page with each track's XDJ number, BPM, key and compatible tracks. MIT.
- [FableGear](https://github.com/fabledharbinger0993/FableGear) - rekordbox companion: relocating, duplicates, file names, key tagging, volume normalising.
- [quantizer](https://github.com/deejay-tools/quantizer) - Straightens live-drummer tracks onto a constant BPM and writes the rekordbox grid (macOS, README in Italian). MIT.
- [overcue-stems-format](https://github.com/OverCue-gg/overcue-stems-format) - Open spec for the stems files OverCue Desktop writes next to a rekordbox export (`/CDJMODS`), with a Python validator, so other players can read them. MIT.
- [rekordbox-pacemaker-sync](https://github.com/clyttle85/rekordbox-pacemaker-sync) - Syncs rekordbox playlists to a Pacemaker device.
- [crate-digger](https://github.com/Deep-Symmetry/crate-digger) - Java library for rekordbox exports and analysis (ANLZ) files.
- [rekordcrate](https://github.com/Holzhaus/rekordcrate) - Rust library and command-line tool for rekordbox device exports (`export.pdb`, ANLZ files), with JSON output. MPL-2.0.
- [pyrekordbox](https://github.com/dylanljones/pyrekordbox) - Python package for the rekordbox database, XML, ANLZ and My Settings files.
- [rekordbox-parser](https://github.com/evanpurkhiser/rekordbox-parser) - JavaScript parser for `export.pdb` files.
- [rekordlib](https://github.com/acrilique/rekordlib) - Zig library: read, write and create `export.pdb` / `exportExt.pdb`, OneLibrary, ANLZ and the player settings files. MPL-2.0.
- [onelibrary](https://github.com/v1vendi/onelibrary) - Tooling for the OneLibrary format.
- [onelibrary-connect](https://github.com/chrisle/onelibrary-connect) - Reads OneLibrary (`exportLibrary.db`) databases.

### Mixers

- [Pioneer-DJM-850-driver-reverse-engineering](https://github.com/nm2107/Pioneer-DJM-850-driver-reverse-engineering) - Notes on the DJM-850 Windows driver.
- [DJM-850Audio](https://github.com/zavorka/DJM-850Audio) - DJM-850 USB audio driver for macOS.
- [DJMT1Driver](https://github.com/cYpherBass/DJMT1Driver) - DriverKit audio driver for the DJM-T1 on current macOS.
- [DJM-Rec-for-Android](https://github.com/P2GR/DJM-Rec-for-Android) - Records a set from a DJM's USB audio to an Android phone. MIT.
- [djm-stems-mapper](https://github.com/lweesa/djm-stems-mapper) - Python MIDI proxy: the DJM-900NXS2's EQ knobs trigger Serato Stems pads by threshold zones (macOS). MIT.
- [QuadBeat FX](https://github.com/aliammar-byte/DJM--900NXS2-EMULATOR-PLUGIN) - Independent four-channel mixer and Beat FX desktop app in the DJM-900NXS2 style (Windows, macOS). All rights reserved.

## RMX-1000 and EFX-1000

No projects for the units themselves yet. Software inspired by them:

- [x-1000](https://github.com/manoelpiovesan/x-1000) - Software X-PAD section with Ableton Link.
- [AFX-1000](https://github.com/AxelMcKenna/AFX-1000) - RMX-style effects for macOS as AU / VST3.
- [fx-station](https://github.com/victorbazet/fx-station) - Browser effects station for a mixer send / return.
- [RMXXXL](https://github.com/sunskiefer/RMXXXL) - RMX-style remix effect for MPC OS on the Akai Force.
- [rmx1000](https://github.com/MarvinKropf2/rmx1000) - RMX-style sampler on a DDJ-FLX4's PAD FX 2 mode in rekordbox (README in German).
- [xpad](https://github.com/ojdvw124/xpad) - X-PAD drum-roll sampler for iPad.
- [RCO-EFX1000](https://github.com/serigrafiamdp-web/RCO-EFX1000) - Browser effects processor in the EFX-1000 style: beat effects with band selection, a jog break, auto / tap / MIDI-clock BPM, on tab or input audio. No licence stated.

## DDJ Subcontrollers: DDJ-XP1, DDJ-XP2, DDJ-SP1

Pad controllers that could drive a TORAIZ or a TORAIZ emulator over MIDI.

- [StepXP1](https://github.com/AlChen31974/StepXP1) - 32-step MIDI sequencer played from a DDJ-XP1, in Python, synced to Ableton Live (README in French).
- [sp1](https://github.com/theaugy/sp1) - Mixxx controller script for the DDJ-SP1.
- [DDJ-SP1](https://github.com/dmvjs/DDJ-SP1) - DDJ-SP1 interface for a web client.
- [autopilot-mappings](https://github.com/chrisle/autopilot-mappings) - Controller map collection with maps for the DDJ-XP1, DDJ-XP2, DDJ-SP1 and the TORAIZ SP-16.
- [DJ-MIDI-Studio](https://github.com/guillain/DJ-MIDI-Studio) - Manages DJ MIDI mappings, with a DDJ-XP2 layout and controller emulator.
- [rekordbox-dj](https://github.com/alexrster/rekordbox-dj) - rekordbox MIDI mappings and scripts, with notes on the DDJ-XP1's Slide FX and RMX-1000-style effects.
- [RekordTrakt](https://github.com/Morgazmo/RekordTrakt) - MIDI bridge for other controllers in rekordbox, using a DDJ-XP1 as the hardware unlock. GPL-3.0.

## Helper apps

Apps that work with more than one TORAIZ unit.

- [Strands](https://github.com/ezoray/Strands) - Turns a song or its stems into a project for the SP-16 and DJS-1000.
- [playable-gear-manuals](https://github.com/canadianblaken/playable-gear-manuals) - Playable browser recreation of the SQUID panel with guided tours (also Blackbox, Hapax, KeyStep Pro). MIT.

## PRO DJ LINK

The SP-16 and DJS-1000 sync to CDJs over PRO DJ LINK; these let a computer join in, watch, or bridge the clock to
gear without DJ Link (a SQUID or AS-1 over MIDI, for example).

### Clock and sync bridges

- [CDJ_Clock](https://github.com/g-zi/CDJ_Clock) - DJ Link to Ableton Live clock.
- [canihazmidi](https://github.com/IljaN/canihazmidi) - Box that turns DJ Link clock into MIDI clock.
- [beat-carabiner](https://github.com/Deep-Symmetry/beat-carabiner) - Tempo bridge between DJ Link and Ableton Link.
- [SuperTimecodeConverter](https://github.com/fiverecords/SuperTimecodeConverter) - Timecode router: MTC, Art-Net, LTC and DJ Link.
- [autoblink](https://github.com/strikeout/autoblink) - DJ Link to MIDI clock, MTC, CC, OSC and MIDI notes, for DAWs, drum machines, synths and DMX.
- [ORVIK](https://github.com/Zesminseok/ORVIK) - DJ hardware to Resolume sync over TCNet.
- [beat-link-trigger](https://github.com/Deep-Symmetry/beat-link-trigger) - Triggers events and automates shows from what the players are doing.
- [open-beat-control](https://github.com/Deep-Symmetry/open-beat-control) - A subset of beat-link over Open Sound Control.
- [adj](https://github.com/teknopaul/adj) - Alsa DJ: beat-mix a drum machine or synth into a CDJ / XDJ set as if it were another deck (auto sync over DJ Link, precise nudge and tempo, quantised restart), played from a MIDI controller or game pad; runs headless on a Raspberry Pi. No licence stated.

### Monitoring

- [prolink-tools](https://github.com/evanpurkhiser/prolink-tools) - Now-playing overlays and other DJ Link tools.
- [prolink-monitor](https://github.com/fidow/prolink-monitor) - Live view of loaded tracks and playheads.
- [vizlink](https://github.com/nzoschke/vizlink) - Reads DJ Link devices and emits JSON.
- [cdj-music-link](https://github.com/silmin/cdj-music-link) - Raspberry Pi joins as a virtual CDJ and serves player state as a read-only HTTP / SSE API. MIT.

### Virtual players

Software CDJs and mixers on the network: something for a DJS-1000 or SP-16 to sync to without a booth.

- [CDJ_DJM_Emulator](https://github.com/OllieCross/CDJ_DJM_Emulator) - Up to four virtual CDJs and a DJM on a software LAN, for DJ Link consumers.
- [vynull](https://github.com/vynulldev/vynull) - Virtual CDJ and rekordbox source for Linux: serves music to CDJs with waveforms, beat grids and cues. GPL-3.0.
- [OpenProLink](https://github.com/Cd1s/OpenProLink) - Virtual CDJ-3000 that serves a rekordbox USB to the device under test, watched from a web page, plus `prolink-probe`, which records and decodes what real CDJs, XDJs and DJMs send (captures wanted). Go. MIT.

### Libraries

- [beat-link](https://github.com/Deep-Symmetry/beat-link) - Java; the reference implementation.
- [prolink-connect](https://github.com/evanpurkhiser/prolink-connect) - TypeScript / JavaScript.
- [prolink-go](https://github.com/evanpurkhiser/prolink-go) - Go.
- [python-prodj-link](https://github.com/flesniak/python-prodj-link) - Python.
- [node-pro-dj-link](https://github.com/maxjoehnk/node-pro-dj-link) - Node.js.
- [prolink](https://github.com/usr-ein/prolink) - Rust.
- [prodjlink-rs](https://github.com/Compellerai/prodjlink-rs) - Rust, for monitoring.
- [prolink-cpp](https://github.com/grantHarris/prolink-cpp) - C++.
- [libcdj](https://github.com/teknopaul/libcdj) - C libraries and tools for DJ Link: message parsing (`libcdj`), virtual CDJs that join the network (`libvdj`, `vdj`), a packet dumper and a monitor; builds on a Raspberry Pi. No licence stated.

### Protocol analysis

- [dysentery](https://github.com/Deep-Symmetry/dysentery) - The protocol analysis everything else builds on.
- [pioneer-link-wireshark](https://github.com/b5i/pioneer-link-wireshark) - Wireshark Lua dissector for ports 50000 to 50004 and the DBServer.
- [wireshark-prodj-dissectors](https://github.com/nudge/wireshark-prodj-dissectors) - Another set of Wireshark dissectors.
- [opus-quad-pro-dj-link-analysis](https://github.com/kyleawayan/opus-quad-pro-dj-link-analysis) - What the OPUS-QUAD sends on DJ Link.

## 3D printing

Stands, covers, knobs and cases. Nothing verified yet: if you have a model (Printables, MakerWorld, Thingiverse or a
repo), please add it.

## Other

Out-there possibilities.

- [Sampler-DJS-500](https://github.com/djgreeb/Sampler-DJS-500) - DIY PRO DJ LINK sampler in the nexus style on an STM32F746G-DISCO with Akai LPD8 pads: master-deck BPM and beat sync, quantised triggers, WAV samples from SD, CNC case files.
- [CDJ-1000mk3_new_life_project](https://github.com/djgreeb/CDJ-1000mk3_new_life_project) - Revives a CDJ-1000mk3 with a dead drive: an STM32F746G-DISCO plays from micro SD with a CDJ-2000NXS-style screen, driven by the original controls.
- [XDJ-X](https://github.com/djgreeb/XDJ-X) - Home-built two-channel all-in-one DJ system from CDJ-1000mk3 parts: VFD jog displays, DJM-900NXS-style mixer, optical crossfader, battery, rekordbox playlists from SD; own schematics and PCB.
- [OneLibraryCompanion](https://github.com/hdelplan/OneLibraryCompanion) - Plays music on older CDJs from a Mac or Raspberry Pi.
- [three-band-waveform](https://github.com/hdelplan/three-band-waveform) - Canvas 2D renderer for CDJ-style three-band (low / mid / high) scrolling waveforms, for your own apps. GPL-3.0-only.
- [embedded-gui](https://github.com/re-spin/embedded-gui) - `no_std` Rust GUI and widget toolkit for microcontroller displays, a base for DIY deck and sampler screens. MIT or Apache-2.0.
- [XDJ100SX](https://github.com/marcmonka/XDJ100SX) - Standalone open-source deck built from an old CDJ-100S.
- [freedj-3000](https://github.com/audiodestrukt/freedj-3000) - Open-hardware DJ deck (Rust).
- [CDJ-100S-STM32F7-Display](https://github.com/spectran/CDJ-100S-STM32F7-Display) - STM32F746-Discovery board project for the CDJ-100S, with SD playback.
- [ESPDJ-3000](https://github.com/johnnyclem/ESPDJ-3000) - CDJ-3000 look-alike on an ESP32 with a 1.28" round display.
- [cdj3000-m3dsai](https://github.com/captmeds/cdj3000-m3dsai) - PRODJ3000: a browser DJ studio styled on the CDJ-3000 and DJM-A9. PolyForm Noncommercial 1.0.0 (paid licence for commercial use).

## See also

- [sp16-projects](https://github.com/hdslave/sp16-projects) - Community directory of SP-16 apps, tools, emulators and plug-ins.
- [awesome-dj-producer](https://github.com/classcompliant/awesome-dj-producer) - Curated tools for nerdy DJs and producers; links an early DJS-1000 hack write-up.

## Contributing

Suggestions and edits welcome by issue or pull request, including new sections. One line per project: name, link,
what it does, licence if stated. Public projects only; no firmware, keys or vendor files.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): to the extent possible, the list is in the public domain.

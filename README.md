# ecureuil-hamed7ir-apps

This is my source for [Ecureuil](https://github.com/fraaaaa4/ecureuil), the app store for Windows RT made
by fratta. It lists my apps for Windows RT and ARM32 Windows. I made and tested them on a Surface RT and a
Surface 2. Some of them run on normal x86 and x64 Windows too.

This repo doesn't host the downloads. It's just JSON on GitHub Pages. Ecureuil reads it and downloads
each app from its own GitHub release.

## What's in it

29 apps, 38 entries. Some apps have more than one build, and every build is its own entry: Kodi RT has
an ARM32, an x64 and an x86 build, Venetium has two ARM32 builds (one for Windows 10, one for Windows RT)
and an x86 build, and DroidFinestra, 7-Zip RT, MDM RT, Notepad++ RT and VLC media player RT each have an
ARM32 and an x64 build. The 13 Craft RT apps all come from one repo, craft-rt, but each app has its own
release and its own entry.

| App | Version | Category | Architecture | Runs on |
|---|---|---|---|---|
| [Finestra](https://github.com/hamed7ir/Finestra): RDP, SSH, SFTP, FTP and FTPS client | 2.0.2 | Utilities | neutral | RT 8.0, RT 8.1, Windows 10 ARM32, x86 / x64 Windows 10 and 11 |
| [TelegArm](https://github.com/hamed7ir/TelegArm): Telegram client with calls | 2.1.0 | Utilities | neutral | RT 8.0, RT 8.1, Windows 10 ARM32, Windows 8.1 to 11 (x86, x64, ARM64), Windows 7 without calls |
| [CS-Ray](https://github.com/hamed7ir/CS-Ray): proxy client (VLESS, REALITY, VMess, Shadowsocks) | 2.0.0 | Utilities | neutral | RT 8.0, RT 8.1, Windows 10 ARM32, x86 / x64 Windows 7 to 11 |
| [Venetium](https://github.com/hamed7ir/venetium): Chromium 150 browser | 1.4 | Utilities | arm32 | Windows 10 ARM32 (build 15035) |
| [Venetium (Windows RT)](https://github.com/hamed7ir/venetium): the same browser, thumb2 build for RT | 1.4 | Utilities | arm32 | RT 8.1, RT 8.0 (not tested on a device yet) |
| [Venetium (x86)](https://github.com/hamed7ir/venetium): the same browser, x86 build | 1.4 | Utilities | x86-32 | Windows 10 and 11 |
| [Kodi RT](https://github.com/hamed7ir/kodi-rt): media center, my port of [Kodi](https://kodi.tv/) (23.0 alpha) | 1.1 | Multimedia | arm32 | RT 8.1 |
| [Kodi RT (x64)](https://github.com/hamed7ir/kodi-rt): the same port, x64 build | 1.1 | Multimedia | x86-64 | 64-bit Windows 8.1 to 11 |
| [Kodi RT (x86)](https://github.com/hamed7ir/kodi-rt): the same port, x86 build | 1.1 | Multimedia | x86-32 | Windows 8.1 to 11 |
| [7-Zip RT](https://github.com/hamed7ir/7zip-rt): file archiver, my fork of [7-Zip](https://7-zip.org/) | 26.06 | Utilities | arm32 | RT 8.1, Windows 10 ARM32 |
| [7-Zip RT (x64)](https://github.com/hamed7ir/7zip-rt): the same fork, x64 build | 26.06 | Utilities | x86-64 | 64-bit Windows 7 to 11 |
| [MDM RT](https://github.com/hamed7ir/mdm-rt): download manager for files, videos and torrents, my fork of [Mister Download Manager](https://github.com/anefzaoui/misterdownloadmanager) | 1.1 | Utilities | arm32 | RT 8.1, Windows 10 ARM32 |
| [MDM RT (x64)](https://github.com/hamed7ir/mdm-rt): the same fork, x64 build | 1.1 | Utilities | x86-64 | 64-bit Windows 10 and 11 |
| [PhotoCraft RT](https://github.com/hamed7ir/craft-rt): image editor, my ARM32 build of [PhotoCraft](https://github.com/storytold/photocraft) | 0.23.1 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [PdfCraft RT](https://github.com/hamed7ir/craft-rt): PDF reader and editor, my ARM32 build of [PdfCraft](https://github.com/storytold/pdfcraft) | 0.22.0 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [GridCraft RT](https://github.com/hamed7ir/craft-rt): spreadsheets, my ARM32 build of [GridCraft](https://github.com/storytold/gridcraft) | 0.20.0 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [WordCraft RT](https://github.com/hamed7ir/craft-rt): word processor, my ARM32 build of [WordCraft](https://github.com/storytold/wordcraft) | 0.19.1 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [DeckCraft RT](https://github.com/hamed7ir/craft-rt): presentations, my ARM32 build of [DeckCraft](https://github.com/storytold/deckcraft) | 0.20.0 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [VectorCraft RT](https://github.com/hamed7ir/craft-rt): vector drawing, my ARM32 build of [VectorCraft](https://github.com/storytold/vectorcraft) | 0.24.1 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [SoundCraft RT](https://github.com/hamed7ir/craft-rt): audio editor, my ARM32 build of [SoundCraft](https://github.com/storytold/soundcraft) | 0.21.0 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [DesignCraft RT](https://github.com/hamed7ir/craft-rt): page layout, my ARM32 build of [DesignCraft](https://github.com/storytold/designcraft) | 0.22.0 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [CADCraft RT](https://github.com/hamed7ir/craft-rt): 2D CAD, my ARM32 build of [CADCraft](https://github.com/storytold/cadcraft) | 0.21.0 | Productivity | arm32 | RT 8.1, Windows 10 ARM32 |
| [LightCraft RT](https://github.com/hamed7ir/craft-rt): raw photo editor, my ARM32 build of [LightCraft](https://github.com/storytold/lightcraft) | 0.22.0 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [FigCraft RT](https://github.com/hamed7ir/craft-rt): interface design, my ARM32 build of [FigCraft](https://github.com/storytold/figcraft) | 0.19.0 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [FilmCraft RT](https://github.com/hamed7ir/craft-rt): video editor, my ARM32 build of [FilmCraft](https://github.com/storytold/filmcraft) | 0.21.0 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [EffectCraft RT](https://github.com/hamed7ir/craft-rt): motion graphics and visual effects, my ARM32 build of [EffectCraft](https://github.com/storytold/effectcraft) | 0.26.0 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [Fort Firewall RT](https://github.com/hamed7ir/fort-rt): firewall, my ARM32 build of [Fort Firewall](https://github.com/tnodir/fort), pre-release | 3.21.2-pre1 | Utilities | arm32 | Windows 10 ARM32 (build 15035), RT 8.1 (not tested yet) |
| [Notepad++ RT](https://github.com/hamed7ir/npp-rt): text and code editor, my port of [Notepad++](https://notepad-plus-plus.org/) | 8.9.9.1 | Development | arm32 | RT 8.1, Windows 10 ARM32 |
| [Notepad++ RT (x64)](https://github.com/hamed7ir/npp-rt): the same port, x64 build | 8.9.9.1 | Development | x86-64 | 64-bit Windows 7 to 11 |
| [Flameshot RT](https://github.com/hamed7ir/flameshot-rt): screenshots and screen recording, my fork of [Flameshot](https://flameshot.org/) | 15.0.0 | Utilities | arm32 | RT 8.1, Windows 10 ARM32 |
| [VLC media player RT](https://github.com/hamed7ir/vlc-rt): media player, my port of [VLC](https://www.videolan.org/vlc/) | 3.0.24 | Multimedia | arm32 | RT 8.1, Windows 10 ARM32 |
| [VLC media player RT (x64)](https://github.com/hamed7ir/vlc-rt): the same port, x64 build | 3.0.24 | Multimedia | x86-64 | 64-bit Windows 8.1 to 11 |
| [Moonlight RT](https://github.com/hamed7ir/moonlight-rt): game and desktop streaming from your PC, my port of [Moonlight](https://moonlight-stream.org/) | 6.2.0-rt1 | Utilities | arm32 | RT 8.1, Windows 10 ARM32 |
| [DroidFinestra](https://github.com/hamed7ir/DroidFinestra): use your Android phone from Windows (scrcpy GUI) | 1.0.0 | Utilities | arm32 | RT 8.0, RT 8.1, Windows 10 ARM32 |
| [DroidFinestra (x64)](https://github.com/hamed7ir/DroidFinestra): the same app, x64 build | 1.0.0 | Utilities | x86-64 | 64-bit Windows 10 and 11 |
| [Xtreme Download Manager](https://github.com/hamed7ir/xdm): download manager, my fork of [subhra74/xdm](https://github.com/subhra74/xdm) | 8.0.29-rt1 | Utilities | arm32 | RT 8.0, RT 8.1, Windows 10 ARM32 |
| [Lite XL](https://github.com/hamed7ir/lite-xl-rt): text editor, my ARM32 build of [lite-xl](https://github.com/lite-xl/lite-xl) | 2.1.8-arm32 | Development | arm32 | RT 8.0, RT 8.1, Windows 10 ARM32 |
| [Varan](https://github.com/hamed7ir/varan): web browser, my fork of [Pale Moon](https://www.palemoon.org/) | 1.1 | Utilities | arm32 | RT 8.0, RT 8.1, Windows 10 ARM32 |

**neutral** means one download works on every architecture. Finestra, TelegArm and CS-Ray are AnyCPU
.NET apps, so each of them is one entry, and Ecureuil shows it as compatible on any PC.

If a project also has a portable zip, you find it on that project's release page. This list only has
the installers, except for Fort Firewall RT, which has no installer yet: Ecureuil unzips it.

## How to add it in Ecureuil

It's in **Discover Sources**. You can also add it by hand: open the **Sources** tab and paste this:

```
https://hamed7ir.github.io/ecureuil-hamed7ir-apps/sources.json
```

Ecureuil keeps a source for 24 hours before it checks again. After I update the list, press **Refresh**
in the source details if you want to see it right away.

## Before you install

Some of these apps need things that I can't put in the download:

- **Windows RT** only runs unsigned desktop apps after a jailbreak.
- **Finestra, TelegArm and CS-Ray** need **.NET Framework 4.7** or newer. Windows RT 8.1 comes with 4.5,
  so install 4.7 first. On **RT 8.0** you need the **.NET Framework 4.8 update**, and it's hard to find
  for RT 8.0 right now.
- **TelegArm** calls need Windows 8.1 or newer.
- On **Windows 7**, CS-Ray only works in system proxy mode, because its full tunnel uses the Wintun
  driver and that needs Windows 8. TelegArm on Windows 7 needs the Visual C++ 2015 or newer
  redistributable (x86) for animated stickers, and calls don't work there.
- **DroidFinestra** needs **USB debugging** turned on, on the phone. Pick the build for your PC: ARM32
  for Windows RT and ARM32 Windows, x64 for 64-bit Windows 10 and 11.
- **Venetium** has two ARM32 builds. The normal one needs Windows 10 build 15035. The thumb2 build is
  for Windows RT 8.0 and 8.1, and I haven't tested it on RT 8.0 yet.
- **Kodi RT** for ARM32 is for Windows RT 8.1. Kodi itself needs nothing, and only its installer uses
  .NET Framework 4.0, which Windows RT 8.1 already has. The x64 and x86 builds need the Visual C++ 2015 to
  2022 redistributable only for binary add-ons from Kodi's repository. So far I only checked them on my
  build server, not on a PC with a real GPU.
- **7-Zip RT** needs nothing. Only its installer uses .NET Framework 4.0, which Windows RT 8.1 and
  Windows 8 and newer already have. On Windows 7 you may have to install it first.
- **MDM RT** needs nothing else either: the ARM32 setup brings its video helpers (yt-dlp, Python, QuickJS
  and FFmpeg), and only its installer uses .NET Framework 4.0, which Windows RT 8.1 and Windows 10 already
  have. YouTube links take a minute or more on a Surface RT, because yt-dlp does a lot of work on the
  tablet's CPU.
- **The Craft RT apps** (PdfCraft RT, PhotoCraft RT, GridCraft RT, WordCraft RT, DeckCraft RT,
  VectorCraft RT, SoundCraft RT, DesignCraft RT, CADCraft RT, LightCraft RT, FigCraft RT, FilmCraft RT
  and EffectCraft RT) need nothing else either. Only their installers use .NET Framework 4.0. Their own
  update check can't install updates on ARM32, so get new versions from Ecureuil. I tested all 13 on a
  Surface 2, and PdfCraft RT and PhotoCraft RT on a Surface RT too. If you installed PdfCraft RT or
  PhotoCraft RT in November, install them once more when Ecureuil shows the update: those first builds
  looked for updates in repos that are gone.
- **Fort Firewall RT** is a pre-release, and its driver is test-signed: it needs **Secure Boot off** and
  **test mode** on. It has no installer yet, so you start it as administrator. Before you update or
  uninstall it in Ecureuil, quit it and run its cleanup.cmd as administrator, or its driver stays behind.
- **Notepad++ RT** needs nothing else either. Only its installer uses .NET Framework 4.0, which Windows RT
  8.1 and Windows 8 and newer already have. On Windows 7 you may have to install it for the x64 build.
  With many plugins on, it starts slower on the tablets.
- **Flameshot RT**, **VLC media player RT** and **Moonlight RT** need nothing else either. Only their
  installers use .NET Framework 4.0, which Windows RT 8.1 and Windows 10 already have.
- **Moonlight RT** needs a PC running Sunshine, Apollo or GeForce Experience to stream from. Touch, mouse and
  gamepads aren't tested yet.
- **XDM** needs **WPF for ARM32**. It's Microsoft's, so I can't share it here.
- **Varan** needs the **Microsoft Visual C++ 2015 or newer redistributable for ARM32**, and YouTube in
  Varan needs the vorapis extension.
- **Varan** and **XDM** need the device in **test-signing mode**.
- **Lite XL** needs nothing. Only its installer uses .NET Framework 4.0, and Windows RT already has it.

Every entry has its own install steps. Read them in Ecureuil before you install.

## How the list is made

```
sources.json                        the source record, Ecureuil reads this first
hamed7ir/*.json                     one file per installer
source-name-index.json              made by .github/workflows/build-catalogs.yml, the bot commits it
```

Don't edit `source-name-index.json` by hand. The workflow builds it again from `hamed7ir/*.json` every
time something in that folder changes.

## If something is wrong

Open an issue **here** if the list is wrong: a bad size, a dead download, wrong install steps, a missing
requirement, or the wrong Windows versions.

Open an issue in the **app's own repo** (linked in the table) if the app itself has a problem. For XDM,
Lite XL and Varan, please don't report ARM32 problems to the original projects. They don't make ARM32
builds. Kodi RT, 7-Zip RT, MDM RT, the Craft RT apps, Fort Firewall RT, Notepad++ RT, Flameshot RT, VLC
media player RT and Moonlight RT are not official builds on any platform, so please report their problems
to me, not to the original projects.

## Credits

[Ecureuil](https://github.com/fraaaaa4/ecureuil) and its source format are made by **fratta**
([@fraaaaa4](https://github.com/fraaaaa4)). This repo uses the same layout and the same
`build-catalogs.yml` as his [Ecureuil-fratta-apps](https://github.com/fraaaaa4/Ecureuil-fratta-apps).

XDM is made by **Subhra Das Gupta**. Lite XL is made by the **Lite XL Team** and comes from rxi's lite.
Varan is a fork of **Pale Moon** by Moonchild Productions, and they don't make or support it. Kodi RT is a
fork of **Kodi** by Team Kodi, and they don't make or support it either. 7-Zip RT is a fork of **7-Zip**
by Igor Pavlov, and he doesn't make or support it. MDM RT is a fork of **Mister Download Manager** by
Ahmed Nefzaoui, and he doesn't make or support it. The 13 Craft RT apps are based on **PdfCraft**,
**PhotoCraft**, **GridCraft**, **WordCraft**, **DeckCraft**, **VectorCraft**, **SoundCraft**,
**DesignCraft**, **CADCraft**, **LightCraft**, **FigCraft**, **FilmCraft** and **EffectCraft** by the
ArtCraft team, who don't make or support them. Fort Firewall RT is
a fork of **Fort Firewall** by Nodir Temirkhodjaev. Notepad++ RT is a port of **Notepad++** by Don Ho,
and he doesn't make or support it. Flameshot RT is a fork of **Flameshot** by the Flameshot developers,
VLC media player RT a port of **VLC** by VideoLAN, and Moonlight RT a port of **Moonlight** by the
Moonlight team; none of them make or support these builds. Venetium is built on
**Supermium** and **ungoogled Chromium**. DroidFinestra starts **scrcpy** by Genymobile and
doesn't change it. Each entry credits the original authors too.

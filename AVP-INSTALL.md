# Installing P.T. VR (PTVisionPro) on Apple Vision Pro

P.T. in full immersive VR on Apple Vision Pro: a native build of the reconstructed P.T. engine ([pt-pc](https://github.com/LoreanXavier/pt-pc), through the iPad port [pt-ipad](https://github.com/buberlo/pt-ipad)), with Vulkan on Metal through MoltenVK.

## Requirements

- Apple Vision Pro on visionOS 26 or later
- An Apple ID to sign the app with (a free account works; sideloaded apps then need re-signing every 7 days)
- A computer with a sideloading tool that supports Apple Vision Pro, such as iloader (see Install)
- Your own copy of P.T. for the PlayStation 4, and its game files (see Game files)
- A gamepad visionOS supports (DualSense, DualShock 4, Xbox, Switch Pro); hands work for the menus
- About 1.3 GB free on the headset for the game files, plus the app
- To build it yourself: a Mac with Xcode 26 (visionOS 26 SDK), Python 3, and `brew install cmake ninja shaderc xcodegen`

## Game files

You need to supply your own game files, legally obtained from a copy you own. This repository contains none, and neither does the app.

- The US release, `CUSA01127` version 01.00, as a `CUSA01127` folder holding `chunk1.psarc` and `texture.qar`.
- The launcher checks the release by exact file size: `chunk1.psarc` is 421,978,112 bytes and `texture.qar` is 892,291,044 bytes. Other sizes get a warning; the port is verified with these only.
- Where they go on the headset:
  1. In the Files app, under *On My Apple Vision Pro*, make a folder called `VPS4`.
  2. In the P.T. VR launcher, press **Choose VPS4** and pick that folder. The app makes `Juegos` (games) and `Partidas` (saves) inside it.
  3. Copy the `CUSA01127` folder into `VPS4/Juegos`, for example from a shared folder on your computer (Files → Connect to Server), then press **Find** in the launcher.
- Saves go to `VPS4/Partidas/CUSA01127`. Both folders live outside the app, so they survive deleting or replacing it.

## Build

You can skip this and use the prebuilt IPA (see Install). To build it yourself, start from a checkout of this repository. (The AVP Ports Index gives players a command that clones this repo at the exact commit it scanned, with submodules, so these steps should work from any existing checkout.)

1. Make sure the submodules are there: `git submodule update --init --recursive` (pt-ipad, which pins pt-pc).
2. Build:

   ```sh
   tools/build_visionos.sh
   ```

   The first run fetches and builds MoltenVK at the commit pt-ipad's `source-lock.json` pins, with this repo's patches (`patches/moltenvk/`), which takes about ten minutes. It also downloads two speech models from Hugging Face (about 60 MB, used for the game's radio) and checks their SHA-256, and CMake fetches SDL3, zlib, whisper.cpp and Ogg into `build/deps`.
3. The unsigned IPA lands in `build/visionos/ipa/PTVisionPro-1.ipa`.

## Install on Apple Vision Pro

1. Get the IPA: the one you built, or `PTVisionPro-<build>.ipa` from the [`visionos` release](https://github.com/escojoncio/PTVisionPro/releases/tag/visionos), which this repo's GitHub Actions workflow builds from `main`.
2. Sign and install it with your Apple ID using a sideloading tool that supports Apple Vision Pro, for example [iloader](https://github.com/nab138/iloader) with Vision Pro support ([rebelancap's fork](https://github.com/rebelancap/iloader), or this developer's [iLoader-VisionPro](https://github.com/escojoncio/iLoader-VisionPro), which also asks for the Increased Memory Limit capability the game wants for its textures).
3. Open **P.T. VR** and set up the `VPS4` folder as in Game files. Allow the microphone if you want the game's radio to hear you (speech is recognised on the headset by the bundled model).

The app's bundle ID is `com.kdt.livecontainer`, which it shares with LiveContainer and with the same developer's AstroVisionPro (so one `VPS4` choice serves both). Sideloading tools usually add your team's suffix, but if you sign another app under the same ID, one replaces the other.

## Controls and known issues

- The flashlight follows your head. What the original asks for with R3 (zoom) or by staring at a spot, you do by looking at it and pressing X.
- Menus: while one is open, a ray comes from each hand; pinch thumb and index finger to choose (or look and pinch). Without a controller, a long pinch of the left hand opens the pause menu.
- Closing the game's space with the Digital Crown pauses it; **Continue in VR** in the launcher returns you to where you were. Settings → VR → Recentre view puts you back in the corridor.
- Settings are in the launcher and in the game's own menu: presets for the Vision Pro M2 and M5 (M5 only offered on an M5) or custom, 90 or 45 frames a second, foveation, antialiasing (VPKTAA or FXAA), HDR, field of view, subtitles and comfort.
- The whole game is playable from start to end; current work is performance and image quality. `bitacora.md` has the exact state.

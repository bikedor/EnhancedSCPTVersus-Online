# Enhanced SCPT Versus — Online

Joshhhuaaa's [Enhanced SCPT Versus 1.4](https://github.com/Joshhhuaaa/EnhancedSCPTVersus), ready to play online on the self-hosted Pandora Tomorrow revival server. No Radmin VPN, ZeroTier, hosts-file edits or port forwarding needed.

Gameplay, bug fixes and maps are Josh's work. This pack adds what's needed to play online, plus the quality-of-life additions below. Grok and Claude helped with this project.

**Everything is in one download.** The pack is the full game, already set up for the revival server, with the mouse fix, the widescreen fixes and the Xbox River Mall map included. Extract it and play; there is nothing else to install or patch.

**[Download the latest release](https://github.com/bikedor/EnhancedSCPTVersus-Online/releases/latest)** — the release page has the full guide: hosting, controller settings, troubleshooting and known issues.

Work in progress. Online play is much more reliable than in earlier builds, but expect the odd connection gremlin while testing continues.

## What you get

- **Connects to the revival server by itself.** A small `dinput8.dll` with `server.ini` points the game at the server.
- **Anyone can host.** The game checks in with the server every 5 seconds instead of 25, so players can join a host behind a strict router or a VPN, including after Revenge team swaps and map changes.
- **Login fix.** The ubi.com login timeout is 120 seconds instead of 10.
- **Controller support.** Xbox, PlayStation and Nintendo Switch Pro controllers with the original Xbox button layout for spy and mercenary. Rumble on Xbox controllers and on the Switch Pro Controller over USB.
- **Mouse fix for high polling rates (new).** Mice set to 500 Hz, 1000 Hz or higher used to barely move the view, and players had to turn their mouse down to 125 Hz. The game only used the last mouse report of each frame; the pack now adds them all up, so any polling rate works. No mouse software needed.
- **Frame rate fix.** On many Windows 10 and 11 PCs the game ran at 21–22 frames a second instead of its intended 30–31. It now runs at 30–31 on every PC, so everyone in a match moves at the same rate.
- **Lock-out timer.** When a spy trips an alarm that locks the objectives, a padlock and a countdown show how long they stay locked, for spies and mercenaries alike. A new feature in the style of Chaos Theory; the PC game only ever showed a text message.
- **Widescreen 3D view (new).** On a 16:9 screen the game world used to be a 4:3 picture stretched sideways, so spies and mercenaries looked about a third too wide. Everything now keeps its proper 4:3 proportions, and you see a little more at the left and right instead.
- **Motion tracking boxes fixed (new).** On widescreen the mercenary's motion-tracking boxes no longer drift away from what they track: the picture in each box sits inside its brackets and follows the moving target, as on the Xbox.
- **Widescreen HUD.** On a 16:9 screen the HUD keeps its proper shape, including the spectator view and the mercenary's mine menu.
- **3D audio restored.** Positional sound and EAX reverb work again on modern Windows (DSOAL with OpenAL Soft, plus a replacement `eax.dll` made for this pack).
- **Xbox River Mall (experimental).** The Xbox Live version of River Mall converted to PC, included as an extra map.
- **Borderless fullscreen.**

## Requirements

- Windows 10 or 11.
- **Microsoft Visual C++ 2015–2022 Redistributable, x86 (32-bit)**, needed by the 3D audio: https://aka.ms/vs/17/release/vc_redist.x86.exe. It must be the x86 one, even on 64-bit Windows, because the game is 32-bit.

## Quick start

1. Download the pack from the [latest release](https://github.com/bikedor/EnhancedSCPTVersus-Online/releases/latest) and extract the `Enhanced SCPT Versus 1.4` folder anywhere, for example `C:\Games`. Avoid `C:\Program Files`.
2. In the `System` folder, open `shadowstrike_static_retail.exe`. For the very first start, right-click it and choose **Run as administrator**.
3. Allow the Windows firewall exception on **both Private and Public** networks.
4. If the game asks for a CD key, type any random letters and continue.
5. Create a profile when prompted. If the Spy tutorial starts, press Escape and leave it from the in-game menu.
6. Select **ubi.com** and create a new account. The game logs into the revival server.

**Stuck at the CD key screen?** Close the game, run the exe as administrator, and type any random letters as the key. This has worked for the players who hit it, and it only needs doing once.

## Mouse

Josh's original pack advised setting your mouse to 125 Hz. With this pack you can leave it at any polling rate.

- The mouse feels **faster** than before at the same in-game sensitivity, because no movement is thrown away any more. Lower the in-game mouse sensitivity until it feels right.
- If the in-game slider can't go low enough, open `System\pt_controller.ini` and under `[Mouse]` set `Sensitivity=0.5` (or `0.25`).
- `HighPollingFix=0` under `[Mouse]` turns the fix off and gives the game's old behaviour.

This fix is new. Feedback is welcome: mouse model, polling rate, DPI and the sensitivity that felt right.

## Widescreen

On a 16:9 (or wider) screen the 3D view is drawn for your screen's real shape: characters and the level keep the same proportions as at 4:3, the view up and down is the same as at 4:3, and the extra width shows more at the sides. At 640x480 or any other 4:3 resolution nothing changes.

- `WidescreenView=0` under `[Display]` in `System\pt_controller.ini` turns it off (the old stretched picture).
- It only changes your own picture; it does not affect other players, and players with and without it can play together.

## Xbox River Mall (experimental)

The pack includes a test build of the Xbox version of River Mall converted to PC. It appears in the map list as its own map, "Xbox River Mall", and the regular River Mall is not changed.

- Everyone in the match needs the map files, host included. Only pick it when all players have this version of the pack.
- It is a test build and has had little testing so far. Known: the outdoor ambience sound at one spot is missing, and the loading and briefing pictures are the regular River Mall ones.

## Antivirus

Windows Defender (or other antivirus) may flag the patched exe, `dinput8.dll` or `dsound.dll` because they are modified or unsigned files. This is a false positive.

1. Click More info (or Details).
2. Choose Run anyway / Allow, or add an exclusion for the game folder.
3. In Windows Security: Virus & threat protection → Protection history → find the blocked file → Allow on device.

## Server

Server, setup and the revival project itself:
https://github.com/bikedor/PC-Splinter-Cell-Pandora-Tomorrow-Revival

## Credits

- Based on [Joshhhuaaa / Enhanced SCPT Versus](https://github.com/Joshhhuaaa/EnhancedSCPTVersus).
- Online protocol work is built on reverse engineering of the ubi.com system by Michał Kapała.
- Server implementation based on DigitalCyberSoft / ubi-gs-go.
- Online revival, controller support, mouse fix, widescreen 3D view and HUD, motion-tracking fix, frame rate fix, lock-out timer, the Xbox River Mall port and the replacement `eax.dll` by Dorian_D.
- Development help from Claude (Anthropic) and Grok (xAI): reverse engineering, code, testing analysis and documentation.
- DSOAL and OpenAL Soft by Chris Robinson and contributors (LGPL). Exact versions, sources and license texts are listed on the release page and in the pack's `Licenses` folder.

# <img src="Images/icon.png" width="32"> Enhanced SCPT Versus — Online

Client build of [Joshhhuaaa's Enhanced SCPT Versus](https://github.com/Joshhhuaaa/EnhancedSCPTVersus) 1.4 for the self-hosted Pandora Tomorrow server.

Gameplay, bug fixes, and maps are Josh's work. This repository only adds the small client change needed to connect to the revival server, so you can play online without Radmin VPN or ZeroTier.

## What changed from Josh's v1.4

- Login timeout raised from 10 seconds to 120 seconds (required). The game no longer gives up while the server is answering.

An optional host-side NAT ping change (25 seconds → 5 seconds) may be added later. Only the host needs that one; it is not in the current release.

## How to connect

1. In the System folder, open `shadowstrike_static_retail.exe`.
2. Windows will likely ask for a firewall exception. Allow it.
3. Create a profile when prompted.
4. The game may start a Spy tutorial. Press Escape to open the in-game menu and leave the tutorial.
5. Select **ubi.com** and create a new account.
6. The account is created and the game logs into the revival server.

## Server

Server, hosts-file steps, and setup:  
https://github.com/bikedor/PC-Splinter-Cell-Pandora-Tomorrow-Revival

## Antivirus

Windows Defender (or other antivirus) may flag the patched exe as suspicious because it is a modified, unsigned binary. This is a false positive. If a warning appears:

1. Click More info (or Details).
2. Choose Run anyway / Allow, or add an exclusion for the System folder.
3. In Windows Security: Virus & threat protection → Protection history → find the blocked file → Allow on device.

## Credit

Based on [Joshhhuaaa / Enhanced SCPT Versus](https://github.com/Joshhhuaaa/EnhancedSCPTVersus).

Online protocol work is built on reverse engineering of the ubi.com system by [Michał Kapała](https://github.com/michal-kapala).

```markdown
# <img src="Images/icon.png" width="32"> Enhanced SCPT Versus — Online

Client build of [Joshhhuaaa's Enhanced SCPT Versus](https://github.com/Joshhhuaaa/EnhancedSCPTVersus) 1.4 for the self-hosted Pandora Tomorrow server.

Gameplay, bug fixes, and maps are Josh's work. This repository only adds the small client change needed to connect to the revival server, so you can play online without Radmin VPN or ZeroTier.

## What changed

- Login timeout raised from 10 seconds to 120 seconds.  
  The game no longer gives up while the server is answering.

An optional host-side NAT ping change (25 s → 5 s) may be added later. Only the host needs that one. It is not in the current release.

## How to connect

1. In the **System** folder, open `shadowstrike_static_retail.exe`.
2. Allow the Windows firewall exception if it appears.
3. Create a profile when asked.
4. If the Spy tutorial starts, press **Escape**, then leave it from the in-game menu.
5. Select **ubi.com** and create a new account.
6. The account is created and the game logs into the revival server.

## Server

Server, hosts-file steps, and full setup:  
https://github.com/bikedor/PC-Splinter-Cell-Pandora-Tomorrow-Revival

## Antivirus

Windows Defender (or other antivirus) may flag the patched exe because it is a modified, unsigned binary. This is a false positive.

If a warning appears:

1. Click **More info** (or Details).
2. Choose **Run anyway** / **Allow**, or add an exclusion for the System folder.
3. In Windows Security: **Virus & threat protection** → **Protection history** → find the blocked file → **Allow on device**.

## Credit

- Based on [Joshhhuaaa / Enhanced SCPT Versus](https://github.com/Joshhhuaaa/EnhancedSCPTVersus).
- Online protocol work is built on reverse engineering of the ubi.com system by [Michał Kapała](https://github.com/michal-kapala).
- Server implementation based on [DigitalCyberSoft / ubi-gs-go](https://github.com/DigitalCyberSoft/ubi-gs-go).
```
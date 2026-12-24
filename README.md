# Enhanced SCPT Versus — Online

> **Built with Grok and Claude.** Grok (xAI) and Claude (Anthropic) worked on this project with Dorian_D: reverse engineering, code, testing analysis and documentation.

Joshhhuaaa's [Enhanced SCPT Versus 1.4](https://github.com/Joshhhuaaa/EnhancedSCPTVersus), ready to play online on the self-hosted Pandora Tomorrow revival server. No Radmin VPN, ZeroTier, hosts-file edits or port forwarding needed.

Gameplay, bug fixes and maps are Josh's work. This pack adds what's needed to play online, plus the quality-of-life additions below.

**Everything is in one download.** The pack is the full game, already set up for the revival server, with dedicated and headless servers, the mouse fix, the widescreen fixes, the Xbox River Mall map, neku's silent mine fixes the PS2 Chaos Theory maps Station, Orphanage, Factory and Missile Strike and the unofficial map Death Valley included. Extract it and play; there is nothing else to install or patch.

**[Download the latest release](https://github.com/bikedor/EnhancedSCPTVersus-Online/releases/latest)** — the release page has the full guide: hosting, dedicated servers, controller settings, troubleshooting and known issues.

Work in progress. Online play is much more reliable than in earlier builds, but expect the odd connection gremlin while testing continues.

## New in the December 24 update (build 168)

Please update so that everyone stays on the same build. It has three new maps and newer files for Station and Orphanage, and a player whose map files differ from the server's cannot load that map. **Already have the pack?** Use the update zip (see Quick start): it keeps your key bindings and settings. **Server owners:** update the server's `dinput8.dll` and map files too.

- **Three new maps.** **Factory** and **Missile Strike** from PS2 Chaos Theory, in all three modes: the PS2 layout, objectives, doors, lasers, cameras, lighting, sounds and last-objective music. Thanks to johnpork for the PS2 map files. **Death Valley**, an unofficial Pandora Tomorrow map from the game's own days (Extraction only), found by (ghost writer) and passed on by neku. Dedicated servers: `!map factory`, `!map missile`, `!map valley`.
- **Station and Orphanage.** Simpler collision shapes on props (less snagging), props now show in thermal and electric vision, and many small fixes.
- **No more "Run as administrator" for the CD key.** The game saved the key where only an administrator may write, so for everybody else it asked again and again. It is now saved for your own Windows user, and a key saved earlier as administrator is taken over.
- **New voice chat.** Clearer sound, soft speech gets through, and it adapts to each player's connection. Players on an older build still hear you with the old sound.
- **Keys for each side** (asked for by neku). F12 > Mouse/Keys > Separate spy/merc keys: the game's Keyboard page gets the tabs SPY KEYS and MERC KEYS, and the right list is used by itself when you change sides. (Build 167: the tabs now react to a mouse click in full screen.)
- **The controller is safe from the Keyboard page.** Changing keys in the game's options no longer breaks controller buttons, and key lists damaged that way repair themselves.
- **Controller look sensitivity** in F12 > Controller. The game's mouse sensitivity no longer changes it.
- **Burst fire on X / Square / Y** can be switched off in F12 > Buttons, so the button only reloads.
- **The mercenary's flashlight no longer shines through thin walls and doors.** Props lit at a shallow angle can look a little darker than before, and a player standing right behind a thin wall can still catch a faint light. If the light looks wrong on your PC, set `LightThroughWalls=1` under `[Display]` in `System\pt_controller.ini` and tell us.
- **Use / Leave prompt and the mercenary's mine menu** (found by neku). An earlier wheel scroll or the flashlight button no longer moves the selection by itself, and W/S work at every walking speed.
- **Scoreboard.** F11, or hold Back on a controller, shows every player's lives and objectives or kills. F12 > Stats can also show frame rate, ping and network numbers.
- **Scoreboard size** (asked for by Wickedness). F12 > Stats > Scoreboard size: 50 to 150 percent in steps of 10. 100 is the size it always had.
- **Gadget menu stays up** (asked for). F12 > Buttons > Gadget menu stays up: when on, the controller's gadget menu stays up for as long as L3 is held, so you can pick again without letting go. Off by default.
- **Real ping and jitter.** The network display (F12 > Stats > Show network) now shows the real round trip. The game's own ping rose to 200-350 ms whenever the other side had little to send, always in the lobby room and in quiet stretches of a match, although the line was the same. Only the display changed, nothing about the network. Jitter shows "--" in the lobby room, where there are too few packets to measure it.
- **Dedicated (headless) servers.** Tazejump protection now works fully, Revenge rematches start as fast as normal matches, and the "objectives locked" countdown starts over when the alarm goes off again. Voice in the lobby room now reaches both teams right after a server start: `Start headless server.bat` has a new start line, so server owners should replace theirs with the one in this pack.
- **Smaller fixes.** Marker texts such as "Access denied" no longer tear apart; the hologram beam on River Mall no longer runs too fast above 30 frames a second; the laser beam picture no longer spills a faint square; Xbox River Mall's spy spawn and vents are quieter; the lock-out timer shows on the spy tutorial.

## New in the December 22 update (build 153)

- **Pulled back during a knockback or a climb.** If you were shot while a charge was throwing you back, and lived, the server could pull you back to where the charge hit you and play the whole knockback again, while on your own screen you were already up. So you could be shot in a place you were not in. Climbing over something had the same problem when you were hit or switched your vision mode on the way. The server and the other players' PCs played your last actions a second time; now only the new one is played (`ReplayFix` under `[Movement]`; runs on the server and on every PC). Found in the logs of a 2v2 on December 21 and tested in our simulations; if you still get pulled back, please send your log. Thanks to Wicked for reporting it, and to KnockedRiver, BlackNight and TallyWhacker for their logs.
- **Server log.** A dedicated server that stayed up for several maps wrote the same lines over and over and filled its log in about ten minutes. Fixed.

## New in the December 21 update (build 152)

Four of these fixes run on the server.

- **Alt-tab crash fixed.** Since build 141 the game closed when you alt-tabbed, in the lobby or in a match, once the gadget menu's PlayStation or Switch button pictures had been loaded. They are now let go after every frame.
- **Freeze when leaving a lobby fixed.** The server list's automatic refresh could run while the online menu was still opening, and the game could hang. It now waits until the page has been on screen for 4 seconds. If the game ever hangs, wait 25 seconds before closing it: where it hangs is now written to `System\pt_controller.log` (lines starting `freeze:`).
- **River Mall spy spawn rubber-banding fixed.** Spies were pulled back again and again at the low duct openings (and other tight spots). The server's copy of a crouched spy was sometimes left standing, after a roll for example, and did not fit through. The host or server now crouches its copy when the spy has been crouched for a third of a second (`StanceFix` under `[Server]`; the host's setting counts).
- **Brushing past another player: the yank back is hopefully fixed.** When a charge missed by a hair, or two players bumped shoulders, the server's copies touched although nobody saw it, and one of them was pulled back a moment later. The host or server now follows each player's own position for a second after such a bump; walls still stop him (`BumpFollow` under `[Server]`; the host's setting counts). It works in our simulations but hasn't come up in a real match yet, so more games will give us the data. If you still get yanked back, please tell us. Thanks to Wicked for reporting it.
- **Killed during a knockback, you fall where you were killed.** A player shot dead while a charge threw him back jumped back to where he was hit, and only then fell (`DeathInPlace` under `[Movement]`; runs on the server and on every PC).
- **Auto snap can be switched off.** The PC game drifts your aim toward a moving enemy near the crosshair while you turn, and swings a spy round to the nearest visible mercenary as he raises his gun, but it never had the PS2 menu's "Snap Enemy" switch. F12 > Look or F12 > Mouse > Auto snap to enemy (`AutoSnap` under `[Gameplay]`). It is on, as the game ships, unless you change it, and only affects your own aim. Thanks to (ghost writer) for the idea.
- **"Security failure" on dedicated (headless) servers.** Mercenaries never got the message when a spy chaffed or shocked a camera, laser or motion sensor. The server now sends it (`SecurityFailureFix` under `[Server]`).
- **Detailed log, on for everyone.** If something odd happens in a game, Dorian_D may ask for your `System\pt_controller.log` (close the game, then send that file). It notes movement, network and game events with the player names in the match and server addresses. It does not hold passwords or what people say in chat, and it is never sent by itself: it stays on your PC unless you send it. At 8 MB it is renamed to `pt_controller.old.log` and a new one is started. `DetailLog=0` under `[Debug]` in `System\pt_controller.ini` turns it off.
- **PT Crash Analyzer.** If the game crashes, double-click `System\PT Crash Analyzer.exe`. It reads the logs and opens `pt_crash_report.txt`: which crashes happened, where, what they most likely mean, and what the game was doing just before. Send that report with `System\pt_crash.log`.

Thanks to dor-test and linebacker for testing these.

## New in the December 20 second update (build 141)

The new features in this one run on your own PC only.

- **Gadget menu for controllers, from the Xbox version.** Hold the left stick in (L3) and your four gadgets appear round the face buttons, each with its name. Press a face button to pick that gadget; letting go of the stick closes the menu. Spies get the green menu, mercenaries the amber one. It is the game's own Xbox menu: the PC version still had it but never showed it. On a wide screen it stays in the middle, as on a 4:3 screen. Keyboard and mouse play is unchanged. F12 > Controller > Gadget menu (hold L3), or `GadgetMenu` under `[Gameplay]`.
- **Button pictures that match your controller.** Xbox controllers show A B X Y. PlayStation controllers show the original PS2 Chaos Theory buttons (triangle, circle, cross, square), taken from the PS2 game itself. The Switch Pro Controller shows the Switch letters, each on the slot its button picks. F12 > Controller > Gadget menu buttons (`GadgetMenuButtons` under `[Gameplay]`): 0 = match the controller, 1 = Xbox, 2 = PlayStation, 3 = Nintendo Switch. A PlayStation controller that Windows sees as an Xbox one (through Steam or DS4Windows) shows A B X Y; set it to 2 for the PlayStation buttons.
- **Shocker roll fixed.** A spy who started a roll, took out the shocker and put it away again rolled on his own the moment it was away. Thanks to Wicked for finding it.

## New in the December 20 update (build 139)

Everyone needs this version, the host and servers included: the mercenary spawn and wall mine fixes run on each player's PC, the rest on whoever hosts, and the VPS server runs it too.

- **Mercenary spawns face the right way.** A joined mercenary sometimes started a round, or came back after dying, facing a wall or the way he was looking when he died. He now faces the way his spawn point does. On Station the four mercenary spawn points face the shutters.
- **Soft landings make no noise, as on PS2.** A spy who presses crouch as he lands no longer gives the mercenaries a sound arrow on the reticle. A normal landing still shows it.
- **Drops and falls of joined players.** Letting go of a ledge, long drops and walking off an edge no longer end with the player pulled back or yanked in mid-air.
- **Wall mines are heard, and sit close to the wall.** Mines placed low or at a shallow angle could end up inside the wall, silent and with no laser beam. They are now placed 2 units out from the wall, as the game does for spy traps, and a sound inside a wall is heard muffled instead of not at all.
- **Hosting while alt-tabbed:** lockout countdowns stay right for joined players, and joining such a host is quick again.


## New in the December 19 update (build 125)

Everyone needs this version, the host and servers included: it adds two maps, and the VPS server runs it too.

- **Fixed in the second December 19 build (build 125): your own sticky camera was faint when shot far away**, above all on a joined game. Walls between you and the camera muffled its turning noise, and on a joined PC the camera wasn't always recognised as yours. Now it goes by the camera you are looking through, and walls no longer muffle your own camera. If you have the first December 19 download, please update.
- **Two maps from PS2 Chaos Theory: Station and Orphanage**, each in its own slot in the map list, with the PS2 layouts, objectives, lighting, props, sounds and loading screens. On Orphanage, room alarms lock that room's terminals, tubes and bomb sites, as on PS2. On dedicated servers: `!map station` and `!map orphanage`.
- **PS2 last-objective music on these two maps**: the Chaos Theory songs for Sabotage, Extraction (one for spies, one for mercenaries) and Neutralization. The 12 Pandora Tomorrow maps keep their own music.
- **Network speed for 2v2.** The game's network limits were set for 2004 connections: a player hosting from his own game could send about 7,000 bytes a second in total, shared by every joined player, and a dedicated server about 8,000 for everyone. Now 45,000 for a player host, 60,000 for a dedicated server and 20,000 for a joined player, and the game only starts slowing down above 0.4 s ping (was 0.2 s). Dedicated servers and player hosts send 60 updates a second, so shots, tracers and events arrive sooner. The values are in `System\Default.ini`; if you keep your own Default.ini, run `Optional\Netcode settings\Apply netcode settings.bat` from your System folder (instructions in the pack readme).
- **Dedicated (headless) servers show bullet holes and shocker sparks again.** The server took every map for the game's start-up Entry map and never made the object that sends impacts to players, so hits did damage but left no mark. Player-hosted games were never affected.
- **Running jumps no longer snap a joined player back** after landing, and joined players no longer fall behind when the host runs at a high frame rate.
- **Terminal lights on Station and Orphanage:** joined players now see the same green (free) and red (locked) as the host.
- **High frame rates (up to 120):** ladder and pole slides, vaults and climbing, and the mercenary scope sway work as at 30. Joined players can now reach 120 too.
- **HUD:** several objective timers stack in a straight column as on PS2 Chaos Theory; on widescreen the radar sits at the screen edge.
- **Updating keeps your saved login.** The pack no longer includes `System\UbiAccounts.ini`, so copying a new version over your game doesn't wipe your account and password. A new install makes the file when you first log in.
- `pt_controller.log` gets one "net probe" line every 10 seconds while you are connected (network budget, ping, bytes sent), to help tune the network values. `NetProbe=0` under `[Debug]` turns it off.

## New in the December 15 update

- **Fixed in the second December 15 build: aiming felt inverted in the mercenary's scope while holding breath.** The first December 15 build caused it; please update if you have that one.
- **Reset to defaults in the F12 panel.** Every page ends with Reset this page and Reset ALL pages.
- **Mercenary scope: hold-breath sensitivity.** A look multiplier for while you hold your breath in the scope, for the mouse and the right stick (F12 > Mouse).
- **Tazejump, from the Xbox Live update.** A mercenary who stands up after a knockout, or is hit by the sticky shocker, is electrified. While he is, and for 2.5 seconds after, a spy who jumps, falls or roll-drops on him is blasted back and dies, and a spy cannot strike or grab him. This stops the double jump and the shock-then-jump combo, as on Xbox. On by default; `!tazejump off` / `!tazejump on` in the lobby chat. The host or server decides it, so the host or server needs this version.
- **`!stuck`.** Stuck inside an object (a flaw of the original game)? Type `!stuck` in match chat and stay still: after 5 seconds you are moved back to your team's spawn, with health, lives, ammo and gadgets unchanged. Cancelled if you move or are hit; once a minute per player; announced in chat. Only the host or server needs this version.
- **Sound going silent.** The game could lose all sound for the rest of a session at a map load, after it had been in the background. Its sound system is now protected from that. This fix is new.
- **Smoother mercenary recoil.** Each shot's kick now glides back as on Xbox instead of snapping back in one frame, which looked like signs and posters flickering. Only the view changes; where the shots go is the same.
- **Mercenary look clutch (controller).** Hold LB / L1 and the right stick turns 1.5 times as fast. Adjustable on the F12 Look page.

## New in the December 14 (second) update

- **`!resign` during a match.** Type it in chat and you are out for the rest of the round at once: you spectate instead of respawning, and nobody gets a kill or a score for it. If your team then has nobody left with lives, the round ends as the game always ends it. Works on any game hosted with this pack (the VPS, a dedicated room or a player's own game); only the host needs this version.
- **Spectator chat.** While you spectate, the latest chat lines show on the left of the screen for 15 seconds, so you can read replies (before, a spectator saw nobody's replies). F12 > Display > Spectator chat (`SpectatorChatOverlay=0` under `[Display]` turns it off). Needed on the spectating player's PC.

## New in the December 14 update

- **neku's silent mine fixes are now in the main pack.** The maps include his fixes for silent mines on Federal Bank, Deftech Belew, Cinema, Krauser Lab, River Mall, Mount Hospital, Museum, Schermerhorn, Vertigo Plaza and Warehouse. Before, they were a separate test download.
- **Everyone needs this version to play together on those maps, servers included.** The fixed maps are different files from the old ones, so players with the old maps can't load a match on them with someone who has the new ones. Please update.

## New in the December 13 (second) update

- **Knockout countdown.** While you are knocked out (jumped on, gassed by a sticky camera or a gas grenade, shocked, knocked out in a grab), a box below the middle of the screen counts down the seconds until you get up (10 seconds), as Chaos Theory shows. It goes away if a teammate revives you. F12 > Display > Knockout countdown (`KOTimer=0` under `[Display]` turns it off).
- **Sticky camera sound.** The camera's turning noise was played at half volume from where the camera is, while the game hears from your character, so it was faint or silent unless the camera was close. Spies now hear their own camera at full strength wherever it is, and mercenaries hear a spy's camera louder and from further away (200% by default, 100% = as the game shipped, up to 300%). F12 > **Sound** (the tab was called Voice); `StickyCamSpy` and `StickyCamMerc` under `[Sound]`. Only changes what you hear on your own PC.

## New in the December 13 update

- **Mouse: the game's turn speed limit is removed.** The game cut off fast mouse movement at a fixed top speed ("the faster you move, the less it turns"), which also made the sensitivity settings seem to do nothing. The view now follows the mouse at any speed, so quick movements turn further than before and you may want a lower sensitivity. F12 > Mouse > Remove turn speed limit.
- **Mouse: separate multipliers** for spy looking around, spy aiming the gun, mercenary looking around and mercenary scope (F12 > Mouse).
- **Mercenary scope: up/down as fast as left/right.** The game turned left/right more than twice as fast there (`ScopeEqualAxes=0` under `[Mouse]` gives that back).
- **Revenge on dedicated and headless servers:** `!revenge on` / `!revenge off` in the lobby chat. With Revenge on, a headless server plays the same map again with the teams swapped, then returns to the lobby.
- **PlayStation 5 DualSense vibration**, on USB or Bluetooth.
- **Spectating players can use the chat** (`SpectatorChat=0` under `[Server]` turns it off).
- **Pack check fixed:** the previous build wrongly told everyone the server's pack was older.
- **Higher refresh rate (test):** F12 > Display > Windows refresh rate opens full screen at your desktop's refresh rate (120 Hz, 144 Hz...), so the frame rate limit can go above 60. Restart the game after changing it. Off by default; above 30 frames a second is not tested in online matches.

## New in the December 12 update

- **In-game settings panel (F12).** Press F12 anywhere in the game, or hold Back + Start on a controller. Pages for the controller (vibration, deadzones, a live stick test), look speed (separate for spy and mercenary), mouse, display and voice. Works with keyboard, controller or mouse; changes apply at once and are saved when it closes. F12 no longer quits the game (`Enabled=0` under `[Panel]` gives the key back).
- **Microphone on/off** on the panel's Voice page: off means nobody hears you, and you still hear everyone. MIC OFF shows in the corner while it is off.
- **"F12: pack settings" note** on the game's menus (click it to open the panel), and a welcome box the first 3 starts.
- **Frame rate limit can be changed in the panel.** Anything above 30 has **not been tested in online matches**; the panel warns about it.
- **Pack check:** joining a server on a different pack build shows two lines in chat saying so (`PackCheck=0` under `[Network]` turns it off).
- **Lock-out message to spies keeps working** while the host's game is minimised, while the host is dead or spectating, and on a headless server.
- **One more headless-server crash guarded:** a mercenary's gun laser could crash a server with no window, the same kind of crash as the chaff one. Found by scanning the game before it happened in a match.
- **Checked for Windows 10.** Nothing in the pack needs Windows 11.
- **Xbox River Mall's fans show at their real speed.** For players who joined a server they looked about 5 times slower than they really turn, while the server still hit at full speed (`FanSpeedFix=0` under `[Network]` turns the fix off).
- **Controllers now work the menus:** right trigger = left click, left trigger = right click, D-pad = arrow keys, A = Enter, B = Escape, and either stick moves the pointer (`ControllerMenus=0` under `[Menus]` turns it off).
- **Headless servers play like a hosted game.** The game's own scripts switch off the spy trap, the spy-trap mine, the maps' alarm lasers, the noise maker, the sticky camera's gas direction and the hack terminals' reopening on a server with no window. A patched script file in `Optional\Headless server` turns them back on, on the server PC only.

## New in the December 11 update

- **Headless dedicated servers.** The game can now run as a server only, with no window, graphics or menus, for a PC or rented Windows server that stays on. Start it with `System\Start headless server.bat`. The match starts by itself when everyone is Ready, and after each match the players return to the lobby with the results page. See [Headless server](#headless-server).
- **Team changes show at once on a headless server**, even when switching quickly (before, this could end in "The game session is no longer available").
- **Results page after a match**, and the **"Waiting for players" screen** when a match loads, on a headless server.
- **Objectives no longer crash a headless server.** Starting on an objective used to crash the server and drop every player.
- **No more crash from a silent microphone** (a muted headset or a virtual audio device used to crash the game mid-match), and **chaff grenades no longer crash a headless server**.
- **Mouse: per-axis settings** `XScale` and `YScale` under `[Mouse]` in `System\pt_controller.ini` (left/right and up/down separately).
- **No more black blink in the menus**, when a menu changes page or when you pick a profile.
- **Steady 30 frames a second** (`MaxFPS=30` under `[Display]` in `System\pt_controller.ini`) instead of the game's own 30–31, and **headless servers update players 30 times a second** instead of 20.
- **Lighter logging.** Log files are kept open instead of reopened for every line, which had slowed the game on older PCs.

## New in the December 10 update

- **Dedicated servers.** Host a room without playing in it, like the original Xbox's dedicated host. The players in the lobby pick the map and mode with chat commands such as `!map krauser` and `!mode neut`. See [Dedicated servers](#dedicated-servers).
- **Server list refreshes by itself** every few seconds while it is on screen. No more pressing Refresh to see new rooms.
- **Dedicated rooms in the server list** show their name, the map and mode picked in chat, the real player count (0/4 when nobody has joined) and their state: J (Joinable) in the lobby, I (In Progress) during a match.
- **Motion tracking fixed on widescreen.** The mercenary's motion tracking shows each moving player at his true place and shape, with the corner brackets on the box. Before, the player in the box could look squeezed thin, with a ghost outline beside it.

## What you get

- **Connects to the revival server by itself.** A small `dinput8.dll` with `server.ini` points the game at the server.
- **Anyone can host.** The game checks in with the server every 5 seconds instead of 25, so players can join a host behind a strict router or a VPN, including after Revenge team swaps and map changes.
- **Dedicated servers.** See [Dedicated servers](#dedicated-servers).
- **Headless servers (new).** The game run with no window, for a server that stays on. See [Headless server](#headless-server).
- **Server list auto refresh.**
- **Login fix.** The ubi.com login timeout is 120 seconds instead of 10.
- **In-game settings panel (new).** F12 opens controller, look, mouse, display and sound settings over the game, with a microphone on/off switch.
- **Controller support.** Xbox, PlayStation and Nintendo Switch Pro controllers with the original Xbox button layout for spy and mercenary. Rumble on Xbox controllers, on the Switch Pro Controller over USB, and on the PlayStation 5 DualSense (USB or Bluetooth).
- **Gadget menu on L3 (new).** The Xbox version's gadget menu, with button pictures for Xbox, PlayStation (the original PS2 Chaos Theory buttons) and Switch Pro controllers.
- **Mouse fix for high polling rates.** Mice set to 500 Hz, 1000 Hz or higher used to barely move the view, and players had to turn their mouse down to 125 Hz. The game only used the last mouse report of each frame; the pack now adds them all up, so any polling rate works. No mouse software needed.
- **Frame rate fix.** On many Windows 10 and 11 PCs the game ran at 21–22 frames a second instead of its intended 30–31. It now runs at 30–31 on every PC, so everyone in a match moves at the same rate.
- **Knockout countdown (new).** While you are knocked out, a countdown shows the seconds until you get up.
- **Sticky camera sound (fixed).** Spies hear their own camera wherever it is, and mercenaries can hear a spy's camera turning.
- **Lock-out timer.** When a spy trips an alarm that locks the objectives, a padlock and a countdown show how long they stay locked, for spies and mercenaries alike. A new feature in the style of Chaos Theory; the PC game only ever showed a text message.
- **Widescreen 3D view.** On a 16:9 screen the game world used to be a 4:3 picture stretched sideways, so spies and mercenaries looked about a third too wide. Everything now keeps its proper 4:3 proportions, and you see a little more at the left and right instead.
- **Motion tracking on widescreen (fixed).** The mercenary's motion-tracking boxes show the moving player at his true place and shape, with the brackets on the box.
- **Widescreen HUD.** On a 16:9 screen the HUD keeps its proper shape, including the spectator view and the mercenary's mine menu.
- **3D audio restored.** Positional sound and EAX reverb work again on modern Windows (DSOAL with OpenAL Soft, plus a replacement `eax.dll` made for this pack).
- **Xbox River Mall (experimental).** The Xbox Live version of River Mall converted to PC, included as an extra map.
- **Silent mine fixes by neku** in the maps (new).
- **Borderless fullscreen.**

## Requirements

- Windows 10 or 11.
- **Microsoft Visual C++ 2015–2022 Redistributable, x86 (32-bit)**, needed by the 3D audio: https://aka.ms/vs/17/release/vc_redist.x86.exe. It must be the x86 one, even on 64-bit Windows, because the game is 32-bit.

## Quick start

1. Download the pack from the [latest release](https://github.com/bikedor/EnhancedSCPTVersus-Online/releases/latest) and extract the `Enhanced SCPT Versus 1.4` folder anywhere, for example `C:\Games`. Avoid `C:\Program Files`.
2. In the `System` folder, open `shadowstrike_static_retail.exe`. You do not need to run it as administrator.
3. Allow the Windows firewall exception on **both Private and Public** networks.
4. If the game asks for a CD key, type any random letters and continue.
5. Create a profile when prompted. If the Spy tutorial starts, press Escape and leave it from the in-game menu.
6. Select **ubi.com** and create a new account. The game logs into the revival server.

**Stuck at the CD key screen?** Close the game, run the exe as administrator, and type any random letters as the key. This has worked for the players who hit it, and it only needs doing once.

**Updating from an earlier pack?** If your pack is from December 18 or later, download the **update zip** (`Enhanced_SCPT_Versus_1.4_Update_2026-12-24.zip`) from the release page and extract it over your game folder. It replaces `System\dinput8.dll`, the readme and the changed map files and adds the new maps, so your key bindings, controller buttons and other settings stay as they are. With an older pack, download the full pack and extract it to a new folder. Everyone playing together should be on the same version.

## Dedicated servers

A dedicated server is a room run by a PC that only hosts: it doesn't take a team slot, and the players in the lobby run the match, as with the original Xbox's dedicated host.

**Hosting one:** go to Online → Create, tick **Dedicated server**, give the room a name and create it. That PC then shows the dedicated server screen; leave it running. Players join it from the Server List as usual.

**Picking the map and mode:** any player in the lobby types in everyone chat:

| Command | What it does |
| --- | --- |
| `!map krauser` | Changes the map. Part of a name is enough. |
| `!mode neut` | Changes the mode: `ext`, `sabo` or `neut`. |
| `!maps` | Lists the maps. |
| `!revenge on` / `!revenge off` | Turns Revenge on or off (a rematch on the same map with the teams swapped). `!revenge` alone shows the setting. |
| `!modes` | Lists the modes the current map has. |
| `!resign` | During a match, on any game hosted with this pack: you are out for the rest of the round (no kill or score for anyone). |
| `!stuck` | During a match, on any game hosted with this pack: stay still for 5 seconds and you are moved back to your team's spawn. |
| `!tazejump on` / `!tazejump off` | In the lobby, on any game hosted with this pack: the Xbox update's drop-attack protection. |

The server answers in chat as **Server**. The map and mode can only be changed in the lobby, before the match starts. Players press Ready in the lobby to start the match.

**In the Server List** a dedicated room shows its name, the map and mode picked in chat, the number of players (the host doesn't count, so an empty room shows 0/4) and its state in the **ST** column: **J** (Joinable) in the lobby, **I** (In Progress) during a match.

Everyone should be on this version: the host for the dedicated server and the chat commands, and the players so the list shows dedicated rooms' player counts correctly.

Settings in `System\pt_controller.ini`: `ChatCommands=0` under `[Server]` turns the chat commands off; `ServerListRefresh=0` under `[Menus]` turns the server list auto refresh off.

## Headless server

> **Gameplay patch (recommended):** without it, a headless server skips the spy trap, the spy-trap mine, the maps' alarm lasers, the noise maker, the sticky camera's gas direction and the hack terminals' reopening after an alarm. Copy `Optional\Headless server\System\_PC_\SBase.u` over the server's `System\_PC_\SBase.u` (keep the old one as `SBase.u.original`); the README in that folder has the steps. Players need nothing extra. On a rented Windows server use the headless server: a game running in a window is paused by Windows when Remote Desktop disconnects.

A headless server is the game run as a server only: no window, no graphics, no menus. It is meant for a PC or a rented Windows server that stays on, so there is always a room to join. It behaves like a dedicated server: no team slot, and the players in the lobby run the match.

- **Start it:** open `System\Start headless server.bat`. A small console window stays open while the server runs; close it to stop the server.
- **Playing:** players pick the map and mode in chat as above and press Ready. With at least 2 players, everyone Ready and a player on each team, a 5-second countdown shows in chat and the match starts. After the match everyone returns to the lobby with the results page and can play again.
- **Listing it online:** set `RoomID` under `[Server]` in `System\pt_controller.ini` to the room number the online server's operator gives you (0 = not listed).
- **Firewall:** allow the game on both Private and Public networks on the server PC. The game's port is UDP 8888.
- **Logs:** `System\pt_controller.log` and `System\pt_server.log`.

Headless servers are new and have been tested with 2 players over several rounds. Reports are welcome, with the logs, `System\pt_crash.log` and the report from `System\PT Crash Analyzer.exe`.

## Mouse

Josh's original pack advised setting your mouse to 125 Hz. With this pack you can leave it at any polling rate.

- The mouse feels **faster** than before at the same in-game sensitivity, because no movement is thrown away any more. Lower the in-game mouse sensitivity until it feels right.
- If the in-game slider can't go low enough, open `System\pt_controller.ini` and under `[Mouse]` set `Sensitivity=0.5` (or `0.25`).
- `HighPollingFix=0` under `[Mouse]` turns the fix off and gives the game's old behaviour.

Feedback is welcome: mouse model, polling rate, DPI and the sensitivity that felt right.

## Widescreen

On a 16:9 (or wider) screen the 3D view is drawn for your screen's real shape: characters and the level keep the same proportions as at 4:3, the view up and down is the same as at 4:3, and the extra width shows more at the sides. At 640x480 or any other 4:3 resolution nothing changes.

- The mercenary's motion tracking follows the same view: each moving player shows at his true place and shape, with the corner brackets on the box.
- `WidescreenView=0` under `[Display]` in `System\pt_controller.ini` turns it off (the old stretched picture).
- It only changes your own picture; it does not affect other players, and players with and without it can play together.

## Xbox River Mall (experimental)

The pack includes the Xbox version of River Mall converted to PC. It appears in the map list as its own map, "Xbox River Mall", and the regular River Mall is not changed.

- Everyone in the match needs the map files, host included. Only pick it when all players have this version of the pack.
- Known: the outdoor ambience sound at one spot is missing, and the loading and briefing pictures are the regular River Mall ones.

## Silent mine fixes (by neku)

The maps in `Packages\MapsXBOX` include **neku's** fixes for silent mines on 10 maps (Federal Bank, Deftech Belew, Cinema, Krauser Lab, River Mall, Mount Hospital, Museum, Schermerhorn, Vertigo Plaza and Warehouse). They have been part of the main pack since December 14.

- Everyone who plays together needs the same maps, the host and servers included.
- If you copy map files by hand, copy them **into** your existing `Packages\MapsXBOX` folder. Don't empty or replace the folder: the game needs its other maps there too (Entry, Lobby and the rest) and won't start without them.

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
- Online revival, dedicated and headless servers, controller support, mouse fix, widescreen 3D view and HUD, motion-tracking fix, frame rate fix, lock-out timer, knockout countdown, sticky camera sound fix, !resign, spectator chat, tazejump, !stuck, smooth mercenary recoil, the sound protection, the controller gadget menu and its button pictures, the shocker roll fix, the Xbox River Mall port and the replacement `eax.dll` by Dorian_D.
- Silent mine fixes in the maps by neku.
- Station, Orphanage, Factory and Missile Strike PC ports from PS2 Splinter Cell Chaos Theory by Dorian_D, with the PS2-version map files of **johnpork** ([@Lumbridge](https://github.com/Lumbridge), creator of the SCCT Map Manager) as reference. See also his work on the Chaos Theory decompilation: [OpenSCCT / scct-decomp](https://github.com/OpenSCCT/scct-decomp).
- Death Valley found by (ghost writer) and passed on by neku; its author is unknown.
- Voice codec: Opus (opus-codec.org), BSD licence.
- Development help from Claude (Anthropic) and Grok (xAI): reverse engineering, code, testing analysis and documentation.
- DSOAL and OpenAL Soft by Chris Robinson and contributors (LGPL). Exact versions, sources and license texts are listed on the release page and in the pack's `Licenses` folder.

# BearSim

An unofficial robotics simulator for exploring strategy and practicing with teammates. This repository hosts downloadable builds.

[Download the latest release](https://github.com/Gregadeaux/BearSim/releases/latest)

Choose the ZIP for your operating system. Extract the entire archive before launching. Everyone in a match should use the same version.

| Platform | Archive | Launch |
| --- | --- | --- |
| Windows x64 | BearSim-Windows.zip | BearSim.exe |
| macOS, Apple silicon and Intel | BearSim-macOS.zip | BearSim.app |
| Linux x86-64 | BearSim-Linux.zip | ./BearSim.x86_64 |

These are unsigned builds. The Mac application is not notarized. The Windows player was tested locally. Mac and Linux runtime testing is pending. Compare the archive hash against SHA256SUMS.txt in the same release before use.

## Play

- Click the title screen or press Enter or Xbox A. Choose Solo Practice to reach Robot Select. Press Esc or Xbox B to go back.
- Drag window edges to resize. F11 or the main menu toggles fullscreen.
- Choose Create Lobby to name a room, pick a game and host on your local network.
- Choose Join or Watch on another computer to browse. Select the lobby and press Enter to join or W to watch.
- Pan with WASD, orbit with right mouse drag, zoom with the wheel and follow robots with Tab.
- Up to six drivers can play. Historical seasons also have two human-player stations. Spectators use separate connections.
- If discovery is unavailable, choose the same game and enter the host IPv4 address. Use a trusted local network. Game traffic uses UDP 47724 and discovery uses UDP 47725.
- On Robot Select, press F1 for strategy analysis, F2 to change games and F3 to design autonomous routes.

Public builds use simplified field models. Robot performance and scoring are practice estimates. The player makes an optional public GitHub release check at launch. Offline practice and LAN play do not require GitHub.

BearSim is independent of FIRST and is not an official competition scoring or training tool.

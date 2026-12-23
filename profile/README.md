<p align="center"><img src="open-ape-logo.png" alt="Open-Ape" width="140"></p>

<h1 align="center">Open-Ape</h1>

<p align="center">Fan preservation projects for the Ape Escape games on PC.<br>
Original code only: no game files are ever included, and you always need your own copy of the game.</p>

<p align="center">
<a href="https://github.com/Open-Ape/open-ape/releases"><img src="https://img.shields.io/github/v/release/Open-Ape/open-ape?include_prereleases&label=Play%3A%20get%20the%20launcher&style=for-the-badge&color=2ea043" alt="Play: get the launcher" height="40"></a>
</p>

<p align="center">
<a href="https://discord.gg/NeUzz78wzC"><img src="https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
</p>

## Play

**Ape Escape 3** runs on Windows, from the image of your own disc (American version). Get the
[launcher](https://github.com/Open-Ape/open-ape/releases), choose the image, press *Get Ape Escape 3*, then *Play*.

It is an **early test version** and can stop in the middle of a level. Two people have played the first one, 0.1.0. One of them
played for almost two hours in one go, through 17 of the 21 stages and four of the eight boss fights, without a stop. What was tried in the
newest one by a person, what only by a script and what nobody has tried yet [is written down openly](https://github.com/Open-Ape/ae3-port#state).

## Projects

| Project | What it is | Status |
|---|---|---|
| [ae3-decomp](https://github.com/Open-Ape/ae3-decomp) | Matching decompilation of Ape Escape 3 (PS2): the game's code rebuilt as C and C++ that compiles to the same bytes as the original, for the American, European and Japanese version | [![NTSC-U](https://bytematch.dev/Open-Ape/ae3-decomp.svg?mode=shield&label=NTSC-U&measure=matched_code_percent&version=SCUS_975.01)](https://bytematch.dev/Open-Ape/ae3-decomp/SCUS_975.01) [![PAL](https://bytematch.dev/Open-Ape/ae3-decomp.svg?mode=shield&label=PAL&measure=matched_code_percent&version=SCES_536.42)](https://bytematch.dev/Open-Ape/ae3-decomp/SCES_536.42) [![NTSC-J](https://bytematch.dev/Open-Ape/ae3-decomp.svg?mode=shield&label=NTSC-J&measure=matched_code_percent&version=SCPS_150.96)](https://bytematch.dev/Open-Ape/ae3-decomp/SCPS_150.96) |
| [ae3-port](https://github.com/Open-Ape/ae3-port) | **Ape Escape 3 for PC**: the game's own code from ae3-decomp, compiled for Windows, with a renderer of its own. No emulation and no BIOS | Early test version, [stage 4 of 6](https://github.com/Open-Ape/ae3-port#state). [What was tried and what was not](https://github.com/Open-Ape/ae3-port#tried-and-not-tried-yet) |
| [open-ape](https://github.com/Open-Ape/open-ape) | **The launcher** for every Ape Escape game that gets a port. It recognises the disc image you made from your own copy, gets the port and starts it | [**Download**](https://github.com/Open-Ape/open-ape/releases): plays the American version of Ape Escape 3 |
| [reape3](https://github.com/Open-Ape/reape3) | Static recompilation of Ape Escape 3, used as a research tool to trace and check how the real game behaves | Playable on my PC, **not finished**: accuracy, speed and the rest of the game are still being worked on. Not the PC version |

Ape Escape 2 and Ape Escape: Pumped & Primed (and maybe Ape Escape 1) may follow later, each with a decompilation and a port
of its own, on the same launcher. Nothing has been started for them yet.

## How it fits together

- **ae3-decomp** rebuilds the game's code as readable source, function by function, checked byte for byte. Every function
  matches in all three versions since December 2026. Names and types come next.
- **ae3-port** compiles that source for the PC, the way OpenGOAL and OpenRAC brought their games to PC. Where the game
  talked to PlayStation 2 hardware, new code takes over, so widescreen, high resolutions and mods become possible.
- **open-ape**, the launcher, ties it together. The game's data stays on your own disc image, so nothing from the game is
  ever distributed.
- **reape3** runs the original program on a model of the PlayStation 2. Its recordings show whether the port does the same
  as the original. It is not the PC version.

## Contributing

Questions, ideas and help are welcome on [Discord](https://discord.gg/NeUzz78wzC). Each project's README and
CONTRIBUTING file explain how to set it up.

<sub>Open-Ape is an unofficial fan project. It is not affiliated with or endorsed by Sony Interactive Entertainment.
Ape Escape and PlayStation are trademarks of Sony Interactive Entertainment, used here only to identify the games
and the console.</sub>

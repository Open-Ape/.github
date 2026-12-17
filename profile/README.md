<p align="center"><img src="open-ape-logo.png" alt="Open-Ape" width="140"></p>

<h1 align="center">Open-Ape</h1>

<p align="center">Fan preservation projects for the Ape Escape games on PC.<br>
Original code only: no game files are ever included, and you always need your own copy of the game.</p>

<p align="center">
<a href="https://discord.gg/NeUzz78wzC"><img src="https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
</p>

## Projects

| Project | What it is | Status |
|---|---|---|
| [ae3-decomp](https://github.com/Open-Ape/ae3-decomp) | Matching decompilation of Ape Escape 3 (PS2): the game's code rebuilt as C that compiles to the same bytes as the original | [![NTSC-U code](https://bytematch.dev/Open-Ape/ae3-decomp.svg?mode=shield&label=NTSC-U%20code&measure=matched_code_percent&version=SCUS_975.01)](https://github.com/Open-Ape/ae3-decomp#status) [![PAL code](https://bytematch.dev/Open-Ape/ae3-decomp.svg?mode=shield&label=PAL%20code&measure=matched_code_percent&version=SCES_536.42)](https://github.com/Open-Ape/ae3-decomp#status) |
| Ape Escape 3 for PC | A native port built from ae3-decomp: the game's own code compiled for PC with its own renderer, no emulation | Planned |
| Open-Ape launcher | Point it at your own disc and play | Planned |
| [reape3](https://github.com/Open-Ape/reape3) | Research tool: a static recompilation of Ape Escape 3 used to trace and check how the real game behaves | Runs, slow; not the PC version |

Ape Escape 2 and Ape Escape: Pumped & Primed (and maybe Ape Escape 1) may follow later on the same launcher; nothing
has been started for them yet.

## How it fits together

- **ae3-decomp** rebuilds the game's code as readable source, function by function, checked byte for byte.
- The **PC port** compiles that source as a normal PC program, the way OpenGOAL and OpenRAC brought their games
  to PC, with its own renderer, so widescreen, high resolutions and mods become possible.
- The **launcher** will tie it together: it uses the game files from your own disc, so nothing from the game is
  ever distributed.
- **reape3** runs the original program on a model of the PlayStation 2; it helps research but is not the PC version.

## Contributing

Questions, ideas and help are welcome on [Discord](https://discord.gg/NeUzz78wzC). Each project's README and
CONTRIBUTING file explain how to set it up.

<sub>Open-Ape is an unofficial fan project. It is not affiliated with or endorsed by Sony Interactive Entertainment.
Ape Escape and PlayStation are trademarks of Sony Interactive Entertainment, used here only to identify the games
and the console.</sub>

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
| [ae3-decomp](https://github.com/Open-Ape/ae3-decomp) | Matching decompilation of Ape Escape 3 (PS2): the game's code rebuilt as C that compiles to the same bytes as the original | ![Code](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FOpen-Ape%2Fae3-decomp%2Fmain%2Fdocs%2Fprogress.json) |
| [reape3](https://github.com/Open-Ape/reape3) | Ape Escape 3 for PC through static recompilation, accuracy first | Developer preview: runs, still slow |
| Open-Ape launcher | Point it at your own disc and play | Planned |

Ape Escape 2 and Ape Escape: Pumped & Primed may follow later; nothing has been started for them yet.

## How it fits together

- **reape3** runs the original game code, translated to PC, against an exact model of the PlayStation 2 hardware.
- **ae3-decomp** reconstructs that code as readable source, function by function, checked byte for byte.
- The **launcher** will tie it together: it uses the game files from your own disc, so nothing from the game is
  ever distributed.

## Contributing

Questions, ideas and help are welcome on [Discord](https://discord.gg/NeUzz78wzC). Each project's README and
CONTRIBUTING file explain how to set it up.

<sub>Open-Ape is an unofficial fan project. It is not affiliated with or endorsed by Sony Interactive Entertainment.
Ape Escape and PlayStation are trademarks of Sony Interactive Entertainment, used here only to identify the games
and the console.</sub>

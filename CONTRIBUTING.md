# Contributing to Open-Ape

Open-Ape is a fan project working to preserve Ape Escape 3. No game files are included. You need your own copy of the game.

## Choose a project

- **[ae3-decomp](https://github.com/Open-Ape/ae3-decomp)** reconstructs the PlayStation 2 program in C and C++. Start with the [contribution guide](https://github.com/Open-Ape/ae3-decomp/blob/main/CONTRIBUTING.md) and [sourcing rules](https://github.com/Open-Ape/ae3-decomp/blob/main/LEGAL.md). Before working on a function, share its name or address in [Discord](https://discord.gg/NeUzz78wzC) so others can see who is working on it.
- **[reape3](https://github.com/Open-Ape/reape3)** is a static recompilation research tool. The public source includes a recompiler and runtime. It cannot build a playable game. See [Building](https://github.com/Open-Ape/reape3#building) for what you can test.
- **[.github](https://github.com/Open-Ape/.github)** holds the organization profile and shared guidance. A confusing explanation or a broken link is a good first contribution.

The native PC port is planned. The [decompilation status](https://github.com/Open-Ape/ae3-decomp#status) measures how much PS2 code matches the original. It does not measure progress toward a playable release.

## Send a change

1. Check the project's own instructions and search open issues and pull requests. Discuss larger changes before starting.
2. Fork the public repository and start a branch from its current default branch. Keep each pull request focused on one change or a small group of related functions.
3. Check your work. For matching changes, report the function names, results and unresolved field counts for each version you checked. Say which versions you could not check. For a tool fix, describe the failing case and the test that now passes. For documentation, check the links and preview the page.
4. Review the diff. Credit reused work and retain its license notices. Submit the pull request to the corresponding Open-Ape project and explain what you changed and why.

Keep disc images, game executables, generated game code, disassembly, game assets, saves, BIOS files and proprietary tools out of contributions, logs and attachments. Share a short text summary of a result when the output contains game data.

See [Support](https://github.com/Open-Ape/.github/blob/main/SUPPORT.md) for help and the [Code of Conduct](https://github.com/Open-Ape/.github/blob/main/CODE_OF_CONDUCT.md) for community expectations.

We took inspiration from [OpenRAC](https://github.com/OpenRAC), especially its separate guides for each game and its emphasis on reporting what contributors verified.

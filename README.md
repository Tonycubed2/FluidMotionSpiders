# FluidMotionSpiders

Procedural IK legs and wall / ceiling crawling for frostbite and dwarven spiders.
Split out of Fluid Motion: Pathfinding Overhaul (megakuutti, GPL-3.0).

**Requires FluidMotionNPC** (v6 or newer, API v1). Without it the plugin logs an error and does nothing.

- Every leg is placed on the ground by IK and steps on its own; the body tilts with the terrain.
- In combat a spider whose target is above it, out of navmesh reach, or that is stuck climbs walls and ceilings.
- Omni movement (on by default): spiders strafe and back up. Overrides spider movement speeds from other mods while on.
- Skeleton fit check: spider skeletons that don't match vanilla keep vanilla legs.
- `sExcludeRaces` in the INI leaves chosen races alone.
- FluidMotionNPC leaves a crawling spider alone (API claim), so the two never fight over it.

Supported runtimes: Skyrim SE 1.5.97, AE 1.6.1170, 1.7.99, 1.7.104, Skyrim VR 1.4.15.

Built by GitHub Actions (`.github/workflows/build.yml`); output is published to the `ci-out` branch.

<!-- gpl-notice -->
## License and copyright

FluidMotionSpiders is built on FluidMotionNPC, a fork of Fluid Motion: Pathfinding Overhaul by megakuutti (GPL-3.0); the original code is Copyright (C) megakuutti, changes Copyright (C) 2026 tonycubed2.

FluidMotionSpiders is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details: `LICENSE` in this repository, or https://www.gnu.org/licenses/gpl-3.0.html.

It is built with CommonLibSSE NG, which is licensed under GPL-3.0-or-later WITH the Modding Exception AND the GPL-3.0 Linking Exception (with Corresponding Source), so the plugin is distributed under GPL-3.0. Its complete source code is this repository: https://github.com/Tonycubed2/FluidMotionSpiders

# Research backlog

Links are candidates identified during planning; exact versions, licensing, availability and AstroFi compatibility must be verified before adoption. No direct end-to-end hardware proof yet.

| Candidate | Purpose | Evidence needed |
|---|---|---|
| [CPWI](https://www.celestron.com/pages/celestron-pwi-telescope-control-software) | Reference Windows mount control | AstroFi Wi-Fi connect, alignment, ASCOM sync behavior |
| [INDI Celestron AUX](https://drivers.indilib.org/mounts/celestron/celestron-aux/celestron-aux/) | Alternative direct mount control | AstroFi-specific commands, PID, guiding and EQ support |
| [INDIGO](https://github.com/indigo-astronomy/indigo) | Alternative control framework | Mount/camera drivers, current MCP capabilities |
| [Polaris](https://polaris-astro.app.br/) | Candidate integrated controller | Project maturity, dependencies, supported devices, live stacking and API |
| [CPWI Auto Aligner](https://www.kirisoft.pl/projects/cpwiautoaligner.html) | Candidate automated alignment | Actual workflow, compatibility and cold start |
| [ASTAP](https://www.hnsky.org/astap.htm) | Plate solving | Solve success with actual field, exposure and star density |
| [SharpCap](https://www.sharpcap.co.uk/) | Reference EAA | Camera support, live stacking, licensing, rotation and automation |
| [LUNA](https://github.com/OnStepNinja/LUNA) | Exploratory AI integration | Simulator, supported interfaces and safety model |

Important: initial alignment is not necessarily equivalent to ASCOM sync; Alt-Az rotation between frames can be registered, but intra-frame smear cannot be removed reliably. EQ operation with a wedge is unverified for AstroFi; do not tilt hardware before confirming controller support and mechanical safety. Reducer spacing, vignetting and rear clearance need measurement. Greater aperture provides resolution potential, not guaranteed superiority for wide nebulae.

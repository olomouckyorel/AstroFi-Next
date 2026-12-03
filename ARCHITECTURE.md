# Candidate architecture

Status: proposed, no hardware integration verified.

Home Assistant / browser / TV -> orchestration API -> deterministic session controller -> exclusive mount adapter and camera adapter -> plate solver / registration / stacking -> live image service. AI may suggest targets and parameters within limits, never issue raw motor commands or bypass interlocks.

Mount candidates: CPWI/ASCOM on Windows as reference; INDI Celestron AUX on Linux; INDIGO alternative. Evaluate Polaris as a possible integrated UI/pipeline; no commitment. Camera drivers must be verified for the selected hardware. ASTAP candidate solver. SharpCap reference for EAA, including rotation-aware stacking. Reuse existing PC/server; avoid extra hardware until required.

One controller owns mount at any time. State machine: disconnected, idle, aligning, slewing, settling, observing, parking, fault. Stop on lost communication, invalid coordinates, collision risk or stale telemetry. Physical supervision initially; no autonomous rooftop operation until rain, wind, secure mounting, cable clearance, safe parking, power/network failure and emergency stop are addressed. No solar pointing without dedicated verified solar safety procedures.

Data contract: timestamp, exposure, gain, frame ID, mount coordinates, solver confidence, quality metrics, calibration provenance and processing parameters. Keep original frames for reproducibility. Two display streams: rapid preview and cumulative stack. Mask uncovered areas, never synthesize astronomical structures. AI denoise must be labeled and checked against measured data.

# Adaptive Live Mosaic

Research hypothesis: prioritizing acquisition dynamically may improve the useful information shown over a fixed observing period, particularly with narrower-field higher-resolution optics.

Start with a bright region, then expand overlapping tiles, using WCS registration and calibrated blending. Maintain a coverage/exposure/confidence map; uncovered regions remain masked. Use a fast preview and cumulative quality stream. Schedule next tile by expected marginal information gain per second, accounting for slew/settle, rotation, saturation, noise, overlap and target visibility. Compare to fixed-grid and center-first baselines. Do not generate missing stars, filaments or textures. Any illustrative catalog overlay must be separately labeled and switchable.

Record time to first useful image, coverage, effective integration, SNR, resolution, seams and viewer preference at 30 s, 1, 5, 10 and 20 min. A larger aperture does not guarantee better wide-field images within a fixed budget; test the hypothesis. No required custom implementation until existing mosaic tools have been evaluated.

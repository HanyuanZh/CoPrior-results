# CoPrior: results

**Real-time deformable registration from partial surfaces**

CoPrior infers how a deformable object has moved everywhere, including its hidden surface and its interior, from a view of part of its surface. The motivating application is augmented reality in laparoscopic liver surgery, where tumours and vessels from a preoperative CT must follow the liver while the camera sees only a small part of it.

This repository shows results only. It contains no code, model weights or data, and does not describe the method. All rights reserved.

## Videos

[![A liver phantom bent by hand, with the rigid and the CoPrior overlay. Click for the video.](media/phantom_preview.gif)](media/phantom.mp4)

*<b>Liver phantom, phone video.</b> A deformable liver phantom, held and bent in both hands, filmed with a phone (one camera, 6 s); click the animation for the video. Left: the video. Middle: the phantom's model aligned rigidly. Right: CoPrior from the rigid pose. Yellow: the two ridges of the model; cyan: the ligament. In each frame the phantom is segmented with SAM 2 (hands removed), depth comes from Depth Anything 3 run on the whole video, and the rigid pose from surface ICP to that depth. Pose and deformation are averaged over 14 frames (7 before, 6 after), so this rendering is offline. There is no ground truth; the video is qualitative only.*

[![Clinician's manual alignment and CoPrior on a patient's laparoscopic video. Click for the video.](media/clinician_vs_coprior_preview.gif)](media/clinician_vs_coprior.mp4)

*<b>Patient, laparoscopic video.</b> 60 s at recording speed; the animation above is an 8 s excerpt, click it for the video. Left: the clinician's manual rigid alignment. Right: CoPrior, rigid ICP to the stereo surface followed by the non-rigid registration. White: the liver annotation in the image. Coloured outline and translucent fill: the registered liver; magenta and cyan: portal and hepatic veins; teal: the gallbladder, which no method uses. There is no ground truth of the deformation; the video is qualitative only.*

The same recording with the input, rigid ICP (the start shared by both non-rigid methods), DifFlow3D\* and CoPrior: [media/five_methods.mp4](media/five_methods.mp4).

<p align="center"><img src="media/patient_overlay.png" width="80%" alt="A patient's preoperative model registered with CoPrior"></p>

*A patient's preoperative model and the liver deformed by CoPrior, with five input cameras (schematic). In a held-out frame (amber camera): the clinician's manual alignment (red) and CoPrior (blue). There is no ground truth; mask overlap favours the clinician on two of three patients.*

## Accuracy and speed

One model, trained only on livers, runs in about 47 ms per case on one NVIDIA RTX A6000. Without knowing where the loads act, it reaches the lowest mean error of the compared methods on four datasets of real deformations, from livers to everyday objects. Surface reconstruction is not included in that time.

Registration error in mm. Mean and s.d. over five training seeds for CoPrior and the retrained methods (\*); the other methods have one run.

| Method | OpenCAS | Challenge | Pig | PokeFlex | Error ÷ reference, mean | worst | Time per case |
|---|---|---|---|---|---|---|---|
| Reference (no registration; rigid alignment on the challenge) | 7.31 | 5.53 | 14.4 | 10.3 | 1.00 | 1.00 | |
| NICP + TPS | 4.51 | 6.61 | 6.1 | 5.11 | 0.68 | 1.20 | 4.9 s |
| CPD | 6.27 | 5.32 | 5.89 | 5.87 | 0.70 | 0.96 | 222 ms |
| OAReg | 9.88 | 6.49 | 6.71 | 7.07 | 0.92 | 1.35 | 793 ms |
| FNSF | 8.5 | 6.76 | 6.06 | 4.68 | 0.82 | 1.22 | 108 ms |
| LIBR | 4.87 | 3.38 | 6.34 | 4.19 | 0.53 | 0.67 | 190 ms |
| LIBR+\* | 4.66 ± 0.04 | 3.58 ± 0.03 | 7.47 ± 0.17 | 4.07 ± 0.02 | 0.55 | 0.65 | 246 ms |
| PIVOTS\* | 5.08 ± 0.23 | 5.12 ± 0.27 | 5.85 ± 0.19 | 3.71 ± 0.01 | 0.60 | 0.93 | 1.14 s |
| V2S-Net\* | 4.89 ± 0.13 | 3.85 ± 0.08 | 5.33 ± 0.28 | 4.16 ± 0.10 | 0.53 | 0.70 | 25 ms |
| DifFlow3D\* | 4.37 ± 0.18 | 4.52 ± 0.07 | 5.51 ± 0.26 | 3.17 ± 0.04 | 0.53 | 0.82 | 304 ms |
| **CoPrior** | **3.31** ± 0.09 | **3.27** ± 0.05 | **5.25** ± 0.25 | **2.85** ± 0.08 | **0.42** | **0.59** | 47 ms |

Conditions:

- LIBR and LIBR+ are not told where the loads act. With their loads restricted to the posterior surface, where the padding of the challenge acts, as in the published LIBR entry (3.08 mm), they reach 2.97 and 3.18 mm on the challenge, LIBR+ with a narrower network. Given that knowledge they are more accurate than CoPrior there, the LIBR+ value within seed variation.
- Except on the challenge, the partial surface is rendered from the true geometry by a virtual camera, so these results do not cover the errors of a real depth sensor.
- On the pig, our model receives an insufflation field transferred from the training animals. Each baseline is run with and without that field, and the better of the two is reported, as fixed before the evaluation. V2S-Net and DifFlow3D, both without the field, are within seed variation of our model.
- On two further held-out pigs, one seed each, NICP with the same field is slightly more accurate on one of them.
- Measurement noise is the model's main weakness: on the challenge, most of its error comes from the sets with added noise.

![Examples on which CoPrior has the lowest error](media/qualitative.png)

*Examples on which CoPrior has the lowest error (seed 0; \* retrained on our simulations). Over all seed-0 cases it is lowest on 136 of 180 OpenCAS views and 128 of 232 PokeFlex cases (next: NICP 26, DifFlow3D 47). Colour: distance to the measured surface (grey: not scored). Numbers: error at internal markers (OpenCAS) or on the hidden surface (PokeFlex), mm. PokeFlex panels show the hidden side; there, Input shows the observed points through the surface.*

![Accuracy against run time](media/accuracy_vs_time.png)

*Accuracy against run time per case on one NVIDIA RTX A6000. Error relative to the reference (dashed), mean of four datasets; bars: ±1 s.d. over five seeds. Circles: learned (\*retrained on our simulations); square: physics-based; triangles: geometric. Shaded: slower and less accurate than ours. LIBR and LIBR+: not told where the loads act.*

## Paper

To be added.

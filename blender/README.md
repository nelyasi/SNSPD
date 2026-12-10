# SNSPD photon story – Blender project

`SNSPD_photon_story.blend` is the 3D scene behind the photon-story animation in the SNSPD tutorial:
one photon travels from the CW laser through the VOA and the 50:50 splitter into the ID281 CO cryostat,
is absorbed in the NbTiN nanowire, creates a hotspot, and is read out as a voltage pulse through the
40 K cryogenic amplifier, the control box and the ID1000 time controller.

Made with Blender 5.1 (EEVEE). Open the file and look at the `Photon Story` collection.

## Scenes and scales

| Part | Where in the file | Scale |
|---|---|---|
| Lab, cryostat cutaway, detector package | around the world origin | real size (1 unit = 1 m) |
| Fibre end over the meander | `PS Micro World`, z = −100 | 1 unit = 10 µm |
| Nanowire with Cooper pairs | `PS Nano World`, z = −300 | 1 unit = 100 nm |

Cameras: `PS CamA` (lab, frames 1–390), `PS CamC` (micro, 372–486), `PS CamD` (nano, 466–760),
`PS CamA2` (readout, 744–960).

## Physical parameters used

- Meander: NbTiN, 100 nm wide, 7 nm thick, 200 nm pitch (50 % fill), 75 lines in a 15 µm circle
- Cavity: 265 nm SiO₂ spacer on a 100 nm Au mirror
- Fibre: SMF-28, 9 µm core, 125 µm cladding, zirconia ferrule and split sleeve, self-aligned keyhole chip
- Cryostat: 40 K first stage (Cu plate, Al radiation shield, cryogenic amplifiers), ~2.5 K detector stage

Speeds, the number of Cooper pairs drawn and the 1550 nm colour are illustrative; dimensions are to scale.

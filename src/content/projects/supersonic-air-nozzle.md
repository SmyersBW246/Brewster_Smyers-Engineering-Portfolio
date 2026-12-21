---
shortTitle: Mach 1.7 Supersonic Nozzle
category: Aircraft & fluids
order: 3.5
featured: false
hero: /images/nozzle-mach-threeup.webp
heroGallery:
- src: /images/nozzle-mach-L-100psig.webp
  alt: RANS Mach field of the large nozzle at 100 psig, showing the jet expanding past the exit.
- src: /images/nozzle-cad-L.webp
  alt: Fusion CAD model of the large nozzle with its frame, bolts and acrylic window.
- src: /images/nozzle-toolpaths-L.webp
  alt: CNC toolpaths for the large nozzle, coloured by operation.
- src: /images/nozzle-mach-threeup.webp
  alt: Design-point Mach field for the S, M and L nozzles on one colour scale.
tileImage:
  src: /images/nozzle-mach-L-100psig.webp
  alt: RANS Mach field of the large nozzle at 100 psig, showing the jet expanding past the exit.
tileLine: "A planar Mach 1.7 air nozzle in three sizes, taken from gas dynamics to CAD, CAM, CFD and FEA."
role: "Personal project. I set the design goals and reviewed every result and drawing, and an AI coding assistant wrote the scripts"
period: Fall 2026 · In progress
tools:
- Fusion CAD and Haas VF-1 CAM
- SU2 (2-D Euler and RANS CFD)
- CalculiX (FEA)
- Python design calculator and browser simulator
facts:
- value: "Mach 1.70"
  label: Design exit Mach at 57.8 psig supply
- value: "1.680 to 1.681"
  label: RANS exit Mach for all three sizes
- value: "3 sizes"
  label: S, M and L with throats of 4, 5 and 7 mm
- value: "21 operations"
  label: Per size, in 5 Haas setups
figures:
- src: /images/nozzle-mach-threeup.webp
  alt: Design-point Mach field for the S, M and L nozzles on one colour scale.
  caption: Design-point Mach field for all three sizes from 2-D RANS, each at its own Mach 1.7 supply pressure and on one colour scale. Exit Mach is 1.681 (S), 1.680 (M) and 1.681 (L).
- src: /images/nozzle-sweep-1d.webp
  alt: One-dimensional sweep of exit conditions versus supply pressure.
  caption: The 1-D sweep shows the regimes as supply pressure rises. The flow is subsonic below 2.75 psig, has a shock in the diverging section up to 7.94 psig, is over-expanded up to design and under-expanded above it.
- src: /images/nozzle-cad-L.webp
  alt: Fusion CAD model of the large nozzle with its frame, bolts and acrylic window.
  caption: Size L in Fusion. Plenum 49 by 45 mm, 1/2 NPT inlet, a 3/4 in acrylic window and a 6061-T6 frame held by ten 1/4-20 bolts.
- src: /images/nozzle-toolpaths-L.webp
  alt: CNC toolpaths for the large nozzle, coloured by operation.
  caption: Size L toolpaths, 298,949 cutting moves across 5 programs on a 5.122 by 4.34 by 1.3 in stock.
- src: /images/nozzle-mach-L-100psig.webp
  alt: RANS Mach field of the large nozzle at 100 psig.
  caption: Size L at 100 psig, under-expanded. The flow inside matches design while the jet keeps expanding outside, peaking at Mach 2.41 about 14.4 mm past the exit before a recompression shock.
- src: /images/nozzle-jet-particles-L.gif
  alt: Animated particles moving through the large nozzle jet.
  caption: Animated particle view of the size L jet.
courses: []
title: Mach 1.7 Supersonic Air Nozzle
summary: A planar converging-diverging nozzle with an acrylic window, built to show a supersonic jet in a schlieren demo. Three sizes were designed, modelled in CAD, programmed for CNC and checked with CFD and FEA.
status: Design, CAD, CAM, CFD and FEA complete · Not yet built
concept: false
heroAlt: Design-point Mach field for the S, M and L nozzles on one colour scale.
heroCaption: Design-point Mach field for the three nozzle sizes, from 2-D RANS in SU2.
---

## Overview

One design method produced three nozzle sizes with exit Mach 1.70 at 57.8 psig supply. The small size uses an 8 degree wedge divergent contour and the medium and large use a minimum-length method of characteristics contour. Design mass flow is 28.3, 47.2 and 74.4 g/s and design thrust is 13.1, 21.9 and 34.6 N for S, M and L.

## Analysis

- 2-D Euler and Menter SST RANS in SU2 on a 54,000 cell fine mesh, with fine and coarse meshes agreeing to 0.02 percent.
- RANS exit Mach is about 1.1 percent below theory, which the analysis attributes to boundary-layer blockage.
- Mass flow is within 0.8 percent of the 1-D value for all sizes.
- Window and block were modelled in CalculiX with 10-node tetrahedra.
- Acrylic window safety factor at 125 psig is 15.8 (S), 11.8 (M) and 13.4 (L), checked against Roark plate formulas.
- Aluminum block safety factor at 125 psig is 2.6, 2.5 and 2.8.

## Open issue

Ten bolts at 60 in-lb clamp the window harder than the acrylic long-term guide of 10.3 MPa allows, so bolt preload, not gas pressure, sets the stress. Candidate fixes are a lower torque or a window cut slightly below the pocket depth. The fix is not chosen, so the nozzle has not been built.

## Links

- [Live project page](https://smyersbw246.github.io/boom-nozzle/)
- [Interactive simulator](https://smyersbw246.github.io/boom-nozzle/sim/)
- [Four-page report (PDF)](https://smyersbw246.github.io/boom-nozzle/Nozzle_Report.pdf)
- [Source repository](https://github.com/SmyersBW246/boom-nozzle)

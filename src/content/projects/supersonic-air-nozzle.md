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
figures:
- src: /images/nozzle-mach-threeup.webp
  alt: Design-point Mach field for the S, M and L nozzles on one colour scale.
  caption: Design-point Mach field for all three sizes from 2-D RANS, each at its own Mach 1.7 supply pressure and on one colour scale. Exit Mach is 1.681 (S), 1.680 (M) and 1.681 (L).
- src: /images/nozzle-mach-S-design.webp
  alt: RANS Mach field of the small nozzle at its design supply pressure.
  caption: Size S at design. RANS exit Mach is 1.681, 1.1 percent below theory, which the analysis attributes to boundary-layer blockage. Fine and coarse meshes agree to 0.02 percent.
- src: /images/nozzle-mach-M-design.webp
  alt: RANS Mach field of the medium nozzle at its design supply pressure.
  caption: Size M at design. RANS exit Mach is 1.680 and mass flow is 0.71 percent below the 1-D value. Euler exit Mach is 1.687.
- src: /images/nozzle-mach-L-design.webp
  alt: RANS Mach field of the large nozzle at its design supply pressure.
  caption: Size L at design. RANS exit Mach is 1.681 and mass flow is 0.69 percent below the 1-D value.
- src: /images/nozzle-sweep-1d.webp
  alt: One-dimensional sweep of exit conditions versus supply pressure.
  caption: The 1-D sweep shows the regimes as supply pressure rises. The flow is subsonic below 2.75 psig, has a shock in the diverging section up to 7.94 psig, is over-expanded up to design and under-expanded above it.
- src: /images/nozzle-cad-S.webp
  alt: Fusion CAD model of the small nozzle with its frame, bolts and acrylic window.
  caption: Size S in Fusion. Ten 1/4-20 bolts hold a 6061-T6 frame over the acrylic window. The window sits in a clearance pocket and is sealed by an O-ring.
- src: /images/nozzle-cad-M.webp
  alt: Fusion CAD model of the medium nozzle with its frame, bolts and acrylic window.
  caption: Size M in Fusion. Same layout as S with a larger 35 by 35 mm plenum and a 3/8 NPT inlet.
- src: /images/nozzle-cad-L.webp
  alt: Fusion CAD model of the large nozzle with its frame, bolts and acrylic window.
  caption: Size L in Fusion. Plenum 49 by 45 mm, 1/2 NPT inlet, a 3/4 in acrylic window and a 6061-T6 frame held by ten 1/4-20 bolts.
- src: /images/nozzle-toolpaths-S.webp
  alt: CNC toolpaths for the small nozzle, coloured by operation.
  caption: Size S toolpaths, 208,373 cutting moves across 5 programs on a 3.625 by 3.513 by 1.05 in stock.
- src: /images/nozzle-toolpaths-M.webp
  alt: CNC toolpaths for the medium nozzle, coloured by operation.
  caption: Size M toolpaths, 245,793 cutting moves across 5 programs on a 4.151 by 3.788 by 1.05 in stock.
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

## Problem

A schlieren demo needed a small supersonic air jet that runs off shop air. The goal was exit Mach 1.70 with a perfectly expanded jet at 57.8 psig supply, in a planar nozzle with a window so the flow can be seen.

## My role

I set the requirements, did the gas-dynamics design, built the parametric Fusion models, programmed the CNC toolpaths, and ran and checked the CFD and FEA for all three sizes.

## What I built

One design method produced three nozzle sizes with exit Mach 1.70 at 57.8 psig supply. The nozzle is planar with an acrylic window, so the jet can be shown in a schlieren demo. The small size uses an 8 degree wedge divergent contour and the medium and large use a minimum-length method of characteristics contour. Design mass flow is 28.3, 47.2 and 74.4 g/s and design thrust is 13.1, 21.9 and 34.6 N for S, M and L.

### Interactive simulator

Move the supply pressure and watch the flow regime change. The simulator is the live version of the design calculator, so it runs in the page below.

<div class="sim-embed"><iframe src="https://smyersbw246.github.io/boom-nozzle/sim/" title="Interactive Mach 1.7 nozzle simulator" loading="lazy" width="100%" height="640" style="border:1px solid #cfd6dd;border-radius:8px;background:#fff" allowfullscreen></iframe></div>

[Open the simulator in its own tab](https://smyersbw246.github.io/boom-nozzle/sim/)

### Design

- Design exit Mach 1.7 at 57.84 psig supply, with area ratio 1.338 and p0/pe of 4.936, for a perfect gas at 293 K supply.
- Throats are 4, 5 and 7 mm wide and 6, 8 and 9 mm deep, giving throat areas of 24, 40 and 63 mm squared.
- Inlet ports are 1/4, 3/8 and 1/2 NPT, and the cast acrylic windows are 1/2, 1/2 and 3/4 in thick.
- Below 2.75 psig the flow is subsonic. From 2.75 to 7.94 psig a normal shock sits in the diverging section. From 7.94 psig to design the jet is over-expanded and above design it is under-expanded.
- A boundary-layer estimate lowers exit Mach to about 1.68 to 1.69.
- Supply air must be dry, with a dew point of -40 C or lower, or condensation fog appears in the jet.

### CAD

The block, frame and window are parametric in Fusion for each size and exported as STEP. Ten 1/4-20 bolts hold a 6061-T6 frame over the acrylic window, which sits in a clearance pocket sealed by an O-ring.

### CAM for the Haas VF-1

Each size has five setups, which are block top, block bottom, frame underside, frame top and window. They are post-processed to Haas G-code with 21 operations per size. Size L uses a 1/4 in end mill for its largest features.

## Evidence

### CFD

- 2-D Euler and Menter SST RANS in SU2 on a 54,000 cell fine mesh, with fine and coarse meshes agreeing to 0.02 percent.
- RANS exit Mach is about 1.1 percent below theory, which the analysis attributes to boundary-layer blockage.
- Mass flow is within 0.8 percent of the 1-D value for all sizes.
- At 5 psig the 1-D theory predicts a normal shock in the nozzle, but RANS shows a smeared compression instead of a distinct shock.
- The Euler mass flow on M and L is likely not converged and is read as a low bound of 1.5 to 2 percent.

### FEA

- Window and block were modelled in CalculiX with 10-node tetrahedra.
- Acrylic window safety factor at 125 psig is 15.8 (S), 11.8 (M) and 13.4 (L), checked against Roark plate formulas.
- Aluminum block safety factor at 125 psig is 2.6, 2.5 and 2.8.
- At 250 psig, the 2x proof case, the window safety factors are 7.9, 5.9 and 6.7.
- CalculiX window stress is 0.756 (S), 0.722 (M) and 0.829 (L) of the simply supported value.

### Report and links

- [Four-page report (PDF)](https://smyersbw246.github.io/boom-nozzle/Nozzle_Report.pdf)
- [Interactive simulator](https://smyersbw246.github.io/boom-nozzle/sim/)
- [Live project page](https://smyersbw246.github.io/boom-nozzle/)
- [Source repository](https://github.com/SmyersBW246/boom-nozzle)

## Status

Design, CAD, CAM, CFD and FEA are complete for all three sizes. Ten bolts at 60 in-lb clamp the window harder than the acrylic long-term guide of 10.3 MPa allows, so bolt preload, not gas pressure, sets the stress. Candidate fixes are a lower torque of about 15 in-lb or a window cut slightly below the pocket depth. The fix is not chosen, so the nozzle has not been built.

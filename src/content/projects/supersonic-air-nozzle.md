---
shortTitle: Mach 1.7 Supersonic Nozzle
category: Aircraft & fluids
order: 3.5
featured: false
hero: /images/nozzle-mach-threeup.webp
heroGallery:
- src: /images/nozzle-mach-L-100psig.webp
  alt: Simulated air speed in the large nozzle at 100 psig, showing the jet still spreading out past the exit.
- src: /images/nozzle-block-L.webp
  alt: Close view of the large nozzle block on its own, with the flow channel cut into its face and no window or frame on top.
- src: /images/nozzle-assembly-L.webp
  alt: The full large nozzle assembly with the aluminum block, frame and see-through window stacked together.
- src: /images/nozzle-toolpaths-L.webp
  alt: CNC toolpaths for the large nozzle, coloured by operation.
tileImage:
  src: /images/nozzle-mach-L-100psig.webp
  alt: Simulated air speed in the large nozzle at 100 psig, showing the jet still spreading out past the exit.
tileLine: "A flat, see-through Mach 1.7 air nozzle in three sizes, taken from hand calculations to CAD, CNC programs, flow simulation and stress simulation."
role: "Personal project. I set the design goals and reviewed every result and drawing, and an AI coding assistant wrote the scripts"
period: Fall 2026 · In progress
tools:
- Fusion CAD and Haas VF-1 CNC programming
- Computer flow simulation (CFD) in the free SU2 program
- Computer stress simulation (FEA) in the free CalculiX program
- Python design calculator and browser simulator
facts:
- value: "Mach 1.70"
  label: Design exit speed, 1.7 times the speed of sound, at 57.8 psig supply
- value: "1.680 to 1.681"
  label: Simulated exit Mach for all three sizes
- value: "3 sizes"
  label: S, M and L with throats of 4, 5 and 7 mm
figures:
- src: /images/nozzle-mach-threeup.webp
  alt: Simulated air speed at the design pressure for the S, M and L nozzles on one colour scale.
  caption: Simulated air speed for all three sizes, each at the supply pressure that gives Mach 1.7, on one colour scale. The simulation includes wall friction. Exit Mach is 1.681 (S), 1.680 (M) and 1.681 (L).
- src: /images/nozzle-mach-S-design.webp
  alt: Simulated air speed in the small nozzle at its design supply pressure.
  caption: Size S at design. Simulated exit Mach is 1.681, 1.1 percent below theory, which the analysis puts down to the slow layer of air along the walls taking up some of the channel. Fine and coarse meshes agree to 0.02 percent.
- src: /images/nozzle-mach-M-design.webp
  alt: Simulated air speed in the medium nozzle at its design supply pressure.
  caption: Size M at design. Simulated exit Mach is 1.680 and mass flow is 0.71 percent below the simple textbook value. The friction-free simulation gives an exit Mach of 1.687.
- src: /images/nozzle-sweep-1d.webp
  alt: Textbook prediction of exit conditions versus supply pressure.
  caption: The textbook model shows how the flow changes as supply pressure rises. The flow stays below the speed of sound under 2.75 psig. Up to 7.94 psig a shock wave sits inside the widening section. Above that the jet leaves at lower pressure than the room up to design, and at higher pressure than the room above design.
- src: /images/nozzle-block-L.webp
  alt: Close view of the large nozzle block on its own, with the flow channel cut into its face and no window or frame on top.
  caption: Size L block with the window and frame removed. The air enters the large pocket on the left, squeezes through the narrow throat and then spreads out through the widening section to the exit. Small holes around the edge take the frame bolts.
- src: /images/nozzle-block-M.webp
  alt: Close view of the medium nozzle block on its own, with the flow channel visible.
  caption: Size M block on its own. It has the same layout as L but is smaller, so the channel, throat and widening section are easy to compare.
- src: /images/nozzle-block-S.webp
  alt: Close view of the small nozzle block on its own, with the flow channel visible.
  caption: Size S block on its own. Its widening section is a straight wedge instead of a curve.
- src: /images/nozzle-assembly-L.webp
  alt: The full large nozzle assembly with the aluminum block, frame and see-through window stacked together.
  caption: Size L fully assembled. The clear acrylic window (shown see-through here) sits over the channel and the aluminum frame clamps it down with ten bolts.
- src: /images/nozzle-cad-S.webp
  alt: Fusion CAD model of the small nozzle with its frame, bolts and acrylic window.
  caption: Size S in Fusion. Ten 1/4-20 bolts hold a 6061-T6 frame over the acrylic window. The window sits in a clearance pocket and is sealed by an O-ring.
- src: /images/nozzle-cad-M.webp
  alt: Fusion CAD model of the medium nozzle with its frame, bolts and acrylic window.
  caption: Size M in Fusion. Same layout as S with a larger 35 by 35 mm inlet chamber and a 3/8 NPT inlet.
- src: /images/nozzle-cad-L.webp
  alt: Fusion CAD model of the large nozzle with its frame, bolts and acrylic window.
  caption: Size L in Fusion. Inlet chamber 49 by 45 mm, 1/2 NPT inlet, a 3/4 in acrylic window and a 6061-T6 frame held by ten 1/4-20 bolts.
- src: /images/nozzle-toolpaths-L.webp
  alt: CNC toolpaths for the large nozzle, coloured by operation.
  caption: Size L toolpaths shown as the example. The other two sizes use the same five programs. There are 298,949 cutting moves on a 5.122 by 4.34 by 1.3 in piece of stock.
- src: /images/nozzle-mach-L-100psig.webp
  alt: Simulated air speed in the large nozzle at 100 psig.
  caption: Size L at 100 psig, well above design. The flow inside matches design, but the jet leaves at higher pressure than the room and keeps spreading outside. It peaks at Mach 2.41 about 14.4 mm past the exit before a shock wave slows it again.
- src: /images/nozzle-jet-particles-L.gif
  alt: Animated particles moving through the large nozzle jet.
  caption: Animated particle view of the size L jet.
- src: /images/nozzle-pitot-setup-iso.webp
  alt: Fusion model of the medium nozzle on a base plate with pressure gauges and tubing.
  caption: Hypothetical test setup only. Pressure taps along the channel feed a row of gauges. Not designed, built or tested.
- src: /images/nozzle-pitot-exit-closeup.webp
  alt: Close view of a pitot probe at the exit of the medium nozzle.
  caption: Hypothetical pitot probe at the nozzle exit. Not designed, built or tested.
courses: []
title: Mach 1.7 Supersonic Air Nozzle
summary: A flat air nozzle that narrows and then widens to push shop air past the speed of sound, with a clear acrylic side window so a light-and-mirror camera setup can show the shock waves. Three sizes were designed, modelled in CAD, programmed for CNC and checked with flow and stress simulations.
status: Design, CAD, CAM, CFD and FEA complete · Not yet built
concept: false
heroAlt: Simulated air speed at the design pressure for the S, M and L nozzles on one colour scale.
heroCaption: Simulated air speed for the three nozzle sizes at their design pressure, from SU2.
---

## Problem

I wanted a small supersonic air jet that runs off shop air and can be filmed with a light-and-mirror camera setup that makes shock waves and density changes visible. The goal was an exit speed of Mach 1.70, which is 1.7 times the speed of sound, at 57.8 psig supply. At that pressure the jet should leave at the same pressure as the room, so it comes out clean and straight. The nozzle had to be flat, like a channel sandwiched between plates, with a window so the flow can be seen.

## My role

I set the requirements, worked out the nozzle shape from the high-speed airflow equations, built Fusion models that resize from a few key dimensions, programmed the CNC toolpaths, and ran and checked the flow and stress simulations for all three sizes.

## What I built

One design method produced three nozzle sizes with exit Mach 1.70 at 57.8 psig supply. The channel narrows to a throat and then widens, which is what lets the air pass the speed of sound. It is flat with an acrylic window, so the jet can be filmed. The small size widens along straight 8 degree walls. The medium and large use a curved wall from a classic supersonic shape method that gives the shortest nozzle with an even exit flow.

- Thrust is the push the jet makes as it leaves. Design thrust is 13.1, 21.9 and 34.6 N for S, M and L.
- Mass flow is how much air goes through each second. Design mass flow is 28.3, 47.2 and 74.4 g/s.
- Mach number is air speed divided by the local speed of sound. Mach 1 is the speed of sound, and the throat is where the air first reaches it.

### Interactive simulator

Move the supply pressure and watch the flow pattern change. The simulator is the live version of the design calculator, so it runs in the page below.

<div class="sim-embed"><iframe src="https://smyersbw246.github.io/boom-nozzle/sim/" title="Interactive Mach 1.7 nozzle simulator" loading="lazy" width="100%" height="640" style="border:1px solid #cfd6dd;border-radius:8px;background:#fff" allowfullscreen></iframe></div>

The simulator also has a thrust gauge next to the Mach gauge. Thrust is the one number that keeps climbing as supply pressure goes up, because more air goes through each second and the jet leaves faster. The gauge reads in newtons and uses the same push-from-momentum-plus-pressure formula as the design calculator. At 57.8 psig it reads about 13.2, 21.9 and 34.5 N for S, M and L, and at 100 psig about 22.7, 37.8 and 59.6 N.

[Open the simulator in its own tab](https://smyersbw246.github.io/boom-nozzle/sim/)

### Design

- Design exit Mach 1.7 at 57.84 psig supply. The exit is 1.338 times the throat area, and supply pressure is 4.936 times exit pressure, for air at 293 K supply.
- Throats are 4, 5 and 7 mm wide and 6, 8 and 9 mm deep, giving throat areas of 24, 40 and 63 mm squared.
- Inlet ports are 1/4, 3/8 and 1/2 NPT, and the cast acrylic windows are 1/2, 1/2 and 3/4 in thick.
- Below 2.75 psig the air never reaches the speed of sound. From 2.75 to 7.94 psig a shock wave sits in the widening section. From 7.94 psig up to design the jet leaves at lower pressure than the room, and above design it leaves at higher pressure.
- Allowing for the slow layer of air along the walls lowers exit Mach to about 1.68 to 1.69.
- Supply air must be dry, with a dew point of -40 C or lower, or water condenses into fog in the jet.

### CAD

The block, frame and window for each size are Fusion models that resize from a few key dimensions, exported as STEP. Ten 1/4-20 bolts hold a 6061-T6 frame over the acrylic window, which sits in a clearance pocket sealed by an O-ring.

### CAM for the Haas VF-1

Each size has five setups, which are block top, block bottom, frame underside, frame top and window. They are post-processed to Haas G-code with 21 operations per size. Size L uses a 1/4 in end mill for its largest features.

## Evidence

### Flow simulation (CFD)

- CFD means computational fluid dynamics. It splits the air inside the nozzle into many tiny cells and works out the speed and pressure in each one. I ran it in the free SU2 program on a flat slice through each nozzle, so every result is a picture of how fast the air moves along the channel.
- The real air rubs against the walls, so I ran each size twice. One run ignores wall friction and the other includes it, along with a turbulence model, which is a set of equations that estimates how the churning air near the walls behaves. The friction run is closer to what the real nozzle should do.
- A finer grid of cells can change the answer, so I repeated the run on a coarse and a fine grid, and the fine one has 54,000 cells. The two agree to 0.02 percent, so the grid is not what sets the result.
- The slow layer of air along the walls takes up part of the channel, so exit Mach with friction comes out about 1.1 percent below the textbook value.
- That same slow layer lets a little less air through, so mass flow is within 0.8 percent of the textbook value for all sizes.
- At 5 psig the textbook model predicts a sharp shock wave in the nozzle, but the friction run shows a gradual pressure rise instead, because the slow wall layer smooths the shock out.
- The friction-free mass flow on M and L may not be fully settled, so I read the 1.5 to 2 percent difference as a low bound and not as an exact number.

### Stress simulation (FEA)

- Window and block were modelled in the free CalculiX program with 10-node tetrahedral elements.
- Acrylic window safety factor at 125 psig is 15.8 (S), 11.8 (M) and 13.4 (L), checked against standard hand formulas for flat plates.
- Aluminum block safety factor at 125 psig is 2.6, 2.5 and 2.8.
- At 250 psig, twice the working pressure, the window safety factors are 7.9, 5.9 and 6.7.
- CalculiX window stress is 0.756 (S), 0.722 (M) and 0.829 (L) of the value for a plate resting loosely on its edges.

### Links

- [Interactive simulator](https://smyersbw246.github.io/boom-nozzle/sim/)
- [Live project page](https://smyersbw246.github.io/boom-nozzle/)
- [Source repository](https://github.com/SmyersBW246/boom-nozzle)

## Status

Design, CAD, CAM, CFD and FEA are complete for all three sizes. Ten bolts at 60 in-lb clamp the window harder than the acrylic long-term guide of 10.3 MPa allows, so bolt clamping, not air pressure, sets the stress. Candidate fixes are a lower torque of about 15 in-lb or a window cut slightly below the pocket depth. The fix is not chosen, so the nozzle has not been built.

### Possible test setup (hypothetical)

This is only an idea for how the medium nozzle could be instrumented. It is not designed, built or validated, and nothing here has been tested. The last two pictures in the gallery come from a Fusion model I made to think the idea through.

The idea is to drill small pressure taps along the channel so that tubes carry the local pressure out to a row of gauges. A thin pitot probe, which is a small tube that points into the flow and reads the pressure of air brought to a stop, would sit at the exit. Together they could be compared with the simulated pressures and the exit Mach number. The tap positions, probe size, tubing and gauge choice are all placeholders until I decide what is worth measuring.



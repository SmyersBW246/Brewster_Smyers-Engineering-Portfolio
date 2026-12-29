---
shortTitle: Underwater Vehicle + Water Tunnel
category: Aircraft & fluids
order: 3
featured: true
hero: /images/auv-flow-viz.webp
heroGallery:
- src: /images/auv-flow-viz.webp
  alt: Laser-lit water tunnel photo of the model hull, with traced streamlines showing laminar attachment over the hull and transitional flow in the wake.
- src: /images/auv-cd-vs-re.webp
  alt: Plot of measured drag coefficient against Reynolds number from the wind tunnel, mostly between 0.67 and 0.73, with three points near 0.60 to 0.63 at low speed.
- src: /images/auv-windtunnel-setup.webp
  alt: The orange printed model mounted on a sting inside the clear wind tunnel test section.
- src: /images/auv-tunnel-assembled-2.webp
  alt: Top-down photo of the assembled clear acrylic water tunnel on a lab stool, with an orange honeycomb flow straightener at the wide end.
tileImage:
  src: /images/auv-flow-channel-front.webp
  alt: Isometric SolidWorks view of the water tunnel flow channel, a narrow inlet widening into a wider test section.
tileLine: "One of three main contributors on a six-person team: hull measured at a drag coefficient of 0.60 to 0.73 in the wind tunnel."
role: One of three main contributors, water tunnel design and individual hull concept
period: Fall 2026 · Completed
tools:
- SolidWorks
- Hand calculations
- Similarity scaling
facts:
- value: 1.10 m
  label: Full-size hull length
- value: ≤ 100 mm
  label: Test model length
- value: 267 N
  label: Buoyant force on the full-size hull, by hand
figures:
- src: /images/auv-cd-vs-re.webp
  alt: Scatter plot of drag coefficient against Reynolds number from about 8,400 to 58,400. Three points dip to 0.60 to 0.63 near Re 10,000; the rest rise slowly from about 0.67 to 0.73.
  caption: Measured drag coefficient against Reynolds number from our wind tunnel sweep. The shaded band is the 0.65 to 0.70 target. The best point inside it is 0.674 at Re 20,648 (7.96 m/s), and above Re 35,000 the curve levels off at 0.71 to 0.72. A startup point at Re 1,119 was left out as balance noise. Plotted from our raw test data.
- src: /images/auv-flow-viz.webp
  alt: Laser-lit side view of the model in the water tunnel with yellow traced streamlines, labelled laminar attachment over the top of the hull and transitional flow behind it.
  caption: Laser flow visualization in our water tunnel. Traces, drawn with a program written with Codex, stay attached over the hull, then become transitional in the wake. The camera could not focus well enough to measure the wake width.
- src: /images/auv-windtunnel-setup.webp
  alt: The orange printed model mounted on a sting inside the clear wind tunnel test section.
  caption: The model on its sting in the Dana wind tunnel, connected to the force balance.
- src: /images/auv-windtunnel-model.webp
  alt: Close-up of the orange 3D-printed hull model with its tail fins, inside the clear wind tunnel test section.
  caption: Close-up of the printed model in the test section. The side that faced the flow was the side printed against supports, so it was rough. Next time we would face the smooth side into the flow.
- src: /images/auv-matlab-geometry.webp
  alt: Four MATLAB panels of the proposed underwater-vehicle hull. Side view with nose, body and tail sections, circular front view, predicted flow pattern, and a summary giving length 1.10 m, diameter 0.20 m, L/D 5.5, frontal area 0.0314 square meters and wetted area 0.616 square meters.
  caption: MATLAB geometry sheet for my hull. The side view, front view and predicted streamlines all come from one set of hull dimensions. The flow pattern is a prediction, not CFD or a measurement.
- src: /images/auv-flow.webp
  alt: Qualitative predicted streamlines around the underwater hull.
  caption: My predicted flow pattern around the hull, drawn from the hull outline. It is a prediction to check against the tunnel, not CFD or a measurement.
- src: /images/auv-flow-channel-front.webp
  alt: Isometric SolidWorks view of the water tunnel flow channel, a long narrow inlet channel that widens into a wider test section with a hooked bracket hanging over it.
  caption: My SolidWorks model of the water tunnel flow channel. The narrow inlet runs into the wider test section where the model sits.
- src: /images/auv-flow-channel-rear.webp
  alt: Second isometric SolidWorks view of the flow channel from the opposite side, showing the test section dividers and a round port in the end wall.
  caption: The same channel from the other side, with the dividers in the test section and a round port in the end wall.
- src: /images/auv-flow-channel-top.webp
  alt: Top view of the flow channel in SolidWorks, a narrow inlet channel that flares out into a wide test section, with a round port near the inlet end.
  caption: Top view of the channel, showing the narrow inlet flaring out into the test section.
- src: /images/auv-tunnel-assembled-2.webp
  alt: Top-down photo of the assembled clear acrylic water tunnel on a lab stool, with an orange honeycomb flow straightener at the wide end, a contraction narrowing into the channel, and a round port at the far end.
  caption: The assembled water tunnel, built in clear acrylic on Nov 12. The orange honeycomb straightener sits at the wide inlet end, ahead of the contraction.
- src: /images/auv-tunnel-assembled-1.webp
  alt: Side photo of the assembled acrylic water tunnel resting on a lab stool, showing the inlet box with the orange honeycomb and the narrow channel running to the outlet box.
  caption: Side view of the built tunnel, from the inlet box with the honeycomb down the channel to the outlet box.
- src: /images/auv-tunnel-assembled-3.webp
  alt: Photo of the assembled acrylic water tunnel from the outlet end, with the outlet box in front and the honeycomb inlet box behind.
  caption: The built tunnel seen from the outlet end.
- src: /images/auv-tunnel-assembled-4.webp
  alt: Photo of the assembled acrylic water tunnel from a low side angle on a lab stool, showing the full length from inlet to outlet port.
  caption: Full length of the built tunnel, inlet to outlet port.
document: /documents/AUV_Project_Brief.pdf
courses:
- mech-313
title: Underwater Vehicle and Miniature Water Tunnel
summary: For Fluid Dynamics, my team designed the hull of an unmanned underwater vehicle (UUV) and a small water tunnel to test it in. I was one of its three main contributors and designed the water tunnel. We tested scale models in the wind tunnel for drag and in our water tunnel for flow visualization, and the hull's drag coefficient was inside the 0.65 to 0.70 target band through the middle speeds.
status: Completed · Wind tunnel tested
concept: false
heroAlt: Laser-lit water tunnel photo of the model hull, with traced streamlines showing laminar attachment over the hull and transitional flow in the wake.
heroCaption: Laser flow visualization in our water tunnel and the measured drag curve from the wind tunnel (top), then the model in the wind tunnel and the water tunnel we built in clear acrylic. Click any panel for full size.
---

## Problem

Underwater vehicles that map the seafloor or inspect pipes and tunnels often move very slowly, around 0.1 m/s when cruising and 0.5 m/s at most, so their cameras stay steady. Our class project asks for a hull that works at those speeds and can fit through narrow channels.

A 1.1 m vehicle is too big to test in a lab, so the project works at small scale. We design the full-size hull, test a model no longer than 100 mm in a water tunnel we build ourselves, and scale the results back up using similarity. All of the modeling is done in SolidWorks and all of the math is done by hand.

## My role

I was one of the three main contributors on a six-person team. I designed the water tunnel in CAD, did the hydrostatic, buoyancy and similarity calculations that set the test speeds, helped run the wind and water tunnel tests, and helped build the final presentation. A teammate owned the final hull design.

Before the team phase, I did my own research, hull concept and hand calculations. Those are the 1.10 m hull and the hydrostatics numbers in the concept sections below.

## What I built

### Hull concept

I compared three common types of underwater vehicles: streamlined torpedo hulls, multi-thruster vehicles that can hover and turn in place, and underwater gliders that move by changing buoyancy. Torpedo hulls have the lowest drag going forward, which fits a vehicle that has to save battery, so I started there.

My hull is 1.10 m long with a 0.20 m maximum diameter. It has three sections.

| Section | Length | Why |
|---|---|---|
| Rounded nose | 0.20 m | Slows the water gradually instead of hitting a flat face |
| Cylindrical middle | 0.65 m | Space for batteries, sensors and electronics |
| Tapered tail | 0.25 m | Lets the flow leave smoothly and keeps the wake small |

The tapered tail matters most for drag. A short, blunt tail makes the flow separate early and leaves a big wake. Spreading the taper over 0.25 m should delay that separation. For tight spaces, I proposed small side thrusters and a forward sonar sensor. I also placed the center of gravity just below the center of buoyancy so the hull rights itself if it rolls.

### Water tunnel

The tunnel is a small open-channel flume I designed in SolidWorks. It has to fit tight limits.

- **Size.** No longer than 400 mm, no wider than 200 mm, and no more than 2 L of water.
- **Test section.** Leak-free and clear, with the model sitting in steady, even flow.
- **Plumbing.** Easy to fill and drain, with 1/2 in fittings that connect to a variable-speed pump rated up to 90 L/min.

The design called for 5 mm (0.2 in) acrylic sheet, and the built tunnel is joined with epoxy and hot glue. The whole tunnel sits inside a lab bench tank, which catches any spills and holds the pump. A laser lights up the flow so it can be filmed, to see where it stays attached to the hull and where the wake starts.

The test section also sets how narrow the channel is. The class defines a narrow space as one where the vehicle blocks more than 10% of the channel's cross-section, so the tunnel width and water depth have to be sized around the model.

## Evidence

At the concept stage, I split the hull into a rounded half-ellipsoid nose, a cylinder and a cone, then worked out the hydrostatics for fresh water at a 5 m operating depth.

| Quantity | Result |
|---|---|
| Water pressure at 5 m (p = ρgh) | 49.1 kPa |
| Displaced volume | 27.2 L |
| Buoyant force | 267 N |
| Mass for neutral buoyancy | 27.2 kg |
| Center of buoyancy | 0.501 m back from the nose |

To hover without sinking or floating up, the full-size vehicle has to weigh about 27 kg. The center of buoyancy sits just ahead of the middle of the hull because the nose is fuller than the tapered tail.

The flow pattern in the figures is my prediction from this concept stage, not CFD or a measurement.

### Test results

The team's final hull is about 900 mm long at full size. We tested a 50 mm model in our water tunnel and a 1:3 model in the wind tunnel. Matching the Reynolds number in water would have needed 130 to 650 L/min, far more than the lab pump supplies, so the wind tunnel gave us the drag numbers and the water tunnel gave us flow visualization.

| Result | Value |
|---|---|
| Full-size Reynolds number, cruise to top speed | about 12,000 to 60,000 |
| Wind tunnel sweep | 3.25 to 22.5 m/s, Re about 8,400 to 58,400 |
| Peak drag force on the model | 2.6 N |
| Best drag coefficient inside the target | 0.674 at Re about 20,650 |
| Drag coefficient above Re 35,000 | 0.71 to 0.727, flat |
| Water tunnel | 400 mm long, 1.737 L, passed the leak test |

The drag coefficient was inside the 0.65 to 0.70 target from about Re 16,000 to 30,000, slightly above it (up to 0.727) at higher speeds, and mostly below it near cruise (0.60 to 0.63). It rose gradually with no sudden jump, which suggests the flow did not change abruptly over this range. In the water tunnel, laser-lit flow stayed attached along the hull before becoming transitional in the wake. Scaled up to the full hull in seawater, that is about 0.4 N of drag at 0.1 m/s cruise and about 10 N at 0.5 m/s top speed.

### Reading the graph

- **Startup point (left off).** At Re 1,119 the force was only 0.0013 N, which is within balance noise, so its drag coefficient of 0.99 is not meaningful.
- **Three low points.** At Re 9,652, 10,819 and 11,432 the drag coefficient is 0.60 to 0.63. The forces are only 0.06 to 0.09 N, where a few thousandths of a newton of noise or zero drift moves the result noticeably. Two of the three are repeat runs taken after the top-speed run. We cannot tell from this data whether the dip is real.
- **Reference area.** These coefficients use length times diameter (0.012 m²). Using the frontal area (0.00126 m²) would make every value about 9.5 times larger, roughly 6.4, so compare them only with numbers on the same basis.
- **Side force.** A symmetric hull pointed straight into the flow should read close to zero normal force. Ours reached about 22% of the drag force, which points to the model sitting at a slight angle, possibly with some effect from the fins.
- **Other error sources.** The model moved slightly in its mount (we taped it), the side facing the flow was rough from print supports, and no mount drag was subtracted because we judged it negligible.

The raw wind tunnel log and our drag coefficient table are in the [test data workbook](../../documents/AUV_WindTunnel_Data.xlsx).

## Status

Completed in December 2026 with a final presentation. If we did it again, we would print the model with its smooth side facing the flow, fit it snugly in the mount, give it more room in the water tunnel, and film the wake so we could measure its width.

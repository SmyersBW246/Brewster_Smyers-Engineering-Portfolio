# Brewster Smyers, engineering portfolio

I'm a mechanical engineering student at Bucknell (class of 2028). This is the source for my portfolio site, which has my projects in machining, molding, fluids and simulation, along with the coursework behind them.

**[Open the live site](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/)**

[![Aluminum coaster mold, machined on a Haas mill from my G-code](public/images/coaster-mold-photo-top.webp)](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/ack-coaster-mold/)

## Projects to start with

| Project | What I did |
|---|---|
| [Coaster injection mold](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/ack-coaster-mold/) | Designed the mold, programmed it in Mastercam and had it machined in aluminum on a Haas mill from my G-code |
| [Micro-drone chassis](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/micro-drone-chassis/) | Pressed a chopped-carbon frame in a 3-part compression mold I designed and printed |
| [CAM Tutor](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/cam-tutor-fusion-addin/) | Built a Fusion add-in with Claude Code that plans CNC toolpaths and cites a rule for each choice |
| [Mach 1.7 nozzle](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/supersonic-air-nozzle/) | Took a supersonic nozzle from hand calculations to CAD, CFD, FEA and G-code |
| [Underwater vehicle and water tunnel](https://smyersbw246.github.io/Brewster_Smyers-Engineering-Portfolio/projects/autonomous-underwater-vehicle/) | Designed the water tunnel as one of three main contributors on a six-person team |

## How the site is built

The site is static and made with [Astro](https://astro.build/). Each project is one Markdown file in `src/content/projects/`, and the pages are generated from those files. I used AI coding assistants to build and maintain it, and I decide what goes on it and check each page against the evidence I have.

A push never changes the live site. Publishing is a separate GitHub Actions workflow that I start by hand, and it checks the content, builds the site and verifies the build before it deploys.

```bash
npm ci
npm run dev
```

| Folder | Contents |
|---|---|
| `src/` | Pages, components, project and course content |
| `public/` | Photos, drawings and downloads |
| `scripts/` | Content and build checks |
| `docs/` | Deployment guide, and the build log in `docs/build-log/` |

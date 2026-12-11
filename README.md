# Showcase: show tools I build for the club

**Live demo: [joelkinghorn.com](https://joelkinghorn.com)**, my portfolio built as a working desktop OS (and a separate phone OS on mobile), with my projects, live progress and my KHONTROL music player.

[![joelkinghorn.com desktop](media/joelkinghorn-desktop.png)](https://joelkinghorn.com)

I'm Alexander Kinghorn (KHONTROL). I run lighting, audio and video at the Mr Jones nightclub in Miami and at DAER at Seminole Hard Rock Hollywood, and I build my own show tools around that job. I build them with small teams of Grok Bot agents that drive Claude Code. The teams work on their own branches and open pull requests, and I decide what gets merged.

Most of the code lives in private repos in the [KHREATIVE-SOLUTIONS](https://github.com/KHREATIVE-SOLUTIONS) GitHub org, so this repo is the showcase: what each tool does, what it's built with, how far along it is, and screenshots of each one running. None of the apps here has been run in front of a live crowd yet, and I say so under each project.

- X: [@khontrolmusic](https://x.com/khontrolmusic)
- Links: [linktr.ee/khontrol](https://linktr.ee/khontrol)
- GitHub: [TakeKhontrol](https://github.com/TakeKhontrol)

| Project | What it is | Status |
|---|---|---|
| [Intelligent Lighting System](#intelligent-lighting-system) | Audio-reactive lighting engine with a 3D previs | Working on a bench with a 3D preview; not yet used live |
| [GMA2 Show Programmer](#gma2-show-programmer) | Lua plugins and an MCP link for grandMA2 | Built and run live on onPC; pads not yet pressed |
| [Cuefloor](#cuefloor) | Venue ops web app, starting with Rider Reader | In build, test data only |
| [Khreatives VJ](#khreatives-vj) | AI-driven VJ engine for an LED wall, Resolume style | In progress (early build); 25 backlog items built on branches |
| [VJ / LED wall visuals](#vj--led-wall-visuals) | Visuals produced for the LED wall at the Mr Jones nightclub in Miami | Content for the wall, made separately from the VJ app |

---

## Intelligent Lighting System

**What it does.** A real-time lighting engine for EDM. It listens to the music, works out what the drums and the sound are doing and where the song is (intro, build, drop, breakdown), then picks a look from a tag-based library and drives the rig over Art-Net. There are no hardcoded cues. Fixtures default to dark, so light is always intentional. A built-in 3D previs shows exactly what the engine is sending, so I can test without touching real fixtures.

![Previs on the drop](media/ils-visualizer-drop.png)

![Previs on the build-up](media/ils-visualizer-buildup.png)

[Watch the 20 s clip (MP4)](media/ils-audio-reactive-previs.mp4)

![Audio-reactive previs, 20 s](media/ils-audio-reactive-previs.gif)

*Captured on a headless test machine with a short test track I synthesised (kick, snare roll, riser, drop), not a real song, on the generic "Club Night" demo rig. The status chips read "DMX stalled" and "Audio off" because that machine has no audio interface and no Art-Net node. The section chip (Verse, Build-up, Drop) is the engine's own call from the audio.*

**Tech stack.** Python and FastAPI backend, React, TypeScript and Vite front end, three.js for the previs, SQLite or PostgreSQL, Art-Net (UDP) output, librosa and numpy for audio analysis. Docker Compose, or one `python start.py` command.

**Highlights.**
- Separate analysers for drums, spectral character, energy and musical mood, feeding one section detector where the drums carry most of the weight. Kick return after silence is treated as the strongest drop signal.
- A library of 67 tag-based looks, picked by weighted random against the current musical state.
- Built-in 3D previs drawn from the actual DMX output, with a room shell, move-fixtures-by-dragging and markers for fixture positions I haven't confirmed yet.
- Rig import and export for grandMA2 and MVR, a venue readiness check, and a handoff pack with the patch and console files.
- Audio device chooser for line-in or loopback, with the choice remembered across reboots.
- About 150 backend test files and about 85 front-end test files.

**Status.** The app runs end to end on a bench: music in, valid Art-Net out at a steady 40 fps, and the 3D previs. It has not been run on real fixtures or at the club yet. The project's November assessment lists the gaps to close before a first live demo, and the roadmap is being worked through gate by gate.

**Source and demo.** The source is private. The screenshots and clips are in this repo: [previs on the drop](media/ils-visualizer-drop.png), [previs on the build-up](media/ils-visualizer-buildup.png) and the [20 s audio-reactive previs clip (MP4)](media/ils-audio-reactive-previs.mp4). A live demo is available on request.

---

## GMA2 Show Programmer

**What it does.** Plugins for grandMA2 (console or onPC, v3.x) that build a busking layer for me: flash pads for finger drumming, dimmer-effect stacks and hit buttons, built from the show's own groups. It can read the patch, make its own groups and build a page on them. A small MCP server (the gma2sp link) lets an AI assistant read the console and ask the builder to run, with a yes from the operator on the console before anything changes.

**Tech stack.** Lua 5.3 plugins inside grandMA2, a Python link server speaking MCP over stdio, a file bridge into the console with Telnet as a fallback, and a Lua mock console for tests.

**Highlights.**
- Builds and reads back its own work: one effect line per executor on the dimmer channel only. "Accepted" is never treated as "correct".
- Ten MCP tools: status, read, page, export, build, verify build, command, allow changes, console and stop bridge.
- The repo's README records what the console actually did, run by run. For example, one version stopped on a page that did not exist yet, and another built effects on the wrong channels. Each failure became a rule.
- Safety by design: the link starts read-only, changes need a yes on the console, and the bridge shuts itself off after two hours without a request.

**Status.** Run on grandMA2 onPC 3.9.63.11 from 2026-11-17 to 2026-11-19, against a copy of a real show that was never saved. The live builds ran to completion: 586 commands for 8 groups and 399 commands for the automatic-groups build, with none rejected, and each was read back against the console. Nobody has pressed a pad yet, no light output has been seen because onPC had no rig attached, and so far it has only run on onPC, not on a physical console.

**Visuals.** None. grandMA2 onPC is Windows software I can't run in a screenshot environment, and I'm not going to mock one up. The repo's README has the run-by-run record.

**Source and demo.** The source is private. A demo is available on request.

---

## Cuefloor

**What it does.** A web app for nightlife venues: one sign-in, a home screen, and each tool as a section inside it. The first tool is **Rider Reader**. A manager uploads an artist's rider (PDF, photos or pasted email text), the app reads it twice and compares the two readings, and the manager reviews every line next to its quote and page before anything reaches staff. Staff then get a checklist for their own role on their phone. Around it sits **Ops**: crew calls and availability, run of show, night pack, gear check-in and out with a repair queue, show files, restock alerts, Night Pulse, a venue inbox, a staffing forecast, artist ROI, a calendar, incident reports and shift clock-in.

![Rider Reader](media/cuefloor-rider-reader.png)

![Reviewing a made-up rider: every line next to its quote and page](media/cuefloor-rider-review.png)

[Watch the 20 s walkthrough (MP4)](media/cuefloor-rider-reader-walkthrough.mp4)

![Rider Reader walkthrough, 20 s](media/cuefloor-rider-reader-walkthrough.gif)

<img src="media/cuefloor-phone-home.png" alt="Cuefloor home on a phone" width="260">

*Demo data only: captured from a local build with made-up data ("Sample Venue A (test data)", a made-up artist and rider), the local test sign-in and a pretend AI that replays saved readings. The AI readings and the riders shown are sample/demo data, not real ones. Nothing is deployed from this build.*

**Tech stack.** Next.js 16, React 19 and TypeScript, WorkOS AuthKit for sign-in (invite-only, no passwords), PostgreSQL (PGlite for local work), Docker Compose, and Vitest with over 300 test files.

**Highlights.**
- A reading that fails or is cut off is shown as a failure. It never turns into a checklist.
- Staff only see their own role's published checklist. Each venue's data is designed to be kept apart, with the server checking the venue on every request.
- A manager can amend a published checklist, with a reason and a history, and staff are told.
- Checklist ticks are queued on the phone when there's no signal and sent when it's back. That part is built and tested in code, but I haven't tried it on a real phone in a dead spot yet.
- The people and roles pages have bulk invite with a preview, copying people from another venue, and CSV downloads.

**Status.** In build, on a branch stack from my agent teams, with the screens marked "In build" in the app. Rider Reader runs end to end against a **pretend AI** that replays saved readings of nine made-up sample riders, so **the AI and the riders in every Cuefloor screenshot and clip here are sample/demo data**. The real AI client is not built yet, no real rider has gone through it, and my own reading test used made-up riders only, so it says nothing about accuracy on real ones. I haven't used it at the club yet.

**Source and demo.** The source is private. A demo is available on request.

---

## Khreatives VJ

**What it does.** An AI-operated VJ engine for a live LED wall, Resolume Arena style, planned for the nightly shows at Mr Jones. It listens to the music (beat, bar, energy, section, drops), picks and launches AI-tagged clips, transitions and effects, and stays in step with the Intelligent Lighting System through a shared show-state: one beat clock, one energy tier and one two-to-three colour palette.

**Tech stack.** A Rust workspace (composition model, audio, show-state link, clip library, auto-VJ director, wgpu renderer, the app binary), FFmpeg for decoding, and a Python sidecar for offline clip tagging with local models, with GPU effects (WGSL) planned. Everything is free and local: open-source crates and local models only.

**Highlights.**
- A show-state link to the lighting engine over WebSocket and OSC, with roles and a freshness state machine, so the two apps never fight over the beat.
- Built so far, as 25 stacked backlog items on branches: show file load and save, beat clock with quantise, an FFmpeg decoder, a layer compositor, clip playback, an output window, clip triggers, transitions, a minimal operator UI, colour extraction, an energy-agreement rule between audio and lighting, a DMX colour sampler and a shout-out inbox with a cut-out sidecar.
- The spec lays out the full 45-item plan.

**Status.** In progress, and still early. The `main` branch is only the spec and the Rust workspace scaffold. The 25 backlog items are on unmerged branches (the newest is open as a pull request, with its checks and tests passing at the time of writing). I haven't run it with a real clip library or on the LED wall.

**Visuals.** No screenshots of the app itself. It's a native GPU app and the capture environment has no GPU and no display, so I'd rather show nothing than fake a frame. The [VJ / LED wall visuals](#vj--led-wall-visuals) below are content produced for the Mr Jones LED wall, not output from this app.

**Source and demo.** The source is private. A demo is available on request.

---

## VJ / LED wall visuals

I run lights and visuals at the Mr Jones nightclub in Miami. These are strobe and water visuals produced for its LED wall: 1920x1080 strobes, flash clips and water loops made with AI video models and finished for the wall (scaled to 1080p, looped, and kept on true black so overlays can be layered). The AI VJ app above (Khreatives VJ, a Resolume Arena-style video app for these live LED wall shows) is still in progress. **These visuals were not made by that app.**

**Strobes**

![Monochrome geometric strobe, white light streaks radiating from the centre](media/vj/vj-mono-geo-strobe.jpg)

*Monochrome geometric strobe on black (Nov 20, 2026), one of the two clips from the first batch that I said I liked. [Watch the strobe (MP4, 10 s)](media/vj/vj-mono-geo-strobe.mp4)*

![Ultraviolet bar strobe, hot magenta and blue-violet diagonal bars on black](media/vj/vj-uv-bar-strobe.jpg)

*Ultraviolet bar strobe: hot magenta and blue-violet diagonal bars chasing across black (Nov 21, 2026). [Watch the strobe (MP4)](media/vj/vj-uv-bar-strobe.mp4)*

![Crimson and white flash strobe, red and white panels on black](media/vj/vj-crimson-white-flash-strobe.jpg)

*Crimson and white flash strobe: red and white panels flashing on black (Nov 24, 2026). [Watch the strobe (MP4)](media/vj/vj-crimson-white-flash-strobe.mp4)*

![Ivory louver flash strobe, ivory slats and chevrons on black](media/vj/vj-ivory-louver-flash-strobe.jpg)

*Ivory louver flash strobe: bone-ivory slats and chevrons cutting across black (Nov 27, 2026). [Watch the strobe (MP4)](media/vj/vj-ivory-louver-flash-strobe.mp4)*

![Tungsten blinder flash strobe, a wall of warm white blinder lamps](media/vj/vj-tungsten-blinder-flash-strobe.jpg)

*Tungsten blinder flash strobe: a wall of warm tungsten blinder lamps flashing (Nov 28, 2026). [Watch the strobe (MP4)](media/vj/vj-tungsten-blinder-flash-strobe.mp4)*

![Turquoise hex-cell strobe, electric turquoise honeycomb panels](media/vj/vj-turquoise-hexcell-strobe.jpg)

*Turquoise hex-cell gated strobe: electric turquoise honeycomb panels hitting to pure black (Dec 5, 2026). [Watch the strobe (MP4)](media/vj/vj-turquoise-hexcell-strobe.mp4)*

**Water**

![Teal liquid water waves and bubbles on black](media/vj/vj-liquid-water-loop.jpg)

*Teal liquid water waves with bubbles on black (Nov 20, 2026). [Watch the loop (MP4)](media/vj/vj-liquid-water-loop.mp4)*

![Miami Beach aerial at sunset, ocean waves rolling onto the shore](media/vj/vj-miami-beach-ocean-waves-aerial.jpg)

*Miami Beach aerial at sunset, film-grain look, with ocean waves rolling onto the shore (Nov 24, 2026). [Watch the loop (MP4)](media/vj/vj-miami-beach-ocean-waves-aerial.mp4)*

*Stills are frames from the finished 1080p clips; the strobe stills are bright frames, since the packaged stills often land on a dark moment. The MP4s are the finished clips; the monochrome strobe is re-encoded smaller for this repo.*

---

## How I build

- **Small agent teams.** Grok Bot teams run Claude Code against a written backlog for each app, skip anything already logged or pushed, and write their questions to a log instead of stopping.
- **Branches and pull requests only.** Nothing merges or deploys unless I say so. Each pull request records what was run, and what wasn't.
- **Test data only until it's earned.** Made-up riders, made-up venues, synthetic test audio and no paid services in the build loop.

*The app media in this repo was captured on 2026-12-05. See [media/HOW-CAPTURED.md](media/HOW-CAPTURED.md). The LED wall visuals in [media/vj/](media/vj/) were produced for Mr Jones between Nov 20 and Dec 8, 2026.*

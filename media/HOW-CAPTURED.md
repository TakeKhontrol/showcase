# How the media was captured

All captures were made on 2026-12-05 on a headless Linux test machine, with free tools only (headless Chrome driven by Playwright, ffmpeg). No private data, accounts or real venue footage are shown.

- **Intelligent Lighting System.** Ran the repo's own `python start.py` launcher with login off and Art-Net pointed at 127.0.0.1 (nothing sent to a network). The "Club Night" demo rig was loaded and a short test track was streamed to the backend's `/ws/audio` socket in real time, the same way the repo's capture script does. The track was synthesised from sine, noise and drum sounds (intro, build with a snare roll and riser, drop, breakdown), so no recorded music is involved. The 3D view was rendered in software by headless Chrome. The "DMX stalled" and "Audio off" chips appear because the machine has no audio interface or Art-Net node.
- **Cuefloor.** Ran a local build of the Cuefloor app with the local test sign-in, made-up venues and people ("Sample Venue A (test data)"), made-up sample riders and the pretend AI that replays saved readings. The Cuefloor name and logo come from the rebrand branch.
- **GMA2 Show Programmer and Khreatives VJ.** Nothing captured: grandMA2 onPC and a GPU renderer can't run in this environment.

The clips are 20 seconds each, as MP4 (H.264) and as a smaller GIF for inline viewing.

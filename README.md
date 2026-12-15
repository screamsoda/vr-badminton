# VR Badminton — Version 9.0

WebXR singles game for Meta Quest 3. Upload index.html and README.md to the root of your existing HTTPS GitHub Pages repository. Open with ?v=9.0. Three.js loads from jsDelivr; internet required.

## Controls
Select difficulty and hand. Enter VR; trigger or pinch to serve. Swing to return. Grip or A/B/X/Y opens the menu: restart, resume, difficulty, practice, calibration, court pose, exit. Calibration saves locally. Court pose supports gaze alignment and pitch/yaw/roll. Use small swings when reclining. Desktop mouse and click practice retained. Match to 21, win by two, cap 30.

## Changes in 7.0
- Explicit rig transform for XR head position; refresh camera before avatar update.
- Arm and leg endpoints constrained to anatomical reach before solving joints.
- AI predicts reachable intercepts and moves in X and Z; racket follows a bounded hand target.
- AI return requires shuttle proximity to actual racket head, using swept shuttle segment. Shot impulse still assisted.
- Corrected net post and mesh horizontal offset.
- Version updated in splash, help, about, browser title and scoreboard.

## Limitations
Procedural avatars and estimated joints; tracking beyond anatomical reach can separate the virtual hand from the tracked racket. AI contact uses a spherical approximation, not exact string-plane collision. Hand tracking experimental. No physical Quest testing; no native APK. FPS measures render loop. Syntax validation is not gameplay validation.

## v7.0 corrections
- Head pose uses raw WebXR viewer pose transformed once through the rig. Menu follows the head orientation when opened.
- Hold controller like a gun facing the net on entry or Reset grip; neutral face is perpendicular to net. Old calibration is not loaded.
- AI uses numerical drag/gravity trajectory aiming to land inside the opposite court; no return if no valid trajectory is found.
- Human impacts remain physical and may go out or into the net.
- Quest hardware validation pending.

## v8.0 changes
- Neutral controller racket pitched forward 90 degrees about X; previous calibration is not loaded.
- Human impact outgoing velocity scaled to 45%, capped at 24 m/s; AI aiming unchanged. Flight distance is nonlinear.
- Synthesized impact sound on human and AI contact; audio unlocked on user interaction.
- Racket hidden while VR menu is open; controller laser and endpoint show selection direction. Racket restored on resume.
- Quest hardware testing pending.

## v9.0 changes
- Additional +90° neutral rotation about court Z (XY plane); saved v8 calibration is not loaded. Use Roll adjustments if the opposite sign is needed.
- Adaptive swept collision samples interpolated racket grip position and quaternion, and shuttle position, with cork tolerance. No minimum normal-speed gate. Tracking discontinuities suppress hits.
- Retains 45% outgoing velocity multiplier, impact audio and menu pointer.
- Physical Quest testing pending; sampled collision is approximate, not exact continuous collision detection.

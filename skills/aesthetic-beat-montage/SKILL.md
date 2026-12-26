---
name: aesthetic-beat-montage
description: Create an aesthetic, beat-synced 9:16 vertical montage reel from one or more zips of images and videos plus an audio track (song, music, etc.) in a CPU-only sandbox, with curated motion/transition vibe presets. Use when the user asks to turn a zip/folder of photos and clips and a song into a reel, montage, beat-sync edit, or music-driven video.
---
# Aesthetic Beat Montage

Build a polished, audio-driven 9:16 vertical montage (`1080x1920`) from one or more zip archives of images/videos and an audio file. Run all processing deterministically in a CPU-only sandbox using Python (`opencv-python`, `pillow`, `librosa` or `scipy` fallback, `numpy`) and `ffmpeg`.

## When to Use

- The user provides one or more zips of images/videos and an audio file and asks for an aesthetic montage or 9:16 reel.
- The user wants automated media curation, beat/lyric-synced sequencing, curated reel transitions/effects, and FFmpeg rendering with step-by-step approval.

## Core Defaults and Constraints

- **Execution:** CPU-only sandbox. Prefer lightweight packages (`ffmpeg`, `opencv-python-headless`, `pillow`, `numpy`, `scipy`, and `librosa` if installed). Avoid GPU-only models or heavy optical-flow interpolation.
- **Target length:** 60 seconds by default unless the user specifies otherwise. If the audio is shorter than the target length, use the full audio. If longer, pick the strongest contiguous window (e.g., build-up + chorus/drop + clean ending).
- **Output format:** 9:16 vertical (`1080x1920`), H.264 (`libx264`, `yuv420p`), AAC audio. Mute original audio from all input video clips.
- **Frame rate:** Match the highest input video FPS or 60 fps (use 60 fps when input clips are 30 fps or below so pans, pulses, and transitions stay silky smooth). Do not speed up or slow down input video clips to match the music pace; trim and edit them at **1.0x speed**.
- **Pacing and style:** Audio is the primary driver. Default to a slightly fast, energetic montage without feeling rushed. Vary pacing naturally across sections (slower holds for calm intros/verses, tighter cuts and punchier transitions on beats/drops/choruses). Match aesthetic mood (color feel, motion, transitions) to the chosen vibe preset and song energy.
- **Approval gates:** Pause and wait for user approval at every major stage before moving on. Never render the final video before the storyboard/cut plan is approved.

## Vibe Presets (Present at Approval Gate 1)

Always share these presets with their short explanations at **Approval Gate 1** so the user can pick the best fit for their media:

1. **Balanced Mix (Default):** Blends smooth cinematic pacing in intros/verses with selective whip-pans, zoom-punches, 1–2 beat-synced split-screen bursts, and warm light-leak section bridges on choruses — best all-rounder for mixed photo + video travel reels.
2. **Warm Travel Cinema:** Soft warm light-leak sweeps, gentle 2.5D parallax on landscape shots, smooth cross-dissolves, subtle film vignette/grain, and relaxed scenic holds — best for road trips, sunsets, nature, and nostalgic songs.
3. **High-Energy Whip & Flash:** Fast directional motion-blur whip-pans, crash zoom-punches on drops, crisp 2–4 frame soft-white beat flashes on drum fills, and beat-reactive micro-pulses — best for upbeat pop, dance, party, or fast highlight reels.
4. **Scrapbook & Split-Screen:** Beat-synced 2-up/3-up vertical split-screens and staggered Polaroid drop-ins (snapping in on consecutive beats) mixed with light organic drift — best for photo-heavy albums, family/friend moments, and showcasing lots of memories without feeling rushed.

## Motion & Transition Toolkit (CPU-Deterministic)

Use purposeful, restrained combinations tailored to the selected vibe preset (never spam every effect on every cut):

- **Transitions:**
  - *Beat-synced hard cuts* (primary backbone for tight rhythmic sequences).
  - *Cross-dissolves* (`0.25–0.40s`, calm intros, outros, and lyrical bridges).
  - *Whip-pan / directional motion-blur slides* (`0.22–0.30s` fast slide `left/right/up/down` with directional blur for energetic scene flow).
  - *Crash zoom-punch* (quick eased zoom surge on outgoing tail + settle on incoming head, locked to drops/kicks).
  - *Warm light-leak / film-burn sweep* (`0.25–0.35s` golden/amber additive glow across major section or location shifts).
  - *Soft beat flash* (2–4 frame dip-to-warm-white highlight pop on crisp drum fills or vocal accents; avoid harsh strobing).
- **Dynamic Photo Motion & Multi-Photo Layouts (beyond static slideshows):**
  - *Sub-pixel Ken Burns* (floating-point `cv2.warpAffine` zoom/pan at 60 fps—zero `zoompan` integer jitter).
  - *Beat-reactive micro-pulse & organic drift* (subtle handheld float + 1–2% scale pulse synced to strong downbeats).
  - *2.5D landscape parallax* (sharp foreground landscape frame gently zooming/drifting against an opposing slow-moving blurred, darkened ambient backdrop).
  - *Beat-synced split-screens & Polaroid drop-ins* (2-up or 3-up vertical panels where each photo snaps in cleanly on consecutive beats).
  - *Analog cohesion* (optional subtle warm vignette + ultra-light film grain to unify crisp photos with lower-res phone clips).

## Workflow

### Step 1: Inspect Inputs and Analyze Audio

1. Extract all provided zip archive(s) safely into a working directory. Inventory all images and videos with resolution, aspect ratio, duration, and FPS.
2. Analyze the audio file (full length) using `librosa` (or `scipy` energy/onset fallback if unavailable):
   - Estimate BPM, beat timestamps, and strong downbeats.
   - Compute RMS energy curve to detect sections (intro, build-up, chorus/drop, bridge, outro).
   - If vocals are present (or heard natively), summarize lyric phrases and rough timestamps; otherwise note as instrumental or request optional lyrics.
3. If audio duration exceeds target length (default 60s), propose the best contiguous window based on peak energy arc, clean phrase boundaries, and a satisfying outro.

**Approval Gate 1:** Share the media inventory summary, BPM, energy sections, proposed audio window (start-end timestamps), lyrics/mood summary, and the **4 Vibe Presets** (with their short explanations and a recommended default). Wait for user approval and preset selection.

### Step 2: Curate Images

1. Filter out unusable or low-value images automatically:
   - Tiny resolution or extreme corruption.
   - Severe blur (low Laplacian variance).
   - Badly underexposed or blown-out frames.
   - Near-duplicates (perceptual hash + histogram similarity clustering, plus visual inspection).
2. Generate and display a numbered contact sheet (annotated with Keep/Drop badges) so the user can visually inspect all candidates.
3. Recommend the strongest images to keep (favoring sharpness, lighting, framing, variety, and fit with the song mood) and list dropped/redundant ones briefly.

**Approval Gate 2:** Present the contact sheet and keep/drop recommendations. Wait for user approval or swaps.

### Step 3: Extract Best Video Clips

1. Inspect each video (metrics + timestamped filmstrip visual review) for scene changes, sharpness, and motion stability (skip whip-pans, black frames, or dead pauses).
2. Identify candidate sub-clips at **1.0x native speed** (one video may yield multiple clips or zero). Note each clip's start/end timestamp, duration, FPS, aspect ratio, and visual highlight.
3. Keep original clip audio muted.

**Approval Gate 3:** Present the selected candidate clips (source video, in/out timestamps, duration, and brief reason) and confirm any videos contributing 0 clips. Wait for user approval.

### Step 4: Sequence Storyboard / Cut Plan

1. Map the approved images and video clips to the approved audio window, beat/lyric grid, and selected **Vibe Preset**:
   - Quiet/intro sections: longer holds, calm establishing shots, gentle motion/dissolves.
   - Build-up: progressively tighter cuts, optional split-screen or Polaroid beat drop-in.
   - Drops/chorus: punchier beat-synced cuts using hero shots, active clips, whip-pans, zoom-punches, or soft beat flashes.
   - Outro: clean resolving shot with smooth fade-out.
2. Never change playback speed of video clips (strictly 1.0x). Trim clips to fit the assigned beat duration instead.
3. Assign aesthetic framing for mixed aspect ratios (never stretch or distort):
   - Vertical / near-vertical (`9:16` to `3:4`): full-bleed `1080x1920` fill with head-safe framing and dynamic motion.
   - Landscape with clear subject: smart crop/pan or 2.5D foreground-on-blurred-backdrop parallax so faces and key content stay cleanly in frame.
   - Multi-photo beat moments: 2-up or 3-up split-screens / Polaroid stacks when fitting the preset.

**Approval Gate 4:** Present a compact cut-list table (`# | Time Window | Duration | Asset (Image/Clip) | Framing & Motion | Transition | Audio Cue`). Wait for user approval before rendering.

### Step 5: Render Final 9:16 Reel

1. Render each segment at `1080x1920`, target FPS (60 fps default, or highest input video FPS if higher), cohesive color/contrast grade (plus subtle vignette/grain if in preset), and muted source audio. Add exact transition handle padding (`d/2` on each side of overlapping transitions) so beat alignment stays mathematically exact across the full timeline.
2. Assemble segments with the approved transitions (whip-pans, zoom-punches, light-leaks, beat flashes, cross-dissolves, hard cuts), apply clean fade-in/fade-out, and mux the trimmed audio window (with short audio fade-in/fade-out).
3. Verify output file integrity using `ffprobe` (resolution `1080x1920`, FPS, duration, video/audio codecs, file size) and visually spot-check rendered frames. Clean up temporary segment files afterward.
4. Present the final video file and concise summary metrics (duration, FPS, clip count, file size).

## Gotchas

- **Speed distortion:** Never use `setpts` to speed up or slow down input videos to match a beat duration. Trim them at 1.0x speed instead.
- **Transition timing drift:** Overlapping transitions (`xfade`, whip-slides, light-leaks) shorten total duration unless segment handles are padded by the overlap duration. Always pad handles so every cut stays locked to the beat grid.
- **CPU timeout & jitter:** Avoid FFmpeg's slow/jittery `zoompan` on 1080p stills; pipe sub-pixel `cv2.warpAffine` frames into `ffmpeg -preset fast` in parallel and clean temporary files afterward.
- **Naive center-crop:** Always check aspect ratio and keep head-safe vertical framing. Use 2.5D blurred ambient fill or smart pan for landscape shots so faces are never cut off.
- **Effect spam:** Contrast energetic bursts (whip-pans, flashes, split-screens) with clean hard cuts and breathing holds so the edit stays tasteful and musical.
- **Audio mismatch:** Double-check that the trimmed audio matches the exact video timeline duration so there is no trailing silence or abrupt cutoff.

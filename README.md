# Aesthetic Beat Montage

A CPU-deterministic vertical reel production skill that turns one or more zip archives of photos and videos plus a music track into a polished, beat- and lyric-synced **9:16 (`1080×1920`, 60 fps)** montage—guided by four lightweight approval gates so you stay in control of audio selection, photo curation, video clips, and the final cut plan.

## What You Provide

- **Media:** One or more `.zip` archives containing photos (`.jpg`, `.jpeg`, `.png`, `.webp`) and/or videos (`.mp4`, `.mov`, etc.). *(Tip: keep individual zip files under 45 MB so they sync cleanly to the processing sandbox.)*
- **Audio:** A music track (`.mp3`, `.m4a`, `.wav`, etc.).
- **Optional:** Target length (defaults to **60 seconds**) or a preferred song timestamp window.

## Vibe Presets

At **Approval Gate 1**, choose the aesthetic preset that best fits your footage and song:

| Preset | Signature Look & Effects | Best For |
| :--- | :--- | :--- |
| **Balanced Mix** *(Default)* | Smooth cinematic holds in intros/verses + selective motion-blur whip-pans, crash zoom-punches, 1–2 beat-synced split-screen bursts, 2.5D landscape parallax, and warm light-leak section bridges. | Mixed photo + video travel reels & all-round edits |
| **Warm Travel Cinema** | Soft golden light-leak sweeps, gentle 2.5D parallax on landscape frames, smooth cross-dissolves, subtle film vignette/grain, and relaxed scenic holds. | Road trips, sunsets, nature, and nostalgic songs |
| **High-Energy Whip & Flash** | Fast directional motion-blur whip-pans, crash zoom-punches on drops, crisp 2–4 frame soft-white beat flashes on drum fills, and beat-reactive micro-pulses. | Upbeat pop, dance, party, or fast highlight reels |
| **Scrapbook & Split-Screen** | Beat-synced 2-up/3-up vertical split-screens and staggered Polaroid drop-ins (snapping in on consecutive beats) paired with gentle organic drift. | Photo-heavy albums, family/friend moments, and packing more memories cleanly |

## Motion & Transition Toolkit

All effects run deterministically on CPU (`opencv-python-headless`, `pillow`, `numpy`, `scipy`/`librosa`, `ffmpeg`) with exact transition handle padding so beat alignment never drifts:

- **Transitions:** Beat-synced hard cuts, cosine cross-dissolves, directional motion-blur whip-pans (`left`/`right`/`up`/`down`), crash zoom-punches, warm golden light-leak / film-burn sweeps, and soft 2–4 frame warm-white beat flashes.
- **Dynamic Photo Motion:** Jitter-free sub-pixel Ken Burns (`cv2.warpAffine`), beat-reactive micro-pulses & organic handheld drift, 2.5D opposing parallax for landscape photos over darkened blurred backdrops, head-safe vertical framing, and 2-up/3-up beat-synced split-screens.
- **Video Handling:** All input video clips are kept strictly at **1.0x native speed** (trimmed to beat windows, never sped up or slowed down) with original clip audio muted.

## 5-Step Approval-Gated Workflow

1. **Inspect & Analyze Audio (`Gate 1`):** Extract all zips, inventory media, detect BPM/beats/energy arcs, propose the strongest 60s audio window, and pick a **Vibe Preset**.
2. **Curate Images (`Gate 2`):** Score sharpness, exposure, and near-duplicates; review an annotated numbered contact sheet to approve keeps/drops or request swaps.
3. **Extract Video Clips (`Gate 3`):** Review a timestamped filmstrip across all videos and approve the cleanest 1.0x sub-clips (and any excluded videos).
4. **Storyboard / Cut Plan (`Gate 4`):** Review the beat-locked cut-list table (`Time Window | Asset | Framing & Motion | Transition | Audio Cue`) before rendering.
5. **Render & Verify:** Render at `1080×1920`, `60 fps`, H.264 (`yuv420p`) + stereo AAC, verify integrity with `ffprobe` and visual frame QC, and deliver the final `.mp4`.

## Quick Usage Example

> `@aesthetic-beat-montage` Attached are `Images.zip`, `Videos 1.zip`, and `song.m4a`. Make a 60-second reel!

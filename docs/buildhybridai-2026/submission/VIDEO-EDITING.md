# Video Editing Guide — ClinicFlow (#BuildHybridAI 2026)

This guide walks you through assembling your OBS screen recording, title/end cards, and captions into a crisp 1080p MP4 under 3:00.

---

## Option 1: Shotcut (Recommended, Free & Cross-Platform)

### Step 1: Create Project

1. Open **Shotcut**.
2. Set **Video Mode** -> `HD 1080p 30 fps` (`1920x1080`, `30.00 fps`).
3. Drag these files into the **Playlist** panel:
   - `video-assets/title-card.png`
   - Your OBS `.mp4` (or `.mkv`) screen recording
   - `video-assets/end-card.png`
   - Optional: a quiet, licence-safe instrumental background track

### Step 2: Assemble Timeline

1. Drag `title-card.png` onto Track `V1` and set its duration to **3 seconds** (`00:00:03:00`).
2. Drag your OBS recording right after it on `V1`.
3. Use the **Split at Playhead** (`S`) tool to trim out long pauses, typing mistakes, or loading waits so total runtime stays around **2:45** (strictly **<= 3:00**).
4. Drag `end-card.png` to the end of `V1` for **5–7 seconds**.
5. Add a brief **0.5s Dissolve** transition by dragging the edge of `title-card.png` slightly onto the start of the OBS clip (and same before `end-card.png`).

### Step 3: Audio & Music Guidance

- Keep narration crisp and dominant (**-6 dB to -3 dB** peak).
- If adding background music, use **only** a quiet, licence-safe instrumental track (e.g., YouTube Audio Library "No Attribution Required" ambient/lo-fi, or Pixabay royalty-free instrumental).
- Place music on a separate Audio Track (`A2`), add the **Gain / Volume** filter, and lower it to **`-24 dB` to `-28 dB`** so it never competes with your voice.

### Step 4: Export Settings

1. Click **Export** -> Select **YouTube** preset (or **H.264 High Profile**).
2. Click **Advanced** and verify:
   - **Format:** `mp4`
   - **Resolution:** `1920x1080`
   - **Frames/sec:** `30.000000`
   - **Codec:** `libx264` (or hardware NVENC)
   - **Rate control:** `Average Bitrate` -> `6000k` (or CRF `18–20`)
   - **Audio Codec:** `aac`, `160k`, `48000 Hz`
3. Click **Export File** -> save as `clinicflow-buildhybridai-2026.mp4`.

---

## Option 2: OpenShot Alternative (Quick)

1. Open **OpenShot** -> **Choose Profile** -> `HD 1080p 30 fps (1920x1080)`.
2. Drag `title-card.png` (3s), your OBS clip, and `end-card.png` (6s) onto **Track 5**.
3. Use the **Razor Tool** (`R`) to cut dead air and **Slide** clips closed.
4. Click **Export Video** -> **Target:** `MP4 (h.264)`, **Video Profile:** `HD 1080p 30 fps`, **Quality:** `High`.

---

## Captions (`captions-primary.srt` / `captions-fallback.srt`)

- **IMPORTANT:** The provided `.srt` files in `video-assets/` are timed to the `2:45` target script. **You MUST adjust timestamps and wording to match your actual spoken narration** (or upload your final video to YouTube Studio and edit its auto-synced subtitles using our `.srt` as the clean text reference).
- Choose `captions-primary.srt` if your recording demonstrates Chrome Gemini Nano `ON_DEVICE`, or `captions-fallback.srt` if your recording demonstrates cloud fallback.

---

## Final Video Checklist Before YouTube Upload

- [ ] Total duration is **3:00 or less** (aim for `2:45`).
- [ ] First 3 seconds clearly show ClinicFlow title card; last 5 seconds show `clinicflow.mudiageo.tech` & Apache-2.0 repo.
- [ ] Voice narration is clear, loud enough, and has zero clipping.
- [ ] Video **truthfully** describes whether the badge showed `ON_DEVICE` or `IN_CLOUD` / `SERVER_FALLBACK`.
- [ ] No `.env` files, API keys, or personal desktop notifications appear anywhere in the recording.

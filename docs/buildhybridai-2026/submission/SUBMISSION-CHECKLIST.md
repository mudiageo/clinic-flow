# Submission Checklist — ClinicFlow (#BuildHybridAI 2026)

> **HARD FREEZE WARNING:**  
> The submission deadline is **November 30, 2026 at 22:00:00 UTC (2:00 PM PST)**.  
> Make **no code or repository edits** after the freeze. Ensure **`https://clinicflow.mudiageo.tech`** remains live and reachable throughout the judging period.

---

## 1. Local & Firebase Pre-Flight (You Must Do Personally)

- [ ] Verify your local/hosted Firebase project has **Firebase AI Logic**, **App Check** (debug token or reCAPTCHA configured), and **Remote Config** parameters (`hybrid_ai_enabled`, `cloud_fallback_model`, `max_on_device_input_chars`, `allow_cloud_escalation`) active.
- [ ] Confirm `https://clinicflow.mudiageo.tech` loads cleanly and seeded demo credentials (`nurse@clinic.com`, `doctor@clinic.com`, `admin@clinic.com` / `password123`) work on the hosted demo.

## 2. Record & Edit Demo Video (You Must Do Personally)

- [ ] Follow `DEMO-SCRIPT.md` and `SHOTBOARD.md` in OBS (`1920x1080`, `30 fps`, `6000 kbps`, `AAC 160 kbps`, Chrome Window Capture).
- [ ] Run a 10-second playback test and check free disk space before the full take.
- [ ] Confirm your narration **truthfully** matches the inference source badge shown on screen (do not claim `ON_DEVICE` if the badge shows `IN_CLOUD` / unavailable).
- [ ] Edit in Shotcut or OpenShot using `VIDEO-EDITING.md` (`title-card.png` + OBS clip + `end-card.png`), keeping runtime **<= 3:00**.
- [ ] Adjust `video-assets/captions-primary.srt` (or `captions-fallback.srt`) to match your actual spoken timing.
- [ ] Upload to **YouTube** as **Public** or **Unlisted** (NO password, NO private visibility).

## 3. Devpost Form Completion (You Must Do Personally)

- [ ] Open the #BuildHybridAI 2026 Devpost submission form.
- [ ] Paste **Project Name**, **Tagline**, **Elevator Pitch**, **Project Story**, **Built With** tags, **Try It Out** URLs (`https://clinicflow.mudiageo.tech` and `https://github.com/mudiageo/clinic-flow`), and **Testing Instructions** from `DEVPOST-FORM-FILL.md`.
- [ ] Select **Category / Platform:** **`Web/Chrome`** ONLY.
- [ ] Fill out **Prior-Work Disclosure** using `EXISTING-APP-DISCLOSURE.md` (`baseline-pre-buildhybridai-2026`, first in-scope commit `f8e000d` on `2026-11-27`).
- [ ] Upload **`thumbnail.jpg`** (`1200x800`, JPEG).
- [ ] Upload screenshots from **`screenshots/`** in the order listed in **`GALLERY.md`**.
- [ ] Paste your **YouTube Demo Video URL**.
- [ ] Fill personal Devpost fields (country, submitter type, eligibility checkboxes).
- [ ] **Review & Click Submit** well before **22:00 UTC (2:00 PM PST) on Nov 30, 2026**.

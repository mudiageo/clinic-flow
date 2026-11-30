# OBS Demo Video Recording Script — ClinicFlow (#BuildHybridAI 2026)

- **Target Duration:** `2:45` (strictly under `3:00`)
- **Language:** English
- **Target URL:** `https://clinicflow.mudiageo.tech` (or local `http://localhost:5173` with Firebase `.env` active)

---

## 1. Pre-Recording Setup & OBS Settings

### OBS Video & Output Settings

- **Base (Canvas) Resolution:** `1920x1080`
- **Output (Scaled) Resolution:** `1920x1080`
- **FPS:** `30` (Common FPS Values)
- **Encoder:** `NVENC H.264` (if NVIDIA GPU available) OR `x264` with preset **`veryfast`**
- **Rate Control:** `CBR`
- **Bitrate:** `6000 Kbps`
- **Audio Bitrate:** `AAC 160 Kbps`, `48 kHz`, Stereo
- **Recording Format:** `mp4` (or `mkv` remuxed to `mp4` in OBS)
- **Source:** **Window Capture** of **Google Chrome** (maximize Chrome to 1920x1080 or 1280x720 scaled cleanly, close extra tabs and bookmarks bar).

### Pre-Flight Checks (Mandatory Before Full Take)

1. **Disk Space Check:** Verify at least **2 GB free** on your recording drive (`df -h`).
2. **10-Second Playback Test:** Record 10 seconds speaking into your mic while clicking through `/login`, then stop and play back the file to confirm mic audio is clear, desktop audio isn't echoing, and Chrome text is razor-sharp.
3. **Truthfulness Check on Capability Badge:**
   - Look at `/admin/settings` -> **Hybrid AI & Privacy Governance** BEFORE recording.
   - If the Chrome Gemini Nano badge says **READY / ON_DEVICE**, use the **Primary Narration** below.
   - If the badge says **Unavailable / Cloud Fallback** (for example, on a browser without Nano downloaded), **DO NOT claim it is running on-device**. Use the **Truthful Fallback Narration** in brackets where marked!

---

## 2. Shot-by-Shot Script (`2:45`)

### Shot 1 — Title Card & Problem Hook (`0:00 – 0:15`)

- **Visual:** Show `video-assets/title-card.png` (3s) -> fade to ClinicFlow landing/login page (`https://clinicflow.mudiageo.tech`).
- **Narration:**  
  _"In rural Nigerian primary health centres, a single nurse often triages 100 patients a morning over patchy 2G mobile data—and patient names, phone numbers, and addresses are too sensitive to send unredacted to external servers. Meet ClinicFlow, upgraded for #BuildHybridAI with Firebase AI Logic."_

### Shot 2 — Pre-Existing Context vs. New Hybrid AI (`0:15 – 0:30`)

- **Visual:** Log in as `nurse@clinic.com` (`password123`). Briefly show the local-first Paper & Ink queue/dashboard (context from baseline).
- **Narration:**  
  _"ClinicFlow already handled offline-first registration and queue tickets. For this hackathon, we engineered a Firebase AI Logic hybrid inference layer with deterministic PII redaction, multilingual pre-triage, multimodal RDT scanning, and vernacular care plans."_

### Shot 3 — Admin Telemetry & Policy Console (`0:30 – 0:55`)

- **Visual:** Open `/admin/settings` (or sign in as `admin@clinic.com`) and scroll to **Hybrid AI & Privacy Governance** (`hybrid-ai-console.svelte`). Highlight the Chrome Gemini Nano capability badge, Remote Config defaults (`hybrid_ai_enabled`, `cloud_fallback_model`), and App Check status.
- **Narration (Primary — if Nano READY):**  
  _"Here in Admin Settings, ClinicFlow checks Chrome's built-in Gemini Nano availability via the Prompt API and fetches live routing policies from Firebase Remote Config, protected by Firebase App Check. Right now, Gemini Nano is ready on-device."_
- **Narration (Truthful Fallback — if Nano Unavailable):**  
  _"Here in Admin Settings, ClinicFlow checks Chrome's built-in Gemini Nano availability and fetches live routing policies from Firebase Remote Config, protected by Firebase App Check. On this browser profile, Nano is unavailable, so Firebase AI Logic automatically routes through our privacy-hardened cloud fallback."_

### Shot 4 — Multilingual Nurse Pre-Triage & PII Redaction (`0:55 – 1:35`)

- **Visual:** Navigate to `/nurse/register`, go to **Step 3**, enter patient details (`Amina Bello`, `08031234567`), and type a Nigerian Pidgin complaint into **Pre-Triage**:  
  _"Amina Bello (08031234567) say body dey hot well well since 3 days, pikin dey vomit water."_  
  Click **Run Hybrid Pre-Triage**. Highlight the structured output (chief complaint, Manchester Triage priority, follow-up questions) and the telemetry badge (`ON_DEVICE` or `IN_CLOUD`, latency ms, and **Redacted PII count**). Click to apply to the form (showing human-in-the-loop editability).
- **Narration:**  
  _"During intake, a nurse types a complaint in Nigerian Pidgin containing the patient's name and phone number. Before any AI call runs, our deterministic PII redactor strips Amina's name and phone number into surrogate tokens on-device. Firebase AI Logic (`PREFER_ON_DEVICE`) structures the note, suggests a Manchester Triage priority, and generates follow-up questions—and the nurse reviews and confirms before saving."_

### Shot 5 — Multimodal RDT Scanner & Completeness Guard (`1:35 – 2:10`)

- **Visual:** Open `/doctor/consult/[id]` (signed in as `doctor@clinic.com`). Point out the **Completeness Guard** card in the left sidebar checking vitals/red flags, then switch to the **Scanner** tab (`clinical-doc-scanner.svelte`) and upload/capture a sample Malaria RDT strip or handwritten Rx image.
- **Narration:**  
  _"Inside the doctor's consultation view, the Completeness Guard audits the encounter against standard clinical guidelines—flagging missing pediatric vitals before close. On the Scanner tab, clinicians capture a Malaria RDT cassette or handwritten prescription, extracting structured band status and dosage notes."_

### Shot 6 — Vernacular Take-Home Care Plan (`2:10 – 2:35`)

- **Visual:** Switch to the **Care Plan** tab (`patient-care-plan.svelte`), select **Nigerian Pidgin** (or **Yoruba**), generate the 4th-grade reading level instructions, and show the printable low-ink summary.
- **Narration:**  
  _"Finally, the Take-Home Care Plan translates complex diagnoses into 4th-grade reading level instructions in Nigerian Pidgin, Yoruba, Hausa, or Igbo—ready to print on low-ink clinic slips so caregivers know exact doses at home."_

### Shot 7 — End Card & Call to Action (`2:35 – 2:45`)

- **Visual:** Transition to `video-assets/end-card.png` showing `clinicflow.mudiageo.tech`, `github.com/mudiageo/clinic-flow` (Apache-2.0), and `#BuildHybridAI 2026`.
- **Narration:**  
  _"ClinicFlow: zero-latency, privacy-first hybrid AI for frontline healthcare. Open source under Apache-2.0—try the live demo at clinicflow.mudiageo.tech."_

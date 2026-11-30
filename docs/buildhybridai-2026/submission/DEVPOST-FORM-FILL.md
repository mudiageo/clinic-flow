# Devpost Form Fill — ClinicFlow (#BuildHybridAI 2026)

> **Freeze Notice:** Submission deadline is **November 30, 2026 at 22:00:00 UTC (2:00 PM PST)**. Make no repository edits after this freeze.

---

## 1. Basic Information

- **Project Name:** `ClinicFlow`
- **Tagline (114 / 120 chars):**  
  `Zero-latency hybrid AI for rural primary clinics: on-device Gemini Nano triage, PII redaction, and cloud fallback.`
- **Category / Track Selection:**
  - Select **`Web/Chrome`** ONLY. (Do not tick Android or iOS—mobile native targets are out of scope for this submission.)

---

## 2. Elevator Pitch Variants (For Short Summary / Tweet / Opening)

### Variant A (Clinical & Privacy Focus)

> ClinicFlow brings privacy-first hybrid AI to frontline Nigerian primary health centres. Using Firebase AI Logic (`PREFER_ON_DEVICE`) and Chrome Gemini Nano, nurses run sub-second multilingual pre-triage, scan Malaria RDT strips, and generate 4th-grade vernacular care plans—while deterministic on-device PII redaction ensures no patient name, phone number, or address ever reaches the cloud.

### Variant B (Technical & Resilience Focus)

> Built on SvelteKit and Firebase AI Logic, ClinicFlow solves the rural clinic connectivity gap with true hybrid inference. Short, sensitive clinical prompts execute offline on Chrome Gemini Nano with JSON schema parity (`responseConstraint`), while complex multimodal or non-Nano browsers seamlessly fall back to Gemini 2.5 Flash in the cloud—governed by Firebase App Check and Remote Config.

---

## 3. Project Story (Markdown — Paste into Devpost "About the Project")

> _Ratio check: ~80% contest-period Hybrid AI work (Nov 26–30, 2026), ~20% pre-existing ClinicFlow context._

### Inspiration

In rural Nigerian Primary Health Centres (PHCs), a single community nurse often registers 80 to 120 patients before noon on patchy 2G/3G mobile data. Cloud-only AI tools fail when connectivity drops and create unacceptable privacy risk if unredacted patient names, phone numbers, or village addresses are sent off-device.

We asked: **What if the clinic browser itself could run clinical triage locally at zero network cost, strip all patient identifiers before any cloud escalation, and fall back to cloud Gemini only when needed?**

### What We Built for #BuildHybridAI 2026

For this hackathon, we transformed **ClinicFlow**—our open-source, local-first PHC queue and medical record system—by building a complete **Firebase AI Logic Hybrid Inference Layer** (`firebase/ai`) with four net-new clinical AI workflows:

1. **Deterministic On-Device PII Redactor (`src/lib/ai/pii-redactor.ts`):**  
   Before any prompt reaches a model, ClinicFlow deterministically tokenizes patient names, Nigerian phone numbers (`+234`/`080`/`081`/`070`/`090`), clinic record IDs (`CF-*`), and residential addresses into surrogate tokens (`[PATIENT_NAME_1]`, `[PHONE_NUM_1]`). Original identifiers are rehydrated strictly in client memory after inference.
2. **Hybrid Inference Engine with Dual Schema Parity (`src/lib/ai/hybrid-engine.ts`):**  
   Uses `InferenceMode.PREFER_ON_DEVICE` via `firebase/ai` (`getAI` + `GoogleAIBackend`), automatically normalizing structured output schemas across Chrome Gemini Nano (`onDeviceParams.promptOptions.responseConstraint`) and Gemini 2.5 Flash (`inCloudParams.generationConfig.responseSchema`). Every result carries live source telemetry (`ON_DEVICE`, `IN_CLOUD`, or `SERVER_FALLBACK`).
3. **Multilingual Nurse Pre-Triage (`src/lib/components/nurse-pre-triage.svelte`):**  
   Embedded in the nurse registration flow (`/nurse/register`), it parses presenting complaints in Nigerian Pidgin, Yoruba, Hausa, Igbo, or English, computes a suggested Manchester Triage priority, and surfaces clarifying clinical questions—all editable and human-confirmed.
4. **Multimodal RDT & Prescription Scanner (`src/lib/components/clinical-doc-scanner.svelte`):**  
   Embedded in doctor consultations (`/doctor/consult/[id]`), it captures webcam images of Malaria RDT cassettes, dipsticks, or handwritten notes to extract structured findings.
5. **Vernacular Patient Care Plan & Completeness Guard (`patient-care-plan.svelte`, `completeness-guard.svelte`):**  
   Generates 4th-grade reading level take-home care plans in Pidgin, Yoruba, Hausa, or Igbo, and audits active encounters for missing vital signs before sign-off.
6. **Hybrid AI Policy & Telemetry Console (`src/lib/components/hybrid-ai-console.svelte`):**  
   Embedded in Admin Settings (`/admin/settings`), powered by **Firebase Remote Config** (live kill switch, model selection, character thresholds) and **Firebase App Check**.

### Context on Pre-Existing Base

Prior to the contest window (tagged at `baseline-pre-buildhybridai-2026`), ClinicFlow provided offline-first patient registration, Dexie IndexedDB storage, queue ticketing, Better Auth staff login, and a Paper & Ink UI. All Firebase AI Logic integration, Chrome Gemini Nano routing, PII tokenization, multimodal scanning, pre-triage, care plan translation, completeness auditing, App Check, and Remote Config policies were built during the hackathon window (`f8e000d` onward).

### Challenges We Ran Into

- **Dual Schema Differences:** Firebase AI Logic expects `onDeviceParams.promptOptions.responseConstraint` for Gemini Nano and `inCloudParams.generationConfig.responseSchema` for cloud Gemini. We built a unified normalizer in `hybrid-engine.ts` so clinical components stay model-agnostic.
- **Preserving Clinical Context Under Redaction:** Naively deleting names breaks multi-person or prescription context. Surrogate indexing (`[PATIENT_NAME_1]`) preserves semantic links without leaking raw PII.
- **Offline App Check Resilience:** Rural clinics go offline mid-shift. On-device Nano execution continues uninterrupted even when network-bound App Check token refreshes are unreachable.

### What's Next

- Native on-device audio intake as Chrome's multimodal Prompt API expands.
- Pilot deployment across primary health centres in Edo and Lagos States, Nigeria.

---

## 4. Built With (Devpost Tags)

- `firebase`
- `firebase-ai-logic`
- `gemini-nano`
- `gemini`
- `chrome-built-in-ai`
- `firebase-app-check`
- `firebase-remote-config`
- `sveltekit`
- `svelte`
- `typescript`
- `tailwindcss`
- `pwa`

---

## 5. Try It Out Links

- **Live Demo URL:** `https://clinicflow.mudiageo.tech`
- **Public GitHub Repo (Apache-2.0):** `https://github.com/mudiageo/clinic-flow`

---

## 6. Testing Instructions for Judges

### Option A: Test On-Device with Chrome Gemini Nano (Desktop Chrome 139+)

1. In Chrome Canary/Dev/Desktop 139+, enable:
   - `chrome://flags/#prompt-api-for-gemini-nano` -> **Enabled**
   - `chrome://flags/#optimization-guide-on-device-model` -> **Enabled BypassPerfRequirement**
2. Restart Chrome, open `chrome://components`, and update **Optimization Guide On Device Model**.
3. Open `https://clinicflow.mudiageo.tech/login` (or run locally via `pnpm install && pnpm dev`).
4. Sign in with any seeded demo role (password for all demo accounts: `password123`):
   - **Nurse:** `nurse@clinic.com`
   - **Doctor:** `doctor@clinic.com`
   - **Admin:** `admin@clinic.com`
5. Go to **`/admin/settings`** to verify **Hybrid AI & Privacy Governance** shows Chrome Gemini Nano readiness and Remote Config policy.
6. Go to **`/nurse/register`**, enter a complaint in Nigerian Pidgin (e.g. _"Body dey hot since 3 days and pikin dey vomit water"_), and run **Pre-Triage** to observe `ON_DEVICE` inference and PII redaction telemetry.
7. Go to **`/doctor/consult/[id]`** to test the **Take-Home Care Plan**, **RDT / Document Scanner**, and **Completeness Guard**.

### Option B: Test Cloud Fallback

In any standard browser without Gemini Nano enabled, `hybrid-engine.ts` detects unavailability and automatically routes through Firebase AI Logic cloud fallback (`IN_CLOUD` / `SERVER_FALLBACK`) after client-side PII redaction.

---

## 7. Prior-Work Disclosure & Dates

- **Did this project exist before the contest start date?** **Yes** (substantially updated during the contest period).
- **Pre-hackathon baseline tag:** `baseline-pre-buildhybridai-2026` (commit `9837e94`, `2026-11-26 08:52:32 +0000`).
- **First in-scope contest commit:** `f8e000d` (`2026-11-27 08:08:00 +0000`).
- **Summary of new work:** See `EXISTING-APP-DISCLOSURE.md` for the exact file-by-file breakdown.

---

## 8. Fields You Must Fill Personally on Devpost

- **Country / Region of Residence**
- **Submitter Type** (Individual vs. Team — confirm solo or add team members if applicable)
- **Age / Eligibility Confirmation** & Terms Acceptance
- **YouTube Demo Video URL** (must be Public or Unlisted, no password, <= 3:00)
- **Thumbnail (`thumbnail.jpg`) & Gallery Screenshots** uploads
- **Firebase Console Verification** (ensure your local/hosted Firebase project has AI Logic, App Check debug/reCAPTCHA, and Remote Config enabled if testing live)

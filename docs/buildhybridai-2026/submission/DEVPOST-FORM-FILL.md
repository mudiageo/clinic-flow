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

## 2. Elevator Pitch / Tagline Variants (<= 120 chars for Devpost)

### Variant A — Clinical & Privacy Focus (114 chars)

`Zero-latency hybrid AI for rural primary clinics: on-device Gemini Nano triage, PII redaction, and cloud fallback.`

### Variant B — Technical & Fallback Focus (116 chars)

`Offline-first clinic triage on Chrome Gemini Nano with zero-trust PII redaction and Gemini 3.8 Flash cloud fallback.`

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
   Uses `InferenceMode.PREFER_ON_DEVICE` via `firebase/ai` (`getAI` + `GoogleAIBackend`), automatically normalizing structured output schemas across Chrome Gemini Nano (`onDeviceParams.promptOptions.responseConstraint`) and Gemini 3.8 Flash (`inCloudParams.generationConfig.responseSchema`). Every result carries live source telemetry (`ON_DEVICE`, `IN_CLOUD`, or `SERVER_FALLBACK`).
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
- Pilot deployment across primary health centres in Edo and Delta States, Nigeria.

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

## 6. Testing Instructions for Judges (Copy-Ready)

### Option A: Test On-Device with Chrome Gemini Nano (Chrome 158+ Desktop)

The Chrome Prompt API is stable as of Chrome 158, so **no `chrome://flags` setup is required**:

1. Open `https://clinicflow.mudiageo.tech/login` in Chrome 158+ Desktop (or run locally via `pnpm install && pnpm dev`).
2. Switch to the **Web Dashboard** tab and sign in with any seeded demo role (password for all demo accounts: `password123`):
   - **Admin:** `admin@clinic.com`
   - **Nurse:** `nurse@clinic.com`
   - **Doctor:** `doctor@clinic.com`
3. Go to **`/admin/settings`** and scroll to **Hybrid AI Engine & Remote Config Console** to inspect Chrome Gemini Nano readiness, zero-trust PII tokenization status, and Firebase Remote Config policy.
4. Go to **`/nurse/register`** → **Step 3 (Review)**, type a complaint in Nigerian Pidgin containing sample PII (e.g. _"Amina Bello (08031234567) say body dey hot well well since 3 days, pikin dey vomit water"_), and click **Analyze Pre-Triage** to observe structured extraction, PII redaction, and the live inference source badge (`On-Device` or `Cloud Hybrid`).
5. Go to **`/doctor`** → open any patient consultation (`/doctor/consult/[id]`) to test **Encounter Completeness Guard**, **OCR Scanner** (`clinical-doc-scanner.svelte`), and **Care Plan** (`patient-care-plan.svelte`).

### Option B: Test Cloud Fallback

In any browser or environment where Chrome Gemini Nano is unavailable, `hybrid-engine.ts` detects unavailability and automatically routes through Firebase AI Logic cloud fallback (`IN_CLOUD` / `SERVER_FALLBACK` using `gemini-3.8-flash`) after client-side PII redaction.

---

## 7. How ClinicFlow Meets the Main Technology Requirements (Copy-Ready)

> ClinicFlow satisfies the #BuildHybridAI 2026 technical requirements by executing runtime generative AI through the **Firebase AI Logic Web SDK (`firebase/ai`)** configured with `InferenceMode.PREFER_ON_DEVICE` (`src/lib/ai/firebase-client.ts` and `src/lib/ai/hybrid-engine.ts`). When Chrome's built-in **Gemini Nano** Prompt API is available, prompts run 100% locally with zero network egress and structured JSON output via `onDeviceParams.promptOptions.responseConstraint`. When on-device inference is unavailable or multimodal/cloud escalation is needed, Firebase AI Logic automatically falls back to **Gemini 3.8 Flash** (`inCloudParams.generationConfig.responseSchema`) after client-side deterministic PII redaction (`src/lib/ai/pii-redactor.ts`). The integration is backed by **Firebase App Check** (`initializeAppCheck` with `CustomProvider` / debug token support) and **Firebase Remote Config** (`hybrid_ai_enabled`, `cloud_fallback_model`, `max_on_device_input_chars`, `allow_cloud_escalation`).

---

## 8. Prior-Work Disclosure & Start Date (Copy-Ready)

- **Project Start Date (`DD/MM/YY`):** **`13/07/26`** (`13/07/2026`, initial commit `0b2f7e7`)
- **Pre-Hackathon Baseline Tag:** `baseline-pre-buildhybridai-2026` (`9837e94`, `26/11/26`)
- **First In-Scope Contest Commit:** `f8e000d` (`27/11/26`)

**Copy-Ready Devpost Answer ("If this project existed before, what already existed vs. what you built/changed during the submission period"):**

> **What already existed (13/07/2026 – 26/11/2026, tagged at `baseline-pre-buildhybridai-2026`):** ClinicFlow was an existing offline-first Primary Health Centre (PHC) queue and medical record PWA built with SvelteKit, Dexie IndexedDB, Better Auth role-based login, and a Paper & Ink UI.
>
> **What we built and changed during the #BuildHybridAI 2026 submission period (27/11/2026 – 30/11/2026, commits `f8e000d` onward):** We added the entire **Firebase AI Logic Hybrid Inference architecture** (`firebase` v13.4.0, `src/lib/ai/firebase-client.ts`, `src/lib/ai/hybrid-engine.ts`), **Firebase App Check** and **Remote Config** integration, deterministic **on-device PII redaction & local rehydration** (`src/lib/ai/pii-redactor.ts`), **Multilingual Nurse Pre-Triage** (`nurse-pre-triage.svelte` in `/nurse/register`), **Multimodal RDT & Document Scanner** (`clinical-doc-scanner.svelte` in `/doctor/consult/[id]`), **Vernacular Take-Home Care Plans** (`patient-care-plan.svelte`), **Encounter Completeness Guard** (`completeness-guard.svelte`), **Admin Hybrid AI Policy & Telemetry Console** (`hybrid-ai-console.svelte` in `/admin/settings`), and an **Apache-2.0** root `LICENSE`.

---

## 9. Fields You Must Fill Personally on Devpost

- **Country / Region of Residence**
- **Submitter Type** (Individual vs. Team — confirm solo or add team members if applicable)
- **Age / Eligibility Confirmation** & Terms Acceptance
- **YouTube Demo Video URL** (must be Public or Unlisted, no password, <= 3:00)
- **Thumbnail (`thumbnail.jpg`) & Gallery Screenshots** uploads
- **Firebase Console Verification** (ensure your local/hosted Firebase project has AI Logic, App Check debug/reCAPTCHA, and Remote Config enabled if testing live)

# Devpost Judging Criteria Answer Bank — ClinicFlow

Mapped directly to the four **#BuildHybridAI 2026** judging criteria.

---

## 1. Technological Implementation

### Runtime Architecture & Rule Compliance

- **Runtime AI Import & Call Path:**
  - [src/lib/ai/firebase-client.ts](file:///home/kali/clinic-flow/src/lib/ai/firebase-client.ts) imports `getAI`, `getGenerativeModel`, `GoogleAIBackend`, and `InferenceMode` from `'firebase/ai'`, plus `initializeAppCheck` / `CustomProvider` from `'firebase/app-check'` and `getRemoteConfig` / `fetchAndActivate` from `'firebase/remote-config'`.
  - `getHybridGenerativeModel()` instantiates `getGenerativeModel(ai, { model, mode: InferenceMode.PREFER_ON_DEVICE, systemInstruction, inCloudParams, onDeviceParams })`.
  - [src/lib/ai/hybrid-engine.ts](file:///home/kali/clinic-flow/src/lib/ai/hybrid-engine.ts) executes `model.generateContent(inputPayload)` through that Firebase AI Logic model handle, reads `response.inferenceSource` (`ON_DEVICE` vs `IN_CLOUD`), and falls back cleanly if client execution cannot run.
- **Dual Schema Normalization:**  
  Structured JSON output is enforced identically across both runtimes by passing `inCloudParams.generationConfig = { responseMimeType: 'application/json', responseSchema: params.schema }` alongside `onDeviceParams.promptOptions = { responseConstraint: params.schema }`.
- **Companion Firebase Services:**
  - **App Check:** Initialized via `initializeAppCheck()` with `CustomProvider` supporting `PUBLIC_FIREBASE_APPCHECK_DEBUG_TOKEN` for local/demo environments.
  - **Remote Config:** `hybrid_ai_enabled` (kill switch), `cloud_fallback_model` (`gemini-3.8-flash`), `max_on_device_input_chars` (`4000`), and `allow_cloud_escalation` (`true`).

### Privacy, Data-Save, and Failure / Fallback Behaviour

- **Zero-Trust PII Redaction (`src/lib/ai/pii-redactor.ts`):**  
  Before any prompt leaves the UI component, `redactPii()` replaces known patient names, Nigerian phone numbers (`+234` / `070` / `080` / `081` / `090`), clinic IDs (`CF-*`, `ID:*`), residential addresses, and conversational name introductions (`named ...`, `patient is ...`) with deterministic surrogate tokens (`[PATIENT_NAME_1]`, `[PHONE_NUM_1]`, `[CLINIC_RECORD_ID_1]`, `[RESIDENTIAL_COMMUNITY_1]`). After inference, `rehydratePii()` restores original identifiers strictly in browser memory.
- **Data-Save Behaviour:**  
  ClinicFlow is local-first (Dexie IndexedDB + cursor-based sync). AI suggestions are **never** auto-committed as final medical diagnoses; nurses and doctors explicitly review, edit, and accept structured fields before saving to the local/synced record.
- **Failure & Fallback Behaviour:**
  1. If Chrome Gemini Nano is available (`LanguageModel.availability()` / `ai.languageModel.capabilities()`), Firebase AI Logic executes `ON_DEVICE`.
  2. If Nano is unavailable, downloading, or fails on multimodal/long input, Firebase AI Logic automatically escalates `IN_CLOUD` (using `cloud_fallback_model` from Remote Config) with PII already redacted.
  3. If Firebase client config is incomplete or offline/blocked, `executeHybridPrompt()` catches the error and falls back cleanly to `SERVER_FALLBACK` (`@google/genai` via SvelteKit remote functions) or safe empty/redacted state without crashing the clinical UI.

---

## 2. Design

- **Zero Demo Clutter:** Every hybrid AI capability is embedded directly inside ClinicFlow's production **Paper & Ink** clinical aesthetic—not a separate "AI chatbox" page.
- **Role-First Integration:**
  - Nurses see **Pre-Triage** inside Step 3 of `/nurse/register`.
  - Doctors see **Completeness Guard** in the consultation sidebar and **Take-Home Care Plan** / **RDT Document Scanner** tabs inside `/doctor/consult/[id]`.
  - Administrators see **Hybrid AI Policy & Telemetry** inside `/admin/settings`.
- **Trust & Transparency:** Every component displays an `<AiDisclaimer>` safety notice, explicit inference source telemetry (`ON_DEVICE` vs `IN_CLOUD` vs `SERVER_FALLBACK`), latency in milliseconds, and redacted PII count—making hybrid routing observable without breaking clinical focus.

---

## 3. Potential Impact

- **Target Audience:** Frontline nurses, community health extension workers (CHEWs), and doctors in low-connectivity rural Nigerian Primary Health Centres (PHCs) handling 80–120 patients per shift.
- **Measurable Value:**
  - **Zero-connectivity resilience:** Routine symptom structuring and Manchester Triage prioritization continue working when cellular data drops.
  - **Language equity:** Converts Nigerian Pidgin, Yoruba, Hausa, and Igbo complaints into standardized clinical notes, and translates discharge instructions down to a 4th-grade reading level for caregivers.
  - **Patient safety:** Completeness Guard catches omitted pediatric vitals (temperature, respiratory rate) before a consultation is closed.

---

## 4. Quality of the Idea

- **Privacy-First Hybrid Routing (Non-Obvious Use):** Instead of treating on-device AI merely as a cost optimization, ClinicFlow uses on-device processing and deterministic tokenization as a **privacy firewall** for sensitive health records—ensuring raw PII never leaves the clinic's device even when cloud escalation is used.
- **Clinical Human-in-the-Loop:** AI never diagnoses or prescribes autonomously. It structures intake, flags missing safety checks, reads RDT cassettes for verification, and drafts plain-language patient handouts that clinicians approve.

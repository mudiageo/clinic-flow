# Existing App Disclosure — ClinicFlow (#BuildHybridAI 2026)

ClinicFlow is an existing local-first Primary Health Centre (PHC) management and queue application that was **significantly updated during the #BuildHybridAI 2026 contest window**.

## Git Verification Markers

- **Pre-Contest Baseline Tag:** `baseline-pre-buildhybridai-2026`
  - **Commit Hash:** `9837e94`
  - **Commit Date:** `2026-11-26 08:52:32 +0000`
  - **Scope:** Completed Paper & Ink UI redesign, offline Dexie store, queue ticketing, Better Auth staff login, and clinic CRUD workflows.
- **First In-Scope Contest Commit:** `f8e000d`
  - **Commit Date:** `2026-11-27 08:08:00 +0000`
  - **Commit Message:** `feat(ai): integrate Firebase AI Logic hybrid inference, on-device PII redaction, multimodal scanner, and pre-triage (#BuildHybridAI 2026)`
- **Documentation & Submission Commit:** `db11a2b` (`2026-11-27 14:19:10 +0000`)

---

## File-by-File Separation (`baseline-pre-buildhybridai-2026..HEAD`)

### Net-New Files Built During the Contest Period

| File Path                                           | Purpose                                                                                                                                                                                                                                                                                                                            |
| :-------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `LICENSE`                                           | Added Apache License 2.0 at repository root for open-source compliance.                                                                                                                                                                                                                                                            |
| `src/lib/ai/firebase-client.ts`                     | Initializes Firebase Web App, App Check (`CustomProvider` + debug token), Remote Config (`hybrid_ai_enabled`, `cloud_fallback_model`, `max_on_device_input_chars`, `allow_cloud_escalation`), and Firebase AI Logic (`getAI`, `getGenerativeModel`, `GoogleAIBackend`, `InferenceMode.PREFER_ON_DEVICE`).                          |
| `src/lib/ai/pii-redactor.ts`                        | Client-side deterministic PII tokenizer and local rehydrator (`redactPii`, `rehydratePii`) for names, Nigerian phone numbers, clinic IDs, and residential addresses.                                                                                                                                                               |
| `src/lib/ai/hybrid-engine.ts`                       | Hybrid inference orchestrator (`executeHybridPrompt`, `checkNanoAvailability`) with dual JSON schema normalization (`onDeviceParams.promptOptions.responseConstraint` vs `inCloudParams.generationConfig.responseSchema`), latency tracking, source tagging (`ON_DEVICE` / `IN_CLOUD` / `SERVER_FALLBACK`), and failover handling. |
| `src/lib/components/nurse-pre-triage.svelte`        | Multilingual presenting complaint parser (Pidgin, Yoruba, Hausa, Igbo, English), Manchester Triage priority suggestion, and follow-up question generator.                                                                                                                                                                          |
| `src/lib/components/clinical-doc-scanner.svelte`    | Multimodal webcam/image scanner for Malaria RDT cassettes, urinalysis strips, and handwritten prescription slips.                                                                                                                                                                                                                  |
| `src/lib/components/patient-care-plan.svelte`       | Grade-4 reading level take-home care plan generator with vernacular translation and printable low-ink layout.                                                                                                                                                                                                                      |
| `src/lib/components/completeness-guard.svelte`      | Encounter completeness and red-flag vital sign auditor prior to consultation close.                                                                                                                                                                                                                                                |
| `src/lib/components/hybrid-ai-console.svelte`       | Admin telemetry and Firebase Remote Config policy console showing Chrome Gemini Nano status and inference routing metrics.                                                                                                                                                                                                         |
| `docs/features/hybrid-ai-triage-plan.md`            | Feature architecture and AI safety plan.                                                                                                                                                                                                                                                                                           |
| `docs/features/hybrid-ai-triage-tasks.md`           | Implementation checklist.                                                                                                                                                                                                                                                                                                          |
| `docs/features/buildhybridai-devpost-submission.md` | Hackathon architecture and submission notes.                                                                                                                                                                                                                                                                                       |
| `docs/buildhybridai-2026/submission/*`              | Complete Devpost submission packet, screenshots, thumbnail, and video production assets.                                                                                                                                                                                                                                           |

### Contest-Period Modifications to Existing Files

| File Path                                                 | What Changed in Contest Window                                                                                                                               |
| :-------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `package.json` / `pnpm-lock.yaml` / `pnpm-workspace.yaml` | Added `firebase` (`^13.4.0`) dependency for Firebase AI Logic, App Check, and Remote Config.                                                                 |
| `.env.example`                                            | Added `PUBLIC_FIREBASE_*`, `PUBLIC_FIREBASE_APPCHECK_DEBUG_TOKEN`, `PUBLIC_FIREBASE_APPCHECK_RECAPTCHA_KEY`, and `PUBLIC_FIREBASE_AI_FALLBACK_MODEL`.        |
| `src/routes/(app)/nurse/register/+page.svelte`            | Integrated `<NursePreTriage />` into Step 3 registration & triage queue assignment.                                                                          |
| `src/routes/(app)/doctor/consult/[id]/+page.svelte`       | Integrated `<CompletenessGuard />` in consultation sidebar and added `Care Plan` and `Scanner` tabs with `<PatientCarePlan />` and `<ClinicalDocScanner />`. |
| `src/routes/(app)/admin/settings/+page.svelte`            | Integrated `<HybridAiConsole />` into facility settings.                                                                                                     |

### Pre-Existing Baseline (Credibility Context Only)

- Local-first SvelteKit + Dexie IndexedDB clinical data layer, cursor-based sync engine, Better Auth role-based authentication (`nurse`, `doctor`, `admin`, `superadmin`, `pharmacy`, `receptionist`, `chew`), and the Paper & Ink design system existed prior to `baseline-pre-buildhybridai-2026` (`9837e94`).
- Existing server-side `@google/genai` remote helper (`src/lib/remote/ai.remote.ts`) was retained strictly as a resilient server fallback behind the new Firebase AI Logic hybrid layer.

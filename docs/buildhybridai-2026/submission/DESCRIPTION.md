# ClinicFlow — Public Description

**ClinicFlow** is an offline-first clinical workflow and queue management web application built for primary health centres (PHCs) in low-connectivity regions.

Powered by **Firebase AI Logic** (`InferenceMode.PREFER_ON_DEVICE`) and **Chrome Gemini Nano**, ClinicFlow brings sub-second, privacy-preserving AI directly to frontline nurses and doctors:

- **Multilingual Nurse Pre-Triage:** Converts spoken or typed patient complaints in Nigerian Pidgin, Yoruba, Hausa, Igbo, or English into structured clinical notes and suggested Manchester Triage priorities.
- **Zero-Trust On-Device PII Redaction:** Deterministically strips patient names, phone numbers, clinic IDs, and addresses on-device before any prompt is processed, rehydrating identifiers strictly in browser memory.
- **Multimodal RDT & Document Scanner:** Uses device cameras to read Malaria rapid diagnostic test strips and handwritten prescription slips into structured clinical records.
- **Vernacular Take-Home Care Plans:** Translates complex discharge instructions into 4th-grade reading level handouts in local languages.
- **Encounter Completeness Guard:** Audits active consultations for missing red-flag vitals before sign-off.
- **Resilient Cloud Fallback:** Automatically escalates to cloud Gemini models via Firebase AI Logic—governed by Firebase App Check and Remote Config—whenever on-device models are unavailable or a task requires higher capacity.

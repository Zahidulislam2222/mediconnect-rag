# Architecture in short

Reviewed 2026-12-25. The [architecture document](https://github.com/Zahidulislam2222/mediconnect-infrastructure-production/blob/main/docs/ARCHITECTURE.md) is the full text.

| Service | Language | Task |
|---|---|---|
| patient-service | Node.js, TypeScript | Profile, vitals, allergies, immunizations, care plans, consent, export, erasure |
| doctor-service | Node.js, TypeScript | Records, prescriptions, laboratory, referrals, clinical tools |
| booking-service | Node.js, TypeScript | Visits, payments, plans |
| communication-service | Node.js, TypeScript | Messages, video, assistant, symptom checker |
| staff-service | Node.js, TypeScript | Shifts, tasks, announcements, directory |
| admin-service | Python, FastAPI | People, audit records, health of the services |
| dicom-service | Python, FastAPI | Scans |

The services run on Google Cloud Run in a US and an EU region. Sign-in, records, files and the chat gateway are on AWS in the matching region. Kubernetes, Lambda and Azure definitions are kept as reference and are switched off.

## Shared code (`backend_v2/shared/`)

| File | Task |
|---|---|
| `settings.ts` | Checked settings of all services |
| `region-context.ts` | The region must match the sign-in |
| `patient-access.ts` | Who may open a record |
| `kms-crypto.ts` | Second encryption of personal fields (AES-256-GCM) |
| `audit.ts` | Audit records |
| `logger.ts` | Log lines without personal data |
| `validation.ts` | Checks of requests |

A request passes sign-in, region, role, ownership and input checks before any data is read.

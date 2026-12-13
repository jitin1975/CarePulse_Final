# CarePulse: project summary

CarePulse is a sepsis early-warning and multi-hospital care platform. It scores a patient's vital signs every hour and alerts a doctor when the risk is high. It is a research prototype, not a diagnostic tool.

**Research question:** how well can sepsis be predicted from only the vitals a wearable can measure?

**Team:** Monish Reddy (IMT2023575), Surya Sumeet Singh (IMT2023590), Jitin Venkata Sai (IMT2023057)

## What is built

| Portal | What users can do |
|---|---|
| Patient | Register with an email code, view vitals and risk, share data with a doctor or revoke it |
| Hospital | Request access, manage staff and roles, view consenting patients, alerts and Sepsis Watch |
| Owner | Create, disable or delete hospitals and their first administrator |

Prescription and chest X-ray pages are placeholders that analyse nothing. Vitals cannot be typed into the app, and no wearable is connected; demo readings are loaded by a script.

A doctor sees a patient's data only if their role has the permission and the patient has given consent.

**Technology:** TanStack Start (React), Express and TypeScript, MongoDB, a FastAPI model service, Brevo for email, hosted on Cloudflare and Render.

## Machine learning

Inputs are heart rate, SpO2, temperature, respiratory rate, age and gender, trained on PhysioNet/CinC 2019 ICU data.

| Model | Test AUROC |
|---|---|
| Logistic Regression | 0.662 |
| XGBoost | 0.706 |
| LSTM | 0.701 |
| GRU | 0.700 |
| Self-supervised LSTM (used by the app) | 0.701 |
| Same network without pretraining | 0.698 |

Preliminary results with simulated wearable errors (Stage 2 notebook; these models are unfinished and not used by the app):

| Model | ICU data | ICU model on wearable-like data | Retrained on wearable-like data |
|---|---|---|---|
| XGBoost | 0.706 | 0.554 | 0.650 |
| Self-supervised LSTM | 0.701 | 0.568 | 0.655 |

The signal is weak: at the HIGH level only about 8% of alerts are true positives.

## Not built (future work)

The original proposal also describes Kafka, PostgreSQL, Redis, edge processing, WebSockets, a RAG assistant and a digital twin. None of these are in the app.

## Links

- Code: https://github.com/monish8805/carepulse
- User manual: [USER_MANUAL.md](USER_MANUAL.md)
- Setup: [RUN_ON_YOUR_COMPUTER.md](RUN_ON_YOUR_COMPUTER.md)
- Patient portal: https://carepulse-patient.monureddig.workers.dev
- Hospital portal: https://carepulse-hospital.monureddig.workers.dev
- Owner portal: https://carepulse-owner.monureddig.workers.dev

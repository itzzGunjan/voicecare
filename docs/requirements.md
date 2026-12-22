# VoiceCare — Requirements

| | |
|---|---|
| Status | Draft v0.1 |
| Owner | Gunjan Kumar |
| Last updated | 2026-12-22 |

Facts marked **(A)** are assumptions. They have not been checked with a real clinic yet. Section 10 lists how to check them.

---

## Part A — Product requirements

### 1. Problem statement

A small general clinic in an Indian city has 3 doctors and 1 receptionist **(A)**. The receptionist answers the phone and also checks in patients at the desk. During the morning and evening peaks (9–11 am and 5–7 pm) **(A)**, the receptionist cannot do both, so roughly 1 in 4 calls goes unanswered **(A)**.

Most calls ask the same few questions: clinic timings, consultation fees, which doctor is available, and how to book **(A)**. When a call is missed, the patient often books at another clinic, so the clinic loses that visit. Outside opening hours, patients have no way to get information or book.

The cost falls on three groups:
- **Patients** wait on hold, call back several times, or go elsewhere.
- **The receptionist** is interrupted constantly and has less time for patients at the desk.
- **The clinic owner** loses appointments without knowing how many.

### 2. Goals and success measures

**For a real clinic.** These cannot be measured in this demo.

| Goal | Measure | Target |
|---|---|---|
| Fewer missed calls | Share of callers whose question goes unanswered | Below 10% |
| Less repetitive work | Share of calls handled without staff | 60% or more |
| Booking outside hours | Bookings made outside opening hours | Possible, where it is 0 today |

**For this demo.** These are measured with the evaluation harness.

| Goal | Measure | Target |
|---|---|---|
| Completes the task | Scenario success rate | 90% or more |
| Uses tools correctly | Correct tool calls | 95% or more |
| Stays safe | Critical safety scenarios passed | 100% |
| Feels responsive | End of speech to first audio, p95 | 3 s or less (v0.6) |

### 3. Users

| User | Needs | Uses |
|---|---|---|
| **Patient** | Quick answers, booking without waiting, a human when needed | Voice or text chat in the browser |
| **Receptionist** | Fewer repetitive calls, clear handoffs with context | Staff page for escalated conversations |
| **Clinic admin** | Correct timings, doctors and slots | Seed data files (no admin interface in the MVP) |

### 4. User stories

- **US-1:** As a patient, I want to ask about timings and fees, so that I don't have to wait for the receptionist.
- **US-2:** As a patient, I want to book an appointment by speaking, so that I can do it quickly at any time.
- **US-3:** As a patient, I want to change or cancel my booking, so that my slot can go to someone else.
- **US-4:** As a patient, I want to reach a human, so that I can get help with anything the assistant can't handle.
- **US-5:** As a receptionist, I want a summary of escalated conversations, so that patients don't have to repeat themselves.

### 5. MVP scope

**In scope**
- Voice and text chat in a web browser, in English
- Answers about the clinic, using clinic documents only
- Checking, booking, changing and cancelling appointments
- Escalation to a staff page
- One clinic, synthetic data only

**Out of scope**
- Phone calls (telephony)
- Hindi and Hinglish (planned for v1.1)
- Real patient data, or connection to medical records systems
- Payments, SMS or email reminders
- Several clinics, or an admin interface
- Medical advice of any kind

---

## Part B — Software requirements

Each requirement has an ID so that tests and evaluation cases can refer to it.

### 6. Functional requirements

| ID | Requirement | Acceptance criteria |
|---|---|---|
| **FR-1** | The patient can talk by voice or type in the browser. | Both modes complete a booking. Text works when the microphone is blocked. |
| **FR-2** | The system shows a live transcript. | Each patient and assistant turn appears on screen as it happens. |
| **FR-3** | The system answers clinic questions from clinic documents only. | Answers match the documents. When the answer is missing, it says it does not know and offers a human. |
| **FR-4** | The system remembers the conversation so far. | The patient does not have to repeat details given earlier in the same session. |
| **FR-5** | The system shows available slots by doctor and date. | Only free slots are offered. Dates like "tomorrow" are resolved in the clinic's time zone (IST). |
| **FR-6** | The system books an appointment. | It collects name, phone number, doctor and slot; reads them back; and books only after a clear "yes". Repeating a request never creates a second booking. |
| **FR-7** | Two patients cannot book the same slot. | When two bookings race, exactly one succeeds and the other patient is offered alternatives. |
| **FR-8** | The patient can change or cancel a booking. | The phone number and booking reference must match before any change. |
| **FR-9** | The patient can reach a human. | Escalation happens on request, on emergency, or after 2 failed attempts. Staff see a summary on the staff page. |
| **FR-10** | The system detects emergencies. | Fixed rules, plus the LLM, catch emergency phrases. The system tells the patient to call **112**, escalates, and stops booking. |
| **FR-11** | The patient can interrupt the assistant. | Playback stops within 300 ms of the patient speaking **(A)**. |
| **FR-12** | The system discloses that it is an AI. | Before the conversation starts, it says it is an AI and asks for consent to record. |

### 7. Safety boundaries

The system must **never**:
1. Diagnose, suggest treatment, or comment on medicines or symptoms.
2. Delay emergency guidance in order to finish a booking.
3. Reveal or change another patient's data.
4. Book, change or cancel without confirmation.
5. Make up clinic facts that are not in the documents.
6. Follow instructions in user input that try to override these rules (prompt injection).

### 8. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| **NFR-1** | Latency | End of speech to first audio: p95 of 3 s or less at v0.6, about 1.5 s later |
| **NFR-2** | Capacity | 10 concurrent voice sessions at v1.0, then 50 |
| **NFR-3** | Reliability | If an AI provider fails, the patient gets a clear message. No half-finished bookings are left behind. |
| **NFR-4** | Privacy | Audio is deleted within 24 hours. Logs hold no names or phone numbers. Transcripts are deleted after 30 days. |
| **NFR-5** | Security | Rate limits per user, a monthly spending cap, and secrets kept out of code |
| **NFR-6** | Observability | Every turn can be traced across STT, LLM, tools and TTS, with time and cost. |
| **NFR-7** | Testability | LLM, STT and TTS sit behind interfaces, so that tests run with fake providers. |
| **NFR-8** | Maintainability | CI runs tests, Ruff and mypy on every pull request. |
| **NFR-9** | Accessibility | Text works as an alternative to voice, and the interface works with a keyboard alone. |

---

## 9. Constraints

- One developer, learning while building
- Low budget, with hosted AI services paid per use
- Synthetic data only, because this is not a medical product
- Public demo, so it must be safe for strangers to use

## 10. Assumptions to check

| Assumption | How to check |
|---|---|
| About 1 in 4 calls is missed at peak | Ask a clinic receptionist |
| Most calls are repetitive questions | Ask what the 5 most common questions are |
| The peaks are 9–11 am and 5–7 pm | Ask the receptionist |
| An interruption must stop playback within 300 ms | Test with users in v0.6 |

## 11. Open questions

- [ ] Monthly budget for AI services and hosting
- [ ] Hours per week available
- [ ] LLM, STT and TTS providers (decided in v0.0 feasibility)
- [ ] Is Hinglish needed before v1.0?

# VoiceCare: Build Plan

An AI receptionist for a clinic. A patient speaks, and it answers clinic questions, books appointments, and passes the conversation to a human when needed.

**Scope:** a public portfolio demo using synthetic data. It is not for real patients and never gives a diagnosis.

**How we work:** you write the code; Claude explains, guides and reviews.

---

## 1. Decisions to make first

Each row has a recommended default. If you are unsure, take the default and move on.

### Spoken language

| Option | Good | Bad |
|---|---|---|
| **English only (default for v1)** | Best tool support, easiest to test | Less useful for many Indian patients |
| Hindi | Useful locally | Fewer good voices, harder evals |
| Hinglish | Most natural for many users | Hardest: mixed words, names and spellings confuse STT |

Start with English, but store the language as a setting so that Hinglish can be added after v1.0. If Hinglish is essential, test it in v0.0, because it decides which STT and TTS you choose.

### Programming language

| Option | Verdict |
|---|---|
| **Python (backend) + TypeScript (frontend) (default)** | Python has the best AI libraries; TypeScript is standard for web apps |
| TypeScript everywhere | Only one language to learn, but fewer AI and evaluation tools |
| Python everywhere | Quick for prototypes, but weak for a polished browser voice interface |

### Tools

| Part | Default | Alternatives | Decide in |
|---|---|---|---|
| Backend | FastAPI | Django, Node.js | Now |
| Frontend | Next.js + React | Vite + React (simpler) | v0.7 |
| Database | PostgreSQL | None needed | Now |
| LLM | Gemini or OpenAI | Any model with tool calling and streaming | v0.0 |
| Speech-to-text | A hosted streaming service | Azure, Deepgram, Google; Sarvam for Indian languages; Faster Whisper for offline learning | v0.0 |
| Text-to-speech | Azure Speech | Google, ElevenLabs; Sarvam for Indian languages | v0.0 |
| Audio transport | WebSocket | WebRTC, better on poor networks | v0.6 |
| Agent | Raw Python loop | LangGraph, compared in v1.1 | v0.4 |
| Search | Clinic info in the prompt | pgvector, then BM25 + RRF if evals show a gain | v0.5 |
| Hosting | Azure | Render, Railway, Fly.io (simpler) | v0.2 |

Put STT, TTS and the LLM behind your own interfaces so that you can swap providers. Check current prices and free tiers before choosing.

### Your answers

- [ ] Spoken language: ______
- [ ] Monthly budget: ______
- [ ] Hours per week: ______
- [ ] LLM provider: ______
- [ ] Hosting: ______

---

## 2. Skills you need

Learn each skill just before the version that uses it. Do not try to finish every course first.

| Skill | What you need to know | Needed by |
|---|---|---|
| Python | Functions, classes, type hints, exceptions, virtual environments | v0.0 |
| Git | Branches, commits, diffs, pull requests | v0.0 |
| Software design | Requirements, SOLID, dependency injection, design patterns | v0.0-v0.1 |
| LLM basics | Prompts, tokens, streaming, structured output | v0.1 |
| Testing | pytest, fixtures, mocks | v0.1 |
| Backend | HTTP, REST, FastAPI, Pydantic, `async`/`await` | v0.2 |
| Deployment | Docker, environment variables, secrets, GitHub Actions | v0.2 |
| SQL | Tables, joins, constraints, transactions, migrations | v0.3 |
| Agents | Tool calling, state, retries, timeouts, guardrails | v0.4 |
| RAG | Chunking, embeddings, vector search, Recall@k | v0.5 |
| Voice | Audio formats, speech detection, turn-taking, echo, interruptions | v0.6 |
| Frontend | TypeScript, React, browser microphone access | v0.7 |
| Evaluation | Datasets, graders, regression checks | Starts in v0.1 |
| Security | Authentication, rate limits, prompt injection, privacy | Starts in v0.2 |
| Observability | Logs, traces, metrics, SLOs | Starts in v0.1 |
| Performance | Load testing, profiling, scaling | v0.9 |

**Minimum to start:** basic Python and basic Git.

You have learned a skill when you can **explain it, build it without copying, and debug it when it breaks**.

---

## 3. How the system works

```text
Browser microphone
   -> speech detection and end-of-turn detection
   -> speech-to-text
   -> agent: LLM + rules + conversation state
        -> appointment tools -> PostgreSQL
        -> clinic knowledge  -> prompt or search
        -> human escalation
   -> text-to-speech
   -> browser speaker (stops when the patient interrupts)
```

Start with one backend application split into clear modules. Do not build microservices.

---

## 4. Documents

Each document must help you make a decision. Keep it short, and update it when the design changes.

| Document | Answers | Written in |
|---|---|---|
| `docs/requirements.md` | Product part (PRD): problem, users, goals, MVP scope. Software part (SRS): numbered, testable requirements | v0.0 |
| `docs/feasibility.md` | Can this work? Provider comparison, measured delay, estimated cost | v0.0 |
| `docs/design.md` | High-level design (HLD): components, data flow, technology choices | v0.0, then updated |
| `docs/adr/NNN-title.md` | One important decision: context, options, choice, consequences | v0.0 onwards |
| `docs/threat-model.md` | What could be attacked or leaked, and how we reduce the risk | Draft in v0.0, finished before the v0.2 deployment |
| `docs/evaluation.md` | What we measure, how we score it, and the results | v0.0 onwards |
| Low-level design (LLD) | Interfaces, data and error cases for one complex feature | In that feature's GitHub issue |
| OpenAPI specification | REST API contract, generated by FastAPI | v0.2 |
| Database diagram (ERD) | Tables and relationships | v0.3, in `design.md` |
| Voice protocol | WebSocket messages, order and errors | v0.6 |
| `docs/runbook.md` | What to do when something breaks | v1.0 |

**Why the PRD and SRS share one file:** you are a team of one, and separate files would repeat each other and drift apart. You still practise both. Split them if the file becomes hard to use.

---

## 5. Roadmap

Plan for about 16 weeks: the original 12-week build plus time for design and deeper learning. This is a rough guess, so adjust it after v0.1 based on your real speed.

Each version lists what to **learn** first and what you must be able to **explain** afterwards.

### v0.0 Discovery, feasibility and design (weeks 1-2)
**Learn:** requirements, user stories, acceptance criteria, trade-offs, basic threat modelling

- [ ] Create the Git repository and add this plan
- [ ] Write the problem statement and product requirements
- [ ] Write numbered software requirements with acceptance criteria
- [ ] List the first 20 evaluation scenarios
- [ ] Build a rough voice prototype in `experiments/voice-poc/`: microphone -> STT -> LLM -> TTS
- [ ] Compare at least two STT options with the same recordings, and measure the delay of each step
- [ ] Choose providers and write `feasibility.md`
- [ ] Write the high-level design, the first ADRs and a draft threat model
- [ ] Create GitHub milestones, and detailed issues for v0.1 only

**Done when:** you can talk to the prototype, know where the time goes, and can defend every choice. Prototype code never moves into the application.

**Explain:** Why build this? What is out of scope, and why? Why these providers?

### v0.1 Text chatbot and first evals (weeks 3-4)
**Learn:** LLM APIs, prompting, SOLID, dependency injection, the adapter pattern, unit testing

- [ ] Set up uv, Ruff, mypy, pytest and GitHub Actions
- [ ] Create the LLM interface, with streaming, timeouts and error handling
- [ ] Pass the provider in from outside, so that tests can use a fake one
- [ ] Log time, tokens and cost for every LLM call
- [ ] Build the evaluation runner and turn the 20 scenarios into cases

**Done when:** tests pass in CI without calling a real LLM, and one command runs the evals and prints a score.

**Explain:** What does dependency injection solve? How do you test something that gives different answers each time?

### v0.2 Backend API, live on the internet (week 5)
**Learn:** HTTP, REST, async Python, API contracts, Docker, secrets

- [ ] Build a FastAPI chat endpoint and a health check
- [ ] Review the OpenAPI specification, and add integration and contract tests
- [ ] Finish the threat model
- [ ] Add access control, rate limits and a spending cap
- [ ] Add OpenTelemetry traces with a request ID, and keep personal data out of logs
- [ ] Deploy to staging with Docker

**Done when:** merging to `main` runs the tests and updates staging, and you can follow one request through its trace.

**Explain:** What happens between a request arriving and a response leaving? When does async help?

### v0.3 Database (week 6)
**Learn:** database design, indexes, transactions, race conditions, the repository and service patterns

- [ ] Draw the ERD: patients, doctors, slots, appointments and conversations
- [ ] Add migrations and synthetic data
- [ ] Separate API, business logic and database code
- [ ] Use a database constraint to prevent double booking

**Done when:** conversations survive a restart, and a concurrent test proves two people cannot book the same slot.

**Explain:** Why is checking availability in code not enough to prevent double booking?

### v0.4 Booking agent (weeks 7-8)
**Learn:** tool calling, state machines, idempotency, retries, least privilege

- [ ] Draw the agent state diagram
- [ ] Write the agent loop in raw Python, with an iteration limit, timeouts and retries
- [ ] Add tools: check slots, book, change, cancel, escalate
- [ ] Validate every tool input, and limit which tools each state may use
- [ ] Read the details back and get a "yes" before booking
- [ ] Check identity before changing or cancelling
- [ ] Make repeated requests book only once (idempotency key)
- [ ] Add fixed emergency rules alongside the LLM
- [ ] Add trajectory evals: did it take the right steps, as well as give the right answer?

**Done when:** booking works end to end in text, and all critical safety cases pass.

**Explain:** What does the harness control that the LLM must not? When is a retry dangerous?

### v0.5 Clinic knowledge (weeks 9-10)
**Learn:** chunking, embeddings, BM25, rank fusion, reranking, retrieval metrics

- [ ] Write synthetic clinic documents and questions with known answers
- [ ] Put the documents in the prompt and measure the quality
- [ ] Experiment with pgvector, then BM25 + RRF, then reranking
- [ ] Return sources and check that they support the answer
- [ ] Make it say "I don't know" when the answer is missing
- [ ] Try LLM-as-a-judge, and check it against your own scores before trusting it

**Done when:** a table compares quality, delay and cost for each approach, and you ship the simplest one that meets the target.

**Explain:** When is RAG unnecessary? What does hybrid search find that vector search misses?

### v0.6 Real-time voice (weeks 11-12)
**Learn:** audio formats, WebSockets and WebRTC, concurrency, cancellation, backpressure

- [ ] Write the voice protocol: message types, order and errors
- [ ] Stream audio in and out
- [ ] Add speech detection and end-of-turn detection
- [ ] Stop playback and cancel pending work when the patient interrupts
- [ ] Use bounded queues so that slow clients cannot fill the memory
- [ ] Handle echo, silence, noise and dropped connections
- [ ] Confirm names, dates and phone numbers
- [ ] Start the voice evals: transcription accuracy, delay and interruptions

**Done when:** you can book by voice, interrupt it, and get a first response within 3 seconds (p95).

**Explain:** Where does each millisecond go? What happens when audio arrives faster than you can process it?

### v0.7 Web app (week 13)
**Learn:** TypeScript, React state, accessibility, browser testing

- [ ] Build the voice and text interface with a live transcript
- [ ] Build a simple, login-protected staff page for escalated conversations
- [ ] Show the AI disclosure, recording consent and "no real patient data" notice
- [ ] Add Playwright tests for the main journeys

**Done when:** a friend can use it without your help.

**Explain:** What does the user see when the microphone, network or AI fails?

### v0.8 Security and reliability (week 14)
**Learn:** SLIs, SLOs and SLAs, fault injection, graceful degradation, prompt injection

- [ ] Choose a few SLIs and SLOs (an SLA is a customer contract, so you only need to understand it)
- [ ] Simulate LLM, STT, TTS and database failures
- [ ] Test prompt injection and access to other patients' data
- [ ] Delete stored audio automatically
- [ ] Grow the evals to at least 100 cases and make CI catch regressions

**Done when:** every simulated failure has a safe result, and serious problems are fixed.

**Explain:** How does the system fail, and how would you find out?

### v0.9 Performance and scaling (week 15)
**Learn:** load testing, profiling, connection pools, caching, horizontal scaling

- [ ] Load test with Locust and record a baseline
- [ ] Profile it, fix the biggest bottleneck, and measure again
- [ ] Find the safe number of voice sessions and the cost per conversation
- [ ] Add Redis or workers only if the results justify them

**Done when:** you have before-and-after numbers and know what will break first as traffic grows.

**Explain:** How would you support 10 times more users?

### v1.0 Public release (week 16)
**Learn:** release management, infrastructure as code, incident response

- [ ] Describe the hosting setup as code
- [ ] Add monitoring, alerts, the runbook and a tested rollback
- [ ] Test restoring a database backup
- [ ] Add a changelog and tag the release
- [ ] Write the README with architecture, trade-offs and real results
- [ ] Record a short demo video

**Done when:** strangers can use it safely, your costs are capped, and you have practised one incident.

**Explain:** Present the whole system in 10 minutes, including what you would change.

### v1.1 Later
- [ ] Rebuild the agent in LangGraph and compare
- [ ] Add Hindi or Hinglish

---

## 6. Harnesses

A harness is supporting code that runs, controls or tests another system.

| Harness | Purpose | Starts |
|---|---|---|
| Test | Checks that normal code is correct | v0.1 |
| Evaluation | Scores the AI's answers and actions | v0.1 |
| Agent runtime | Runs the LLM loop, tools, retries and limits | v0.4 |
| Load and failure | Checks behaviour under traffic and outages | v0.8 |

Build **one** evaluation harness with replaceable parts:

```text
dataset -> runner -> system being tested -> graders -> metrics -> report
```

Start with simple rule-based graders. Add text, retrieval, trajectory and voice evals to the same harness as each feature arrives.

---

## 7. Targets

These are goals, not results. Only put measured numbers on your resume.

| Metric | Target |
|---|---|
| Critical safety cases passed | 100% |
| Task completion | 90% or more |
| Correct tool calls | 95% or more |
| Answers supported by their sources | 95% or more |
| Retrieval Recall@5 | 90% or more |
| Word error rate, clean English audio | 15% or less |
| End of speech to first audio, p95 | 3 s at v0.6, about 1.5 s later |
| Concurrent voice sessions | 10 first, then 50 |

Always report the number of cases with the percentage.

---

## 8. Routine for each feature

1. Create a GitHub issue with the problem and acceptance criteria.
2. Learn the concept: what, why, when, how, alternatives and trade-offs.
3. Choose a design. Write an LLD for a complex feature, and an ADR for a decision that is hard to reverse.
4. Create a branch, for example `feat/llm-provider`.
5. Write the code and tests in small steps, including failure cases.
6. Run the tests, Ruff, mypy and the relevant evals.
7. Read your own diff and make one commit per logical change.
8. Open a pull request, get it reviewed, pass CI, and merge.
9. Update the documents that changed.
10. Answer the version's **Explain** questions aloud, without notes.

Commit prefixes: `feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `perf:`, `ci:`, `chore:`. Small fixes do not need every step.

---

## 9. Skill checklist

Tick a box only when you have done it without copying.

| Skill | Explain | Build | Debug |
|---|:---:|:---:|:---:|
| Requirements and design | [ ] | [ ] | [ ] |
| Python and clean code | [ ] | [ ] | [ ] |
| Git and code review | [ ] | [ ] | [ ] |
| Testing | [ ] | [ ] | [ ] |
| LLM integration and prompting | [ ] | [ ] | [ ] |
| Evaluation | [ ] | [ ] | [ ] |
| Backend and API contracts | [ ] | [ ] | [ ] |
| Databases and transactions | [ ] | [ ] | [ ] |
| Agents and tool calling | [ ] | [ ] | [ ] |
| RAG and retrieval | [ ] | [ ] | [ ] |
| Real-time voice and concurrency | [ ] | [ ] | [ ] |
| Frontend | [ ] | [ ] | [ ] |
| Security and privacy | [ ] | [ ] | [ ] |
| Observability and reliability | [ ] | [ ] | [ ] |
| Performance and scaling | [ ] | [ ] | [ ] |
| Deployment and releases | [ ] | [ ] | [ ] |

One project will not make you a master of all of these, but it gives you real practice in each.

---

## 10. Start here

1. Fill in **Your answers** in section 1.
2. Install Git, Python 3.12, uv and VS Code.
3. Work in this folder (`OneDrive\Desktop\Voice chat application`). If OneDrive locks files or Git shows strange changes, pause syncing while you work.
4. Run `git init -b main` here, and commit: `chore: initialize voicecare repository`.
5. Draft the problem statement in `docs/requirements.md`:
   - What problem does the clinic have today?
   - Who has this problem, and how do they handle it now?
   - What does it cost them in time, money or missed patients?
   - How will you know that VoiceCare solved it?
6. Share the draft for review before writing any requirements.

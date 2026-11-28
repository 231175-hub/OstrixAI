# OstrixAI

**Learning beyond connectivity.**

OstrixAI is an offline-first academic journal, AI tutor and study planner designed for secondary-school students in rural Peru.

Students can record class notes, organize questions, practice without internet, receive pedagogical feedback and reinforce their knowledge through spaced repetition.

The project combines on-device and cloud artificial intelligence through Firebase AI Logic, adapting to connectivity conditions, device capabilities and student privacy preferences.

Developed in Peru for the Web/Chrome track of **#BuildHybridAI 2026**.

## Live project

- [Live application](https://ostrixai.web.app/)
- [Official Devpost submission](https://devpost.com/software/ostrixai)
- [Demonstration video](https://youtu.be/Y6dT9E6-Hbw)
- [MIT License](LICENSE)

## Core features

- Offline-first Progressive Web App.
- Hybrid inference through Firebase AI Logic.
- Gemini Nano on-device AI.
- Authorized Gemini Cloud inference.
- Essential Offline Mode without generative AI.
- Four pedagogical tutor modes: Explain, Guide, Practice and Explore.
- Academic journal with notes, questions, Eureka discoveries and reviews.
- AI-enriched academic notes.
- Curriculum-grounded retrieval (RAG).
- Deterministic verification for selected mathematical tasks.
- Interactive academic assessments and pedagogical feedback.
- Deterministic SM-2 spaced repetition.
- Academic progress tracking and learning recommendations.
- Encrypted local storage using AES-GCM-256.
- Firebase Authentication and Google account linking.
- Authorized academic data synchronization through Flask and MySQL.
- Spanish, English and experimental Quechua language support.

## Gemini Nano 4 and hybrid inference

Firebase AI Logic is the central component of OstrixAI's artificial intelligence architecture.

The application implements three inference strategies:

| Strategy | Purpose |
|---|---|
| ONLY_ON_DEVICE | Local inference for offline or privacy-restricted requests. |
| PREFER_ON_DEVICE | Prioritizes local inference, with cloud fallback subject to connectivity and explicit authorization. |
| ONLY_IN_CLOUD | Cloud inference for selected complex tasks when explicitly authorized. |

The application identifies and displays the actual inference source as ON_DEVICE or IN_CLOUD. Non-generative educational assistance is identified separately as Essential Offline Mode.

### Technical validation — November 28, 2026

The local AI environment was inspected using desktop Google Chrome on Windows.

| Component | Observed configuration |
|---|---|
| Chrome version | 158.0.8127.37 |
| Gemma 4 component | 2026.11.3.1140 |
| Model installation status | Ready — 100% |
| Gemma 4 for Built-in AI | Enabled |
| prompt_api_gemma4 requested | Yes |
| prompt_api_gemma4 availability | Available |
| Model installation errors | None |
| Firebase AI Logic local inference | ON_DEVICE demonstrated |
| Firebase AI Logic cloud inference | IN_CLOUD demonstrated |

Chrome diagnostics establish that the Gemma 4 component is installed, explicitly enabled and available through the corresponding Prompt API use case.

OstrixAI has successfully demonstrated on-device inference through Firebase AI Logic in this configured environment. Individual inference responses do not expose the exact underlying model version.

Local inference requires compatible hardware, desktop Chrome, the appropriate built-in AI configuration and a previously downloaded model.

When generative AI is unavailable, Essential Offline Mode provides selected non-generative learning capabilities.

[Firebase AI Logic hybrid inference documentation](https://firebase.google.com/docs/ai-logic/hybrid/web/get-started) · [Chrome built-in AI documentation](https://developer.chrome.com/docs/ai/built-in)

## Try one lesson

1. Open the [live application](https://ostrixai.web.app/).
2. Create a local student account and choose English or Spanish. The account unlocks an encrypted notebook on the device.
3. Load a labelled sample or create a class and save notes, questions and Eureka discoveries.
4. Open Ostrix Tutor and select Explain, Guide, Practice or Explore.
5. Authorize academic context when appropriate.
6. Save useful tutor responses to the academic journal.
7. Answer a curriculum exercise or generated quiz and review the pedagogical feedback.
8. Explore academic progress and SM-2 spaced repetition.
9. Sign out before handing the computer to another student.

A provisional draft can be recovered after an interrupted edit. Assessment answers and review dates persist across restarts.

School synchronization requires consent and an individual Firebase identity. Students can link a Google account through the application settings.

## Testing local and cloud AI

### On-device inference

1. Open OstrixAI using compatible desktop Chrome.
2. Navigate to Settings.
3. Check Gemini Nano availability.
4. Prepare the local model if required.
5. Open Ostrix Tutor and select Explain.
6. Ask a simple educational question.
7. Inspect the ON_DEVICE label when local generation is used.

### Cloud inference

1. Enable authorized Gemini Cloud processing in Settings.
2. Open Ostrix Tutor and select Explore.
3. Request a scientific explanation or experimental design.
4. Inspect the IN_CLOUD label when cloud inference is used.

### Offline functionality

1. Open the application online at least once.
2. Prepare the local AI model if supported.
3. Disconnect from the internet.
4. Reopen the application.
5. Access previously stored academic notes, conversations and supported offline learning tools.

### Account linking and synchronization

1. Restore internet connectivity.
2. Open Settings.
3. Link an individual Google account.
4. Authorize academic data synchronization.
5. Select Sync now and verify the synchronization status.

No shared credentials are required. Evaluators can create their own disposable local student account.

## Multilingual accessibility

Spanish and English interface text is available. Sample curriculum, practice text and some controls are in Spanish.

Quechua Chanka glossary entries work offline. Spanish-to-Quechua machine translations require authorization and linguistic review.

Further validation with native Quechua speakers is necessary to improve linguistic accuracy and cultural relevance.

## Architecture

| Layer | Responsibility |
|---|---|
| Angular 20, TypeScript, PrimeNG and PWA | Academic journal, tutor, study views, assessments and progress tracking. Service workers cache the production shell and local assets after the first visit. |
| IndexedDB and Web Crypto | Per-account salts, PBKDF2-SHA256 and AES-GCM protect notebook records. Authenticated data binds records to their account, category and ID. |
| Firebase AI Logic | Consent-aware hybrid inference using ONLY_ON_DEVICE, PREFER_ON_DEVICE and ONLY_IN_CLOUD. The service checks inferenceSource. Deterministic content carries its own label. |
| RAG and deterministic algorithms | Curriculum-grounded educational context, selected mathematical verification and SM-2 spaced repetition. |
| Firebase Authentication and Google account linking | Individual identity and authenticated access to supported online services. |
| Flask and Firebase App Check | Versioned routes verify identity and attestation, validate payloads and bound batch sizes. Production API calls use the same origin as the PWA. |
| MySQL | Owner-scoped writes, transactions, stable event IDs and revision checks protect concurrent updates and retries. |
| Firebase Hosting and Railway | Deployment of the web application and backend infrastructure. |

A tab can recover its active local session on reload. A fresh browser session requires the password.

[Architecture](docs/ARQUITECTURA.md) · [Configuration and deployment](docs/CONFIGURATION.md)

## Run locally

The development and audit environment used Node.js 24 and desktop Chrome 158 on Windows.

From the repository root:

~~~sh
cd frontend/ostrixai-web
npm ci
npm run build
python -m http.server 4200 --bind 127.0.0.1 --directory dist/ostrixai-web/browser
~~~

Open http://127.0.0.1:4200, select English and create a disposable local account.

Open the production build online once before testing offline.

For development:

~~~sh
npm start
~~~

The default production build runs the offline journal with placeholder configuration.

For a generative evaluation, configure a dedicated Firebase demo project and reCAPTCHA Enterprise, then run:

~~~sh
npm run build -- --configuration production,demo
~~~

Prepare the local model on compatible desktop Chrome and verify its availability before testing on-device inference.

[Deployment guide](docs/CONFIGURATION.md) · [Firebase hybrid setup](https://firebase.google.com/docs/ai-logic/hybrid/web/get-started)

## Backend and database

For the optional school API, configure the backend environment and MySQL passwords.

From the repository root:

~~~sh
docker compose --env-file backend/.env -f compose.local.yaml up -d
~~~

The Flask entry point is:

`backend/wsgi.py`

For hosted evaluation, serve the PWA over HTTPS, proxy `/api/v1` to Flask and authorize the evaluation origin in Firebase.

Existing databases with migrations 001 and 002 require migration 003 before this API is deployed.

## Verify the build

From `frontend/ostrixai-web`, with desktop Chrome installed:

~~~sh
npm run build
npm test -- --watch=false --browsers=ChromeHeadless
npm run test:browser
node scripts/test-input-focus.mjs
npm audit --omit=dev
~~~

From `backend`, install `requirements.txt` in a virtual environment and run:

~~~sh
python -m unittest discover -s tests -v
~~~

Set `OSTRIX_TEST_MYSQL=1` with a local mysqld executable in PATH to include temporary database integration tests.

Browser and database tests use synthetic records.

## Current limitations

OstrixAI is a functional educational prototype.

- Local generative AI requires compatible hardware and browser support.
- AI-generated explanations may contain inaccuracies and should be verified.
- Local inference performance varies according to device resources and task complexity.
- Quechua support requires further linguistic validation.
- Educational outcomes have not yet been established through formal studies with rural students.

These limitations guide the future development of the platform.

## Project history

- November 16, 2026: Project development started.
- November 16–28, 2026: Development, hybrid AI integration, experimentation, testing, deployment and documentation.
- November 28, 2026: Official submission to #BuildHybridAI 2026.
- November 28, 2026: Additional Gemma 4 browser configuration and availability validation.

OstrixAI was developed as an individual project during the hackathon submission period.

## Future development

- Improve local inference accuracy and performance.
- Expand verified educational resources.
- Improve Quechua language accessibility.
- Optimize compatibility with lower-resource devices.
- Conduct pilot studies with rural students and teachers.
- Evaluate educational outcomes.
- Strengthen accessibility, privacy and security.

## License

OstrixAI is released under the [MIT License](LICENSE).

## Documentation

- [Spanish README](README_ES.md)
- [System architecture](docs/ARQUITECTURA.md)
- [Configuration and deployment](docs/CONFIGURATION.md)

---

**OstrixAI — Learning beyond connectivity.**

Developed in Peru for #BuildHybridAI 2026.

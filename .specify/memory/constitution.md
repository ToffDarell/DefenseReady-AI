<!--
Sync Impact Report
- Version change: unratified template -> 1.0.0 (initial ratification from DefenseReady Full System Design & Development Plan)
- Modified principles:
  - [PRINCIPLE_1_NAME] -> I. Client-Side Media & Low-Cost Serverless Architecture
  - [PRINCIPLE_2_NAME] -> II. Manuscript-Grounded, Structured AI Orchestration
  - [PRINCIPLE_3_NAME] -> III. Fair, Transparent & Evidence-Based Evaluation (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] -> IV. Strict Research Privacy & Data Security (NON-NEGOTIABLE)
  - [PRINCIPLE_5_NAME] -> V. Transactional Billing, Idempotency & Cost Guardrails
  - Added: VI. Milestone-Driven Validation & Measurable Quality Gates
- Added sections:
  - Technology Stack & UI Standards
  - Development Workflow & Quality Gates
- Removed sections: None
- Follow-up TODOs: None (all template placeholders resolved)
-->

# DefenseReady AI Constitution

## Core Principles

### I. Client-Side Media & Low-Cost Serverless Architecture
DefenseReady AI MUST operate as a single-language TypeScript monorepo (`pnpm` workspaces) with serverless API hosting and client-side media processing.
- 3D avatar rendering (Three.js + Talking Avatar), text-to-speech (Kokoro TTS / HeadTTS), speech-to-text (Web Speech API), and manuscript text extraction (PDF.js / Mammoth.js) MUST run on the student's device; MVP and V1.0 MUST NOT require a dedicated GPU server or a separate Python backend.
- Heavy document parsing MUST NOT execute inside Cloudflare Workers; long-running analysis MUST use bounded processing batches and resumable job state.
- Turn-based defense sessions MUST use standard HTTP REST endpoints initially; WebSockets MUST NOT be introduced for V1 turn-based simulations.
- The Virtual Defense Room MUST provide a lightweight mode (static panelist portraits + audio) for low-end devices and MUST always support typed answers as a fallback when browser `SpeechRecognition` is unavailable.
- *Rationale*: Keeps prototype cost at ₱0 and preserves micro-SaaS margins for college students in the Philippines.

### II. Manuscript-Grounded, Structured AI Orchestration
AI interactions MUST be implemented as controlled, specialized workflows rather than an unrestricted chatbot.
- All AI provider requests (Gemini Flash-series) MUST be executed exclusively from the Cloudflare Workers backend using private server-side secrets; API keys MUST NEVER be exposed in the frontend bundle.
- Every AI turn MUST return structured JSON validated by Zod schemas (shared via `packages/shared`); malformed responses MUST be rejected and handled gracefully.
- Each uploaded manuscript MUST be analyzed once into a structured research profile and chapter-tagged chunks reused across sessions. MVP MUST start with chapter-based and keyword context retrieval before adding `pgvector` semantic RAG.
- Questions and answer evaluations MUST be grounded in manuscript evidence (`source_chunk_ids`) whenever applicable, and combining evaluation plus follow-up question generation into a single AI turn MUST be preferred to control token cost.
- Manuscript text MUST be treated as untrusted user data in all prompts to mitigate prompt injection.
- *Rationale*: Ensures academic rigor, reduces hallucinations, and keeps per-session AI costs predictable.

### III. Fair, Transparent & Evidence-Based Evaluation (NON-NEGOTIABLE)
Assessment scoring MUST be consistent, explainable, and strictly focused on answer content.
- Evaluations MUST apply the five-criterion weighted rubric: Accuracy (30%), Relevance (25%), Depth (20%), Clarity (15%), and Evidence (10%).
- The system MUST NEVER grade, score, or penalize students based on facial appearance, accent, eye contact, or inferred emotions.
- Optional student webcam previews MUST remain strictly local to the browser and MUST NEVER be transmitted to the AI provider or stored on servers.
- When a manuscript lacks sufficient evidence to verify a student's claim, the evaluator MUST mark it as unverifiable rather than automatically marking it incorrect.
- The UI MUST clearly disclose that panelists are fictional AI-generated characters and that readiness scores are practice assessments, not official academic grades or pass predictions.
- *Rationale*: Upholds ethical AI standards and student trust in academic preparation.

### IV. Strict Research Privacy & Data Security (NON-NEGOTIABLE)
Unpublished student theses and capstone manuscripts MUST be treated as confidential intellectual property.
- Supabase Row Level Security (RLS) MUST be enabled on all user-owned tables and related child records (`research_projects`, `manuscripts`, `manuscript_chunks`, `manuscript_analyses`, `defense_sessions`, `questions`, `answers`, `evaluations`, `session_reports`, `credit_transactions`, `payments`, `usage_logs`), paired with independent JWT and ownership verification in the Hono API.
- Manuscripts MUST be stored in private Supabase Storage buckets accessed only via short-lived signed URLs, with strict file type (PDF/DOCX), 10 MB size, and content validation.
- Students MUST have full self-service deletion for manuscripts (cascading to derived chunks and analyses) and accounts (removing personal data and stored files).
- Raw student audio recordings MUST NOT be permanently stored by default; microphone state MUST require explicit permission and remain visibly indicated.
- Administrators MUST NOT have automatic unrestricted access to confidential student manuscripts; all administrative actions MUST be role-gated and recorded in `audit_logs`.
- Development on free-tier AI APIs MUST use only synthetic or sanitized manuscripts; public production launch MUST use a privacy-appropriate paid AI tier reviewed against the Philippine Data Privacy Act of 2012.
- *Rationale*: Protects student research confidentiality and legal compliance prior to public launch.

### V. Transactional Billing, Idempotency & Cost Guardrails
Monetization and AI usage MUST be protected against abuse, race conditions, and duplicate charges.
- All AI endpoints MUST enforce per-user rate limits, request quotas, and token usage logging (`usage_logs`).
- Session credit deductions and payment credit grants MUST execute transactionally with unique idempotency/reference IDs so retried requests or repeated webhooks MUST NEVER cause duplicate charges or duplicate credit allocation.
- Payment gateway webhooks (PayMongo) MUST be verified server-side via cryptographic signature validation before mutating billing state.
- *Rationale*: Prevents runaway API costs and guarantees financial integrity for pay-per-session and package purchases.

### VI. Milestone-Driven Validation & Measurable Quality Gates
Development MUST de-risk core technical assumptions first and ship strictly prioritized increments.
- The first technical milestone MUST validate one animated 3D avatar speaking Kokoro TTS audio with lip-sync, listening via microphone (with text fallback), and completing a Gemini evaluation + follow-up loop before scaling to all 12 modules.
- Voice interaction in V1 MUST use push-to-talk or explicit start/stop answering; full-duplex interruptible voice MUST be deferred.
- If rendering three simultaneous 3D avatars degrades performance on target devices, MVP MUST fall back to one active animated avatar with static portraits for the remaining panelists.
- V2 features (research group collaboration, institutional accounts, optional photorealistic avatars, mobile app, and optional vector RAG) MUST NOT block MVP or V1.0 delivery.
- *Rationale*: Keeps the 6–8 week solo-developer schedule (4-week MVP target) achievable without over-engineering.

## Technology Stack & UI Standards

- **Monorepo Layout**: `pnpm` workspaces with `apps/web` (frontend), `apps/api` (Cloudflare Workers + Hono REST API), `packages/shared` (TypeScript types, Zod schemas, shared constants), `supabase/` (migrations, seed, config), and `tests/` (unit, integration, e2e).
- **Frontend Stack**: React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, Zustand (defense session state machine), TanStack Query (server state), Lucide React, Recharts, jsPDF.
- **Client-Side Media & Parsing**: Three.js, Talking Avatar (GLB models with facial morph targets), Kokoro TTS / HeadTTS (WebGPU/WASM), Web Speech API, Web Audio API, PDF.js, Mammoth.js.
- **Backend & Data Stack**: Cloudflare Workers, Hono, Supabase PostgreSQL (UUID primary keys, FK relations, RLS), Supabase Auth (email + Google), Supabase Storage (private buckets), Gemini Flash-series API, Zod, PayMongo (later integration).
- **Testing & Deployment**: Vitest (unit/integration), Playwright (E2E), Cloudflare Pages + Workers, GitHub.
- **UI Design System**: Professional academic aesthetic using Manrope (headings) and Inter (body), 60/30/10 color balance with Indigo primary (`#6366F1`), dark background (`#101115`), surface (`#1C1E26`), primary text (`#F4F4F5`), secondary text (`#A1A1AA`), 8–12px border radius, light and dark mode support, keyboard navigation, live captions, and `prefers-reduced-motion` support.

## Development Workflow & Quality Gates

- **Spec-Driven Workflow**: Every feature MUST progress through Spec Kit stages (`/speckit-specify` → optional `/speckit-clarify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`) before production code is merged.
- **Shared Contracts First**: API request/response payloads, AI JSON outputs, and rubric schemas MUST be defined in `packages/shared` with Zod before implementing endpoints or UI consumers.
- **Release Acceptance Criteria**:
  - Manuscript processing: >= 95% success rate on supported text-based PDF/DOCX test documents.
  - Question relevance: >= 90% judged relevant by human reviewers, grounded in manuscript evidence when applicable.
  - Voice & avatar: Smooth playback on supported devices, with functional typed-answer and lightweight-portrait fallbacks.
  - Session reliability: Graceful recovery from interrupted requests without losing submitted answers.
  - Security & billing: Zero unauthorized cross-user access in RLS tests; zero duplicate credit allocations on replayed webhooks.
  - Cost efficiency: Measured per-session AI cost verified within business margin before public launch.

## Governance

- This constitution supersedes all ad-hoc implementation choices, defaults, and convenience shortcuts across the DefenseReady AI repository.
- Every feature specification, implementation plan, and pull request MUST include a compliance check against Core Principles I–VI. Any intentional exception or added architectural complexity MUST be explicitly justified in writing within the feature's `plan.md`.
- Amendments require updating `.specify/memory/constitution.md`, recording the Sync Impact Report, and incrementing the semantic version:
  - **MAJOR**: Backward-incompatible governance changes, principle removals, or core constraint redefinitions.
  - **MINOR**: New principles, new mandatory sections, or materially expanded technical/security guidance.
  - **PATCH**: Clarifications, typo fixes, or non-semantic wording refinements.

**Version**: 1.0.0 | **Ratified**: 2026-12-07 | **Last Amended**: 2026-12-07

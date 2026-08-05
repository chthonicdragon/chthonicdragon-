# EsotericaOS

**Public product and engineering case study**

EsotericaOS is a production web platform for organizing personal practice, observations, knowledge, recurring workflows, and AI-assisted reflection in one connected environment.

**Live product:** https://esoterica-os.ru

The production repository is private because it contains commercial code, infrastructure configuration, internal product logic, and operational details. This repository documents the product, architecture, development process, and selected engineering decisions without exposing the source code.

## Project at a glance

- developed and operated independently over 4–5 months;
- more than 40 application routes;
- GitHub history exceeding 220 pull requests;
- production frontend, backend, database, AI, and infrastructure layers;
- automated test suite exceeding 2,400 tests in recent project runs;
- public product, authenticated application, subscription features, community tools, and marketplace workflows.

These figures describe the repository and product as a whole. The project is built through an AI-assisted development process with human product direction, review, testing, and release decisions.

## Product loop

**observe → record → connect → revisit outcomes → identify patterns → build personal knowledge**

The platform combines:

- journal entries, dreams, observations, and reflections;
- ritual planning, practice history, and outcome tracking;
- goals, tasks, reminders, and linked workflows;
- divination and daily oracle experiences;
- personal knowledge graphs and structured relations;
- AI-assisted guidance, retrieval, and tool workflows;
- astrology, numerology, lunar timing, and symbolic systems;
- community, covens, mentorship, and marketplace features;
- subscription, usage-limit, and payment infrastructure;
- public educational, reference, and SEO-oriented pages.

## My role

I created the product concept and continue to develop and operate the platform independently.

My responsibilities include:

- product strategy and feature prioritization;
- user-flow, UX, and interface decisions;
- decomposition of complex features into implementation tasks;
- AI-assisted development with Claude, ChatGPT, Gemini, Codex, and other tools;
- code review, behavioral testing, and regression analysis;
- prompt, context, memory, RAG, and tool-workflow design;
- documentation, audits, and roadmap development;
- deployment, VPS administration, database migrations, and production maintenance;
- positioning, content, and early growth experiments.

## Technical stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- TanStack Query
- Framer Motion
- Three.js / React Three Fiber

### Backend and data

- Express
- Supabase
- PostgreSQL
- REST APIs
- self-hosted services
- database migrations and row-level security

### AI layer

- multiple LLM providers and model policies;
- retrieval-augmented generation;
- personal memory and structured context;
- tool calling and agent workflows;
- task routing, quotas, and Free/PRO policies;
- privacy filtering and server-side enforcement;
- prompt and output-quality testing.

### Infrastructure

- GitHub pull-request workflow;
- Linux VPS administration;
- Docker and systemd services;
- Vercel deployment;
- PWA and push-notification infrastructure;
- environment, secret, and production configuration management.

## Selected systems

### Umbra

Umbra is an AI guide and product orchestrator rather than a simple chat interface.

Its architecture includes:

- RAG over a structured knowledge base;
- recent-conversation context and personal memory;
- tool calling for goals, tasks, reminders, rituals, journal records, and knowledge operations;
- several autonomy levels with confirmation and PRO gating;
- persisted checkpoints for interrupted agent runs;
- server-side usage, privacy, and permission checks;
- safeguards against malformed tool directives and prompt-example leakage.

### Personal knowledge graph

User records can become entities, typed relations, and evidence-backed connections. The platform includes an established knowledge graph and an evolving Core-based graph architecture.

### Outcome and efficacy tracking

Practice records can be reviewed later and compared with contextual factors such as lunar phase, ritual type, planetary hour, mood, streaks, and repeated activity. Recommendations require stronger evidence thresholds than raw correlation displays.

### 3D and interactive experiences

The product includes 3D altars, spatial library experiences, animated AI presence, and interactive symbolic visualizations. Mobile performance work covers device-aware rendering, model caching, GPU cleanup, fallback modes, and WebGL recovery.

### Public product and discovery layer

EsotericaOS also includes public tools and content pages, per-entity URLs, sitemap generation, server-injected crawlable content, structured data, RSS, IndexNow support, and guest access to selected product experiences.

## Development workflow

A typical feature cycle is:

1. identify the user problem and expected result;
2. inspect the existing architecture and constraints;
3. split the work into product and technical tasks;
4. provide an AI coding agent with repository context and acceptance criteria;
5. review the implementation and architecture;
6. run type checks, automated tests, builds, and targeted browser QA;
7. iterate on UX, reliability, safety, and maintainability;
8. merge through a documented pull request and observe the result in production.

AI is used as a development multiplier. Product direction, verification, trade-offs, and release responsibility remain human-led.

## Selected engineering decisions

- structured tool workflows instead of relying only on free-form model replies;
- server-authoritative quotas and PRO checks for AI operations;
- privacy boundaries around personal context and external providers;
- graceful degradation when production migrations lag behind application code;
- separate public showcase from private commercial source;
- mobile-specific performance budgets for heavy 3D scenes;
- evidence thresholds for user-facing recommendations;
- reusable feature modules instead of continuously growing monolithic pages.

## Repository status

This repository is documentation-only. Screenshots, architecture diagrams, and short product demonstrations will be added as the public case study evolves.

The production source remains private. Architecture, development workflow, technical decisions, and selected implementation details can be discussed during an interview or technical review.

## Creator

**Daniil G.**  
AI Product Builder focused on AI-assisted development, LLM workflows, product operations, rapid prototyping, and production delivery.

https://github.com/chthonicdragon

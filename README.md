# EsotericaOS

**Public product showcase**

EsotericaOS is a production web platform for organizing personal practice, observations, knowledge, recurring workflows, and AI-assisted reflection in one connected environment.

The main application repository is private because it contains commercial code, internal product logic, deployment configuration, and operational details. This repository presents the product, architecture, development approach, and selected technical decisions without exposing the source code.

## Live product

https://esoterica-os.ru

## Product overview

EsotericaOS is built as an operating system for a long-term personal practice.

The core product loop is:

**observe → record → connect → revisit outcomes → identify patterns → build personal knowledge**

The application includes more than 40 routes and combines:

- journal entries, dreams, and reflections;
- ritual planning, completion, and outcome tracking;
- divination and daily oracle workflows;
- personal knowledge graphs;
- AI-assisted guidance and interpretation;
- astrology, numerology, timing, and symbolic systems;
- community, covens, mentorship, and marketplace features;
- subscription and usage-limit infrastructure;
- public educational and reference pages.

## My role

I created the product concept and continue to develop and operate the platform independently.

My responsibilities include:

- product strategy and feature prioritization;
- user-flow and interface design;
- decomposition of complex features into implementation tasks;
- AI-assisted development with Claude, ChatGPT, Gemini, Codex, and other tools;
- review and testing of generated code;
- prompt, context, memory, and tool workflow design;
- documentation and roadmap development;
- deployment, VPS administration, and production maintenance;
- content, positioning, and early growth experiments.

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
- self-hosted infrastructure

### AI layer

- multiple LLM providers and model policies;
- AI usage limits and task routing;
- context assembly with privacy filtering;
- personal memory and knowledge retrieval;
- structured AI tools and guided workflows;
- prompt and behavior testing.

### Infrastructure

- GitHub-based workflow;
- Linux VPS administration;
- systemd services;
- Vercel deployment;
- PWA support;
- environment and secret management.

## Selected product systems

### Umbra and AI Mentor

The platform uses two distinct AI surfaces:

- **Umbra** acts as a guide and orchestrator across product tools;
- **AI Mentor** supports deeper conversational analysis.

The AI layer can use structured personal context, memory, usage policies, and tool-specific workflows.

### Personal knowledge graph

User records can become entities, typed relations, and evidence-backed connections. The product includes a legacy knowledge graph and an evolving Core-based graph system called Arachna.

### Outcome tracking

Ritual sessions can be revisited and assessed later. The product can compare outcomes with contextual factors such as lunar phase, ritual type, planetary hour, mood, and repeated practice.

### System time

Records can be enriched with contextual timing data, including lunar phase, planetary hour, seasonal cycle, and timezone.

### Progressive product discovery

The application uses progression and guided onboarding to introduce complex modules gradually instead of exposing the full system at once.

## AI-assisted development workflow

My development process is not based on accepting generated code without review.

A typical cycle is:

1. define the user problem and expected outcome;
2. break the feature into product and technical tasks;
3. provide project context and constraints to an AI coding agent;
4. review the implementation and architecture;
5. test behavior and edge cases;
6. iterate on UX, reliability, and maintainability;
7. deploy and observe the result in production.

I use AI as a development multiplier while retaining responsibility for product decisions, verification, and release quality.

## Repository status

This is a documentation-only showcase.

The production source code remains private. I can discuss the architecture, development workflow, product decisions, and selected implementation details during an interview or technical review.

## About the creator

**Daniil Gorozhankin**

AI Product Builder focused on AI-assisted development, rapid prototyping, product operations, LLM workflows, and production delivery.

GitHub: https://github.com/chthonicdragon

# OctoAcme Project Management Docs README

Welcome — this README is the entry point for OctoAcme's project management process documentation. It summarizes our approach and links to the process documents used by teams to plan, execute, and improve work.

OctoAcme runs projects through a clear, iterative lifecycle focused on delivering measurable outcomes: Initiation (one‑pager and stakeholder alignment), Planning (kickoff, prioritized backlog, estimates), Execution & Tracking (short, testable increments and visible boards), Release & Deployment (pre‑release checks, staging smoke tests, automated pipelines where possible), and Retrospective & Continuous Improvement (capture learnings and convert them into action items). The approach emphasizes customer value, data‑informed decisions, and psychological safety so teams can iterate quickly and learn from outcomes.

Workflows emphasize small, reviewable changes and visible tracking. Teams use a project board with columns like Backlog → Ready → In Progress → In Review → QA → Done. Backlog items include clear acceptance criteria and estimates; pull requests are intentionally small, linked to issues, and gated by CI (tests, linting, security scans) with at least one approval. Blockers and risks are tracked in a risk register and escalated through a documented path when needed.

Roles, cadence, and quality practices are explicit and coordinated. Product Managers define outcomes and success metrics; Project Managers coordinate delivery, risks, and stakeholder communication; Developers implement and test; QA validates acceptance criteria. Communication cadence includes daily standups (or twice weekly as agreed), weekly delivery syncs and PM+PdM alignment, and monthly stakeholder updates. Quality is enforced via unit/integration tests, security scans in CI, end‑to‑end smoke checks for critical flows, a deployment checklist with rollback steps, and retrospectives that convert learnings into tracked action items.

## Quick Links (Docs Index)
- Project Management Overview: ./octoacme-project-management-overview.md  
- Project Initiation Guide: ./octoacme-project-initiation.md  
- Project Planning: ./octoacme-project-planning.md  
- Execution & Tracking: ./octoacme-execution-and-tracking.md  
- Risk Management & Communication: ./octoacme-risks-and-communication.md  
- Release & Deployment Guide: ./octoacme-release-and-deployment.md  
- Retrospective & Continuous Improvement: ./octoacme-retrospective-and-continuous-improvement.md  
- Roles and Personas: ./octoacme-roles-and-personas.md

## How to use these docs
- Keep the Project One-pager / Charter updated in the project repo.
- Use the project README as the single source of truth for status and release notes.
- Add process-specific or confidential notes to `.copilot/` if you want Copilot Spaces to use them as context.

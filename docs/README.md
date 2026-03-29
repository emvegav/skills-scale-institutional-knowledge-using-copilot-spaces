# OctoAcme Project Management Docs

Welcome to the OctoAcme Project Management documentation hub! Here you'll find all the guides, templates, and best practices for running projects at OctoAcme.

## OctoAcme Project Management: Process Overview

OctoAcme's project management approach is grounded in five core principles: customer-first mindset (prioritizing customer value and usability), iterative delivery (delivering small, testable increments), clear ownership (with dedicated Project Managers and Product Leads), data-informed decision-making (measuring impact and iterating based on evidence), and psychological safety (encouraging feedback and learning). These principles guide all cross-functional projects that deliver product features, services, or integrations at OctoAcme. The organization follows a structured five-phase lifecycle: Initiation (problem statement, stakeholder identification, and high-level timeline), Planning (scope definition, resource allocation, and milestone setting), Execution (building, testing, and iterating), Release (deployment, verification, and communication), and Close & Retrospective (capturing learnings and identifying next steps).

## Key Roles and Responsibilities

OctoAcme organizes project work around clearly defined personas. **Project Managers (PMs)** coordinate delivery activities, manage schedules, risks, and communications to enable teams to deliver on commitments efficiently. They maintain project plans and timelines, manage dependencies and resource constraints, facilitate key meetings, ensure consistent documentation, and coordinate cross-team communication. **Product Managers (PdMs)** define what should be built to maximize customer and business value, own the product vision, prioritize the backlog, collaborate on trade-offs, and validate solutions through research and metrics. **Developers** design, build, test, and deliver software components while collaborating with product and project leads to meet acceptance criteria and quality standards. **QA/Testing teams** validate quality and acceptance criteria. **Stakeholders** provide inputs and approvals. Each role has specific communication patterns—Project Managers engage weekly with PdMs and provide monthly stakeholder updates; Product Managers align weekly with PMs and engineering leads; Developers participate in daily standups and sprint planning; and escalations flow through defined channels based on severity.

## Communication, Risk Management, and Execution Excellence

OctoAcme establishes a communication cadence that keeps teams aligned: weekly syncs between PM and PdM, twice-weekly standups for delivery teams, monthly stakeholder updates, and ad-hoc escalations as needed. Risk management is formalized through a risk register tracking ID, description, impact/likelihood levels, owner, mitigation plan, and status—identified during planning and continuously monitored at weekly syncs. Stakeholder communication uses a single source of truth (project README or release documentation) with regular updates (weekly or milestone-based) and standardized templates for status and incident reporting. The organization maintains clear escalation paths: Team-level → PM → Product Lead → Sponsor, with separate protocols for security incidents.

## Quality Assurance and Execution Workflows

Execution excellence at OctoAcme is achieved through structured workflows and rigorous quality practices. Teams use GitHub Projects with standard columns (Backlog, Ready, In Progress, In Review, QA, Done) and follow a pull request workflow emphasizing small PRs (≤400 lines), inclusion of issue links and acceptance criteria in descriptions, automated testing in CI, and at least one approval before merging. Quality assurance spans unit tests for new logic, integration tests where applicable, end-to-end smoke tests for critical flows before release, security scanning in CI, and manual QA for feature acceptance. Teams track velocity and burndown metrics, monitor success metrics from the Project One-pager, and use dashboards for key signals (errors, latency, usage). Blocker escalation follows three levels: Level 1 (daily standup triage), Level 2 (PM escalation to Product Lead and dependent teams), and Level 3 (sponsor-level escalation for business-impacting issues).

## Process Documents

Direct links to all process documentation:

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](octoacme-roles-and-personas.md)

Use this documentation as the single source of truth for running projects and improving our ways of working!
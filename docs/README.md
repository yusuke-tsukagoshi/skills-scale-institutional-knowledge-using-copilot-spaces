# OctoAcme Project Management Docs

Welcome! This README is your gateway to OctoAcme's structured project management processes.

## Project Management Process Overview

OctoAcme follows a **customer-first, iterative, data-driven approach** to project delivery. We emphasize clear ownership, measurable outcomes, psychological safety, and continuous improvement.

### Core Principles
- **Customer-first:** Prioritize customer value and usability
- **Iterative delivery:** Deliver small, testable increments frequently
- **Clear ownership:** Each project has a named Project Manager and Product Lead
- **Data-informed decisions:** Measure impact and iterate based on evidence
- **Psychological safety:** Encourage feedback, learning, and candid retrospectives

### Project Lifecycle
Projects follow a structured five-phase lifecycle:

1. **Initiation** – Validate business need, align stakeholders, define success metrics
2. **Planning** – Break work into shippable increments, identify risks and dependencies
3. **Execution & Tracking** – Build, test, iterate with daily standups and regular demos
4. **Release & Deployment** – Deploy to production with rollback plans and observability
5. **Close & Retrospective** – Capture learnings and convert them into action items

### Key Practices
- **Team Rhythm:** Daily standups, weekly syncs, demos at sprint end, monthly stakeholder updates
- **Checklist Culture:** Standardized workflows and artifacts at each lifecycle stage
- **Risk Management:** Maintain risk registers, escalate blockers through clear paths
- **Quality Standards:** Unit tests, integration tests, smoke tests, security scanning, manual QA when needed
- **Continuous Improvement:** Regular retrospectives drive measurable enhancements

### Core Roles
- **Project Manager (PM):** Coordinates delivery, schedules, risks, and communications
- **Product Manager (PdM):** Defines outcomes, prioritizes backlog, and measures success
- **Developers:** Implement features, collaborate on design and testability
- **QA/Testing:** Validate quality and acceptance criteria
- **Stakeholders:** Provide inputs, approvals, and feedback

### Key Artifacts
- Project Charter / One-pager (Problem, Goal, Success Metrics)
- Roadmap and Release Plan
- Sprint/Iteration Backlog with Acceptance Criteria
- Risk Register
- Project Board (GitHub Projects)
- Retrospective notes and action items

---

## Process Documents

- **[Project Management Overview](./octoacme-project-management-overview.md)** – High-level introduction to our approach, principles, roles, and key artifacts
- **[Project Initiation Guide](./octoacme-project-initiation.md)** – Steps to validate, authorize, and kick off new projects; includes One-pager template
- **[Project Planning](./octoacme-project-planning.md)** – Break scope into backlogs, estimate work, identify dependencies, and plan releases
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** – Daily workflows, team rhythm, quality standards, and blocker escalation paths
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** – Identify and manage risks, maintain risk registers, and communicate updates to stakeholders
- **[Release & Deployment Guide](./octoacme-release-and-deployment.md)** – Deploy safely with pre-release checks, rollback playbooks, and incident response
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** – Run retrospectives and track action items for measurable improvements
- **[Roles & Personas](./octoacme-roles-and-personas.md)** – Detailed descriptions and responsibilities of Developers, Product Managers, and Project Managers

---

## Communication Cadence

| Frequency | Meeting | Participants |
|-----------|---------|--------------|
| Daily | Standup (15 min) | Delivery team |
| Twice-weekly | Standup/Delivery sync | Delivery team |
| Weekly | PM + PdM sync | Project Manager, Product Manager |
| Weekly | Risk & blocker review | Project leadership |
| Monthly | Stakeholder update | PM, PdM, Stakeholders |
| Sprint end | Demo & Review | Full team + stakeholders |
| Post-sprint | Retrospective | Delivery team |

---

## Quick Start for New Team Members

1. **Start here:** Read the [Project Management Overview](./octoacme-project-management-overview.md)
2. **Know your role:** Review [Roles & Personas](./octoacme-roles-and-personas.md)
3. **Phase-specific guidance:** Use the relevant process doc for your current project phase
4. **Suggest improvements:** Use the [process doc update template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) to propose enhancements

---

## Key Definitions

**Definition of Done (DoD):** Standardized criteria for all work items before marking complete (e.g., code reviewed, tests written, documentation updated)

**Acceptance Criteria:** Specific, measurable conditions that a feature must meet to satisfy stakeholder requirements

**Risk Register:** Centralized tracking of identified risks with impact, likelihood, owner, and mitigation plan

**Blockers:** Impediments that prevent forward progress; escalated through team → PM → Product Lead → Sponsor

---

> 💡 **Have questions or feedback?** Open an issue to suggest improvements using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template. We continuously improve these docs based on team experience.

# OctoAcme Project Management Docs

Welcome to the OctoAcme project management process documentation. This README provides an overview of the lifecycle and links to the detailed guides in this folder.

## Project management processes summary

OctoAcme runs projects through a lightweight, iterative lifecycle that begins with initiation and ends with learning. Initiation validates the problem, measurable outcome, stakeholders, timeline, resources, and initial risks through a project one-pager and decision gate. Planning turns approved work into prioritized, estimated backlog items with acceptance criteria, a documented Definition of Done, milestones, dependencies, and a release plan. Work is delivered in small, testable increments with clear ownership and regular progress tracking.

Delivery is coordinated through a consistent team rhythm: standups focus on progress and blockers, delivery syncs show status and risks, and demos review work at sprint or milestone boundaries. The Project Manager coordinates plans, schedules, risks, meetings, documentation, and escalations; the Product Manager defines outcomes, prioritizes the backlog, and measures customer and business impact. Developers implement features and tests, participate in design and code reviews, and identify technical risks, while QA and stakeholders validate quality and support decisions.

Communication keeps plans and status visible through project boards, risk registers, weekly updates, release notes, and a single source of truth. Risks are identified, assessed, mitigated, and monitored, and blockers escalate from team-level triage to the Project Manager, Product Lead, dependent teams, or Sponsor according to impact. Security incidents follow the dedicated incident runbook and notify Security on-call.

Quality is integrated throughout execution and release. Pull requests should be small, linked to issues, include acceptance criteria, and pass automated tests, linting, and security scanning before review and merge. QA practices include unit and integration tests, smoke tests for critical flows, and manual acceptance testing when needed. Releases require verified acceptance criteria, passing CI and scans, release notes, rollback readiness, staged smoke testing, post-deployment checks, and stakeholder communication. Retrospectives after sprints, releases, incidents, or milestones convert learnings into owned, dated, measurable follow-up actions.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md) - Principles, roles, key artifacts, lifecycle, and communication cadence.
- [Project Initiation](octoacme-project-initiation.md) - One-pager, stakeholder alignment, initial risks, and the decision gate for planning.
- [Project Planning](octoacme-project-planning.md) - Backlog, estimates, Definition of Done, milestones, dependencies, and planning checklist.
- [Execution and Tracking](octoacme-execution-and-tracking.md) - Team rhythm, project-board workflow, pull requests, quality, metrics, and blocker escalation.
- [Risks and Communication](octoacme-risks-and-communication.md) - Risk lifecycle, register, stakeholder updates, and escalation paths.
- [Release and Deployment](octoacme-release-and-deployment.md) - Release readiness, deployment checks, verification, rollback, and release notes.
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) - Retrospectives and tracking actionable improvements.
- [Roles and Personas](octoacme-roles-and-personas.md) - Responsibilities and communication patterns for developers, Product Managers, and Project Managers.

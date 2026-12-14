# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers and DevOps Leads own release readiness and coordinate the delivery of approved changes to production. They combine deployment expertise with rollback, verification, and operational readiness.

### Responsibilities
- Plan and coordinate deployments and release windows
- Maintain rollback and mitigation plans
- Validate CI, security scans, smoke tests, and production readiness
- Coordinate production verification and release communications
- Improve deployment automation and operational observability

### Goals
- Deliver releases predictably and with minimal disruption
- Ensure recovery steps are prepared before deployment
- Reduce manual effort and release-related incidents

### Interactions with Existing Roles
- Work with Developers on build readiness, deployment requirements, and fixes
- Coordinate with QA/Testing on acceptance evidence and smoke-test results
- Partner with Project Managers on release schedules, risks, decisions, and stakeholder notices
- Collaborate with Product Managers on release scope and trade-offs
- Communicate with Stakeholders and support teams about timing, impact, and rollback status

### Typical Communication
- Release readiness reviews and deployment checklists
- Go/no-go updates and incident escalation
- Release notes and post-deployment verification reports

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate the delivery process, help teams remove impediments, and coach consistent, sustainable ways of working.

### Responsibilities
- Facilitate agreed ceremonies and encourage team participation
- Remove or escalate team-level blockers
- Improve workflow, capacity planning, and delivery predictability
- Help maintain clear backlog and acceptance criteria
- Track team process improvements and follow up on retrospective actions

### Goals
- Improve flow and reduce avoidable delays
- Build a psychologically safe, continuously improving team
- Make dependencies and impediments visible early

### Interactions with Existing Roles
- Work with Project Managers on dependencies, capacity, and delivery reporting
- Partner with Product Managers on backlog readiness and priority changes
- Support Developers and QA/Testing in resolving impediments and maintaining team agreements
- Engage Stakeholders when decisions or external dependencies require escalation

### Typical Communication
- Standups, planning sessions, reviews, and retrospectives
- Impediment logs and delivery-flow updates
- Retrospective action follow-up

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent customer needs in the product experience. They lead discovery, interaction design, content or visual decisions, and usability validation.

### Responsibilities
- Translate customer and stakeholder needs into usable designs
- Facilitate discovery and usability feedback
- Define interaction patterns and design quality standards
- Review implementation for design fidelity and accessibility
- Incorporate research findings into product decisions

### Goals
- Improve usability and customer value
- Keep the experience consistent across features
- Reduce rework caused by late design or accessibility issues

### Interactions with Existing Roles
- Collaborate with Product Managers on problem statements, requirements, and prioritization
- Work with Developers on feasibility, implementation details, accessibility, and design reviews
- Partner with QA/Testing on acceptance criteria, usability checks, and validation plans
- Seek input from Stakeholders and users, with Project Managers coordinating reviews and decisions

### Typical Communication
- Design reviews and usability sessions
- Prototypes and annotated specifications
- Accessibility and experience acceptance feedback

---

## Business Analysts / Domain Experts

### Role Summary
Business Analysts and Domain Experts clarify business processes and rules, translate stakeholder needs into actionable requirements, and validate that delivered behavior matches the intended domain.

### Responsibilities
- Analyze business processes and identify stakeholders and constraints
- Document business rules, scenarios, and process flows
- Refine requirements and acceptance criteria
- Validate scope and outcomes with subject-matter experts
- Help teams assess impact across business and operational processes

### Goals
- Reduce ambiguity in requirements
- Improve traceability between business needs and delivered behavior
- Identify domain risks before implementation

### Interactions with Existing Roles
- Work with Product Managers to clarify outcomes, scope, and prioritization
- Support Developers and QA/Testing with domain scenarios and detailed examples
- Partner with Project Managers on impact analysis, dependencies, decisions, and communication
- Validate assumptions and approvals with Stakeholders and Domain Experts

### Typical Communication
- Requirements and process-flow reviews
- Acceptance-criteria workshops
- Domain scenarios and stakeholder validation sessions

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that project decisions account for security, privacy, regulatory, and organizational control requirements.

### Responsibilities
- Define applicable security and compliance requirements
- Assess project risks and recommend controls
- Review designs, implementations, and evidence
- Coordinate security validation and remediation
- Advise on release or exception decisions

### Goals
- Reduce security and compliance risk
- Make control ownership and evidence clear
- Prevent late findings that delay release or increase exposure

### Interactions with Existing Roles
- Advise Developers and Release Managers on secure implementation and release controls
- Partner with QA/Testing on security testing and acceptance evidence
- Work with Project Managers to track risks, actions, approvals, and escalations
- Collaborate with Product Managers and Stakeholders on trade-offs and regulatory priorities

### Typical Communication
- Threat and risk reviews
- Security requirements and control assessments
- Go/no-go advisories and remediation updates

---

## Operations / Support Leads

### Role Summary
Operations and Support Leads represent operational readiness and the needs of customers and support teams before, during, and after release.

### Responsibilities
- Define operational readiness and support requirements
- Confirm monitoring, alerting, runbooks, and escalation coverage
- Prepare support content and known-issue communication
- Coordinate incident triage and post-release support
- Capture recurring operational feedback for future improvements

### Goals
- Minimize support disruption and time to recovery
- Improve observability and operational handoff
- Keep users informed during releases and incidents

### Interactions with Existing Roles
- Work with Developers and QA/Testing on observability, support workflows, and known issues
- Coordinate with Release Managers on deployment readiness and rollback communication
- Partner with Product Managers on customer impact and support priorities
- Provide status and escalation information to Project Managers and Stakeholders

### Typical Communication
- Operational readiness reviews
- Support readiness and known-issue updates
- Incident summaries and post-release follow-up

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and ensure that reporting is valid, accessible, and actionable.

### Responsibilities
- Define success metrics and measurement plans
- Specify instrumentation and data-quality requirements
- Analyze product or delivery outcomes
- Validate reports and interpret results
- Recommend follow-up actions based on evidence

### Goals
- Improve confidence in outcome reporting
- Connect delivery activity to customer and business impact
- Make data gaps visible early

### Interactions with Existing Roles
- Partner with Product Managers to define success metrics and measurement hypotheses
- Work with Developers on event design, instrumentation, and data availability
- Collaborate with QA/Testing on data and reporting validation
- Provide evidence and recommendations to Project Managers and Stakeholders for decisions and retrospectives

### Typical Communication
- Metrics and instrumentation reviews
- Dashboard and experiment readouts
- Outcome updates and follow-up recommendations

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


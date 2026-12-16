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

## Release Managers

### Role Summary
Release Managers coordinate readiness and execution for deployments. They help the team make informed go/no-go decisions and maintain a reliable release process.

### Responsibilities
- Validate deployment plans and release dependencies
- Manage release windows, approvals, and go/no-go decisions
- Confirm rollback plans and operational readiness
- Communicate release status and timing to delivery teams and stakeholders

### Goals
- Deliver releases safely and predictably
- Minimize release-related incidents and downtime
- Maintain clear release evidence and communication

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Deployment schedules and rollback runbooks
- Status updates to Project Managers and stakeholders

### Interactions with other personas
- Work with **Project Managers** to align release windows with project schedules and dependencies.
- Coordinate with **Developers** on deployment steps, feature readiness, monitoring, and rollback plans.
- Use quality evidence from **Quality Assurance / Quality Leads** before recommending a release.
- Coordinate with **Stakeholder / Customer Advocates** on rollout communication and adoption support.

---

## Quality Assurance / Quality Leads

### Role Summary
Quality Assurance / Quality Leads define how the team validates work and whether quality gates are met. They connect requirements to test coverage and assess release risk.

### Responsibilities
- Define test strategy, coverage, and quality gates
- Coordinate manual and automated testing
- Assess defects, test results, and residual quality risk
- Maintain traceability between requirements and validation

### Goals
- Prevent defects from reaching users
- Improve confidence in release decisions
- Increase test coverage and feedback speed

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage and test reports
- Acceptance and release readiness discussions

### Interactions with other personas
- Partner with **Product Managers** to clarify acceptance criteria and measurable outcomes.
- Work with **Developers** on test design, defect triage, and automated coverage.
- Advise **Project Managers** when quality risks affect scope or delivery dates.
- Provide release evidence and risk assessments to **Release Managers**.

---

## UX / Design Leads

### Role Summary
UX / Design Leads shape the user experience and ensure that delivered solutions are usable, accessible, and aligned with customer needs.

### Responsibilities
- Lead user research and experience discovery
- Define interaction, visual, and accessibility requirements
- Create and validate prototypes and design specifications
- Ensure implementation reflects the intended customer experience

### Goals
- Improve usability and accessibility
- Reduce friction and avoid unnecessary rework
- Align the user experience with customer and business outcomes

### Typical Communication
- Research readouts and design reviews
- Prototypes, design specifications, and accessibility criteria
- Collaboration sessions with product and engineering teams

### Interactions with other personas
- Work with **Product Managers** to frame problems, prioritize improvements, and define success measures.
- Collaborate with **Developers** on technical feasibility and accurate implementation of designs.
- Coordinate with **Quality Assurance / Quality Leads** on usability and accessibility validation.
- Incorporate feedback from **Stakeholder / Customer Advocates** to represent customer needs.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads establish security and regulatory requirements and help teams identify, prioritize, and address related risks throughout delivery.

### Responsibilities
- Define applicable security, privacy, and compliance requirements
- Advise on threat, privacy, and regulatory risks
- Review high-risk designs and changes
- Track remediation and required approvals

### Goals
- Reduce security and compliance exposure
- Enable teams to make informed risk decisions
- Maintain evidence for required controls and reviews

### Typical Communication
- Security and compliance reviews
- Threat assessments and remediation tracking
- Approval records and audit evidence

### Interactions with other personas
- Advise **Product Managers** on risk trade-offs and required scope.
- Support **Developers** with secure design guidance and remediation priorities.
- Help **Project Managers** track compliance dependencies and schedule impacts.
- Partner with **Release Managers** on approval evidence and pre-deployment checks.

---

## Stakeholder / Customer Advocates

### Role Summary
Stakeholder / Customer Advocates represent stakeholder and customer perspectives. They provide feedback, communicate priorities, and help teams validate real-world outcomes.

### Responsibilities
- Represent stakeholder or customer needs and feedback
- Identify adoption barriers and change risks
- Support rollout and communication planning
- Help validate whether delivered outcomes meet expectations

### Goals
- Improve stakeholder alignment and adoption
- Ensure decisions reflect customer and stakeholder needs
- Surface feedback early enough to influence delivery

### Typical Communication
- Stakeholder interviews and feedback sessions
- Adoption updates and readiness discussions
- Briefings with product and project leadership

### Interactions with other personas
- Work with **Product Managers** on discovery, prioritization, and outcome validation.
- Provide project status and feedback context to **Project Managers**.
- Partner with **UX / Design Leads** to communicate user needs and feedback.
- Coordinate with **Release Managers** on rollout communications and adoption support.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

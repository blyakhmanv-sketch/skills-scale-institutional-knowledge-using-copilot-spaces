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
Release Managers coordinate release readiness, schedules, approvals, and deployment activities. They help ensure that software reaches production predictably and that teams share a clear go/no-go decision.

### Responsibilities
- Maintain the release calendar and deployment plan
- Confirm that acceptance criteria, tests, approvals, and release notes are complete
- Coordinate deployment windows, rollback plans, and production verification
- Communicate release status, changes, and known issues to stakeholders

### Goals
- Reduce release risk and unplanned downtime
- Provide consistent, well-understood go/no-go decisions
- Improve release predictability and stakeholder readiness

### Interactions with Existing Roles
- Align schedules and risks with Project Managers
- Coordinate readiness evidence and defect status with Developers and QA
- Work with Operations teams on deployment and production verification
- Coordinate release communications with Product Managers and stakeholders

---

## Site Reliability / Operations Engineers

### Role Summary
Site Reliability / Operations Engineers prepare systems for production operation and sustain their reliability. They translate operational needs into monitoring, capacity, incident-response, and runbook requirements.

### Responsibilities
- Define production readiness and operational acceptance criteria
- Configure or review monitoring, alerting, dashboards, and capacity plans
- Maintain runbooks and coordinate incident response and recovery
- Analyze operational risks and support blameless post-incident improvements

### Goals
- Improve availability, performance, and recovery time
- Make operational risks visible before release
- Reduce repeated operational failures

### Interactions with Existing Roles
- Work with Developers on reliability requirements and observability
- Coordinate production validation and defect triage with QA
- Communicate operational risks, dependencies, and escalations to Project Managers
- Partner with Security/Compliance Representatives on security incidents and controls

---

## UX / Product Designers

### Role Summary
UX / Product Designers turn customer and business needs into usable, accessible product experiences. They ensure that solutions are grounded in user research and validated through testing and design review.

### Responsibilities
- Conduct or synthesize user research and usability findings
- Create workflows, prototypes, and interface specifications
- Define interaction, accessibility, and design quality standards
- Validate implementation against approved designs

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or unvalidated experience decisions
- Increase user adoption and satisfaction

### Interactions with Existing Roles
- Partner with Product Managers on customer outcomes and prioritization
- Collaborate with Developers on feasible implementation and design trade-offs
- Support QA with usability acceptance criteria and edge-case reviews
- Provide release and stakeholder communications with customer-focused context

---

## Security / Compliance Representatives

### Role Summary
Security / Compliance Representatives ensure that project decisions account for security, privacy, regulatory, and organizational control requirements.

### Responsibilities
- Define applicable security and compliance expectations
- Review threats, controls, evidence, and residual risk
- Define security and privacy acceptance conditions
- Coordinate security findings, remediation, and required approvals

### Goals
- Prevent avoidable security and compliance exposure
- Make residual risk and approval status explicit
- Improve consistency of controls across projects

### Interactions with Existing Roles
- Work with Developers and Operations Engineers on mitigations and secure implementation
- Partner with QA on security and compliance test coverage
- Help Project Managers track security risks, dependencies, and approval timelines
- Advise Product Managers and stakeholders on relevant constraints and trade-offs

---

## Business / Data Analysts

### Role Summary
Business / Data Analysts clarify requirements and use data to validate decisions, outcomes, and progress. They connect business needs to measurable acceptance criteria and reporting.

### Responsibilities
- Analyze stakeholder needs and document requirements
- Define data sources, metrics, data quality needs, and reporting approaches
- Validate that success metrics are measurable and attributable
- Support prioritization with analysis and evidence

### Goals
- Improve requirement clarity and traceability
- Enable evidence-based prioritization and measurement
- Identify gaps, assumptions, and conflicting needs early

### Interactions with Existing Roles
- Help Product Managers define success metrics and validate outcomes
- Work with Developers on instrumentation, data structures, and integration needs
- Support Project Managers with dependency, scope, and acceptance analysis
- Coordinate expected results and reporting with QA and stakeholders

---

## Customer Support / Customer Success Representatives

### Role Summary
Customer Support / Customer Success Representatives represent customer impact and operational readiness for users. They contribute feedback, supportability requirements, and adoption considerations throughout delivery.

### Responsibilities
- Provide customer feedback, usage patterns, and recurring issue insights
- Define support readiness, documentation, training, and escalation needs
- Reproduce or clarify customer-reported defects and known issues
- Communicate adoption risks and customer impact to delivery teams

### Goals
- Improve customer satisfaction and adoption
- Reduce support escalations caused by unclear releases or gaps in readiness
- Ensure delivery decisions reflect real customer impact

### Interactions with Existing Roles
- Share customer insights and prioritization context with Product Managers
- Collaborate with Developers and QA on issue reproduction, fixes, and validation
- Help Project Managers plan communications, dependencies, and release readiness
- Coordinate release information and known issues with Release Managers and stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


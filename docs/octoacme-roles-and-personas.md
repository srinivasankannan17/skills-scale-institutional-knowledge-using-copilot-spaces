# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards. Developers own implementation and unit-test maintenance; QA/Test Leads own the overall quality strategy and acceptance validation.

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
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and decide which outcomes to pursue. Data/Analytics Leads own the measurement design and reporting that support those outcome decisions.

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
Project Managers coordinate delivery activities, manage schedules, risks, and communications across the project. They enable the team to deliver on commitments efficiently. Scrum Masters or Delivery Facilitators own team-level ceremony facilitation and flow improvement, while Project Managers retain cross-project planning, dependency, and stakeholder coordination.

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

## Release Manager

### Role Summary
Release Managers own release readiness and coordinate the activities required to deliver a validated change safely. They are accountable for deployment planning, rollback readiness, and operational handoff.

### Responsibilities
- Plan release windows and coordinate deployment approvals
- Confirm release candidates, go/no-go criteria, and rollback plans
- Coordinate staging verification, production deployment, and post-release checks
- Confirm operational handoff, support readiness, and stakeholder communications

### Goals
- Deliver releases predictably with minimal customer and operational risk
- Ensure rollback and mitigation options are available before deployment
- Make release status and ownership visible across delivery teams

### Typical Communication
- Coordinate release candidates and deployment plans with Developers
- Confirm validation and release-entry criteria with QA/Test Leads
- Align scope and timing with Product Managers
- Communicate milestones, readiness, and outcomes with Project Managers and Support/Customer Operations

---

## QA/Test Lead

### Role Summary
QA/Test Leads define and oversee the quality strategy for a project. They are accountable for acceptance testing, test coverage, defect assessment, and release-entry quality criteria.

### Responsibilities
- Define test strategy, coverage, environments, and release-entry criteria
- Plan and coordinate functional, integration, regression, and smoke testing
- Assess defects, severity, trends, and test evidence
- Review acceptance criteria and confirm whether outcomes meet quality standards

### Goals
- Detect defects early and reduce escape risk
- Ensure acceptance criteria are testable and consistently validated
- Provide clear, evidence-based quality readiness information

### Typical Communication
- Partner with Developers on testability, automation, and defect resolution
- Clarify acceptance criteria and quality trade-offs with Product Managers
- Surface quality risks and testing dependencies to Project Managers
- Validate usability and analytics acceptance with UX/Design and Data/Analytics Leads

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators protect team effectiveness and improve delivery flow. They facilitate team-level agreed ceremonies, remove team-level impediments, and make workflow problems visible. Project Managers coordinate cross-project schedules, dependencies, and stakeholder communications.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and delivery rhythms
- Identify and remove team-level impediments or escalate dependencies
- Promote healthy backlog refinement and sustainable team capacity
- Encourage continuous improvement of workflow, communication, and feedback loops

### Goals
- Improve predictability and flow while reducing avoidable interruptions
- Build a self-organizing, psychologically safe delivery team
- Turn recurring delivery problems into measurable improvement actions

### Typical Communication
- Coordinate dependencies and delivery reporting with Project Managers
- Surface workflow constraints and capacity issues with Developers
- Support backlog readiness and priority discussions with Product Managers
- Facilitate cross-functional discussions with QA, UX, Security, and other delivery leads

---

## UX/Design Lead

### Role Summary
UX/Design Leads own user research, interaction design, and design quality. They are accountable for representing user needs and ensuring that proposed solutions are usable and coherent.

### Responsibilities
- Lead or synthesize user research and validate problem framing
- Define interaction patterns, workflows, prototypes, and usability standards
- Review implementation for fidelity and user-experience quality
- Identify user and accessibility risks and propose mitigations

### Goals
- Improve product usability and accessibility
- Ensure design decisions are grounded in customer evidence
- Reduce late-stage rework by resolving experience questions early

### Typical Communication
- Partner with Product Managers on problem framing, users, and success outcomes
- Work with Developers on feasibility, implementation details, and design trade-offs
- Define usability acceptance criteria with QA/Test Leads
- Share customer insights with Support/Customer Operations and Data/Analytics Leads

---

## Security Lead

### Role Summary
Security Leads set project security expectations and coordinate threat and incident readiness. They are accountable for identifying security risks and advising teams on proportionate controls.

### Responsibilities
- Define security requirements and risk criteria
- Lead threat modeling and security design or code reviews
- Coordinate vulnerability triage, remediation, and incident readiness
- Review release controls and confirm operational security handoff

### Goals
- Reduce security risk throughout the delivery lifecycle
- Make security controls, exceptions, and residual risks explicit
- Ensure teams can detect, respond to, and recover from security events

### Typical Communication
- Advise Developers and QA/Test Leads on controls and validation
- Communicate security risks, mitigations, and decisions to Project Managers
- Coordinate secure deployment requirements and readiness with Release Managers
- Work with Product Managers on prioritizing security-related scope

---

## Support/Customer Operations Lead

### Role Summary
Support/Customer Operations Leads represent customer and operational readiness across a project. They are accountable for support documentation, handoff, and feedback from live usage.

### Responsibilities
- Assess support, training, documentation, and operational readiness
- Capture recurring customer issues and escalate high-impact themes
- Assist defect diagnosis and coordinate communications for known issues
- Feed post-release feedback into prioritization and incident learning

### Goals
- Reduce customer friction and support effort
- Ensure teams can operate and support the delivered capability
- Make customer feedback visible in planning and improvement decisions

### Typical Communication
- Share recurring issues and customer evidence with Product Managers
- Partner with Developers on reproduction, diagnosis, and known-workaround details
- Coordinate support handoff and readiness with Release Managers
- Provide status and customer-impact context to Project Managers

---

## Data/Analytics Lead

### Role Summary
Data/Analytics Leads define how project outcomes and behaviors will be measured. They are accountable for instrumentation requirements, reporting, and outcome evaluation.

### Responsibilities
- Define success metrics, definitions, baselines, and reporting plans
- Specify instrumentation and data-quality requirements
- Build or coordinate dashboards and evaluation analysis
- Validate that release behavior is measured and interpreted accurately

### Goals
- Enable evidence-based decisions and reliable outcome measurement
- Ensure instrumented data is complete, consistent, and usable
- Detect measurement gaps before launch and evaluate impact after release

### Typical Communication
- Partner with Product Managers on success measures and evaluation questions
- Define event and data capture requirements with Developers
- Coordinate analytics validation and test data needs with QA/Test Leads
- Share customer and usage findings with UX/Design and Support/Customer Operations Leads

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


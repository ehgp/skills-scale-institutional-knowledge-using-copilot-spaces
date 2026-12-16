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

## Executive Sponsors

### Role Summary
Executive Sponsors provide organizational sponsorship and are accountable for the business case, strategic alignment, and major decisions that exceed the delivery team's delegated authority. They do not manage day-to-day project execution.

### Responsibilities
- Confirm the initiative's strategic fit and provide or secure required sponsorship and resources
- Approve major scope, funding, or priority changes within their authority
- Resolve organizational blockers and make or escalate decisions raised by the Project Manager or Product Manager
- Review progress against intended business outcomes at key milestones

### Goals
- Ensure investment supports organizational priorities
- Enable timely decisions and remove high-level blockers
- Realize the intended business outcomes

### Typical Communication
- Milestone reviews and go/no-go discussions
- Escalations and decision requests from the Project Manager or Product Manager
- Outcome updates after release

### How this role interacts with other roles
- Aligns with the Product Manager on the problem, outcomes, and major priority or scope trade-offs; the Product Manager continues to own backlog prioritization.
- Receives delivery status, risks, and escalation requests from the Project Manager; the Project Manager continues to own day-to-day coordination and reporting.
- Helps resolve resource or organizational constraints without replacing the Developers' technical decisions.

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects guide the technical approach and help the team deliver a secure, reliable, and maintainable solution. They coordinate technical decisions but do not replace the Product Manager's ownership of product priorities or the Project Manager's ownership of delivery coordination.

### Responsibilities
- Define or facilitate architecture and technical design decisions
- Establish engineering standards and review significant technical changes
- Identify technical risks, integration points, and dependencies; recommend mitigations
- Support Developers with decomposition, estimates, and implementation guidance
- Communicate technical constraints and operational considerations early

### Goals
- Keep the solution maintainable, reliable, and fit for purpose
- Reduce technical uncertainty and integration surprises
- Enable Developers to make consistent, well-informed decisions

### Typical Communication
- Design proposals and architecture decision records
- Technical planning and dependency reviews
- Risk updates with the Project Manager and Product Manager

### How this role interacts with other roles
- Works with Developers on design, estimates, implementation, and technical risk; Developers remain responsible for their code and tests.
- Advises the Product Manager on feasibility and technical trade-offs so product decisions are informed.
- Shares technical dependencies and risks with the Project Manager for schedule and cross-team coordination.
- Coordinates with the QA / Test Lead and Release / Operations Lead on testability, reliability, and operational readiness.

---

## QA / Test Leads

### Role Summary
QA / Test Leads coordinate the test approach and provide evidence that the solution meets agreed acceptance criteria and quality expectations. Quality is shared by the whole delivery team; this role does not make Developers solely responsible for testing or make QA the sole owner of product quality.

### Responsibilities
- Define a proportionate test strategy, coverage, and validation plan
- Coordinate integration, end-to-end, regression, and manual testing as appropriate
- Surface quality risks, gaps, and defects; support clear triage and retesting
- Verify acceptance criteria with the Product Manager and prepare release quality evidence
- Promote testability and appropriate automation with Developers

### Goals
- Find issues early and reduce escaped defects
- Make release readiness and residual quality risks visible
- Ensure validation is traceable to acceptance criteria

### Typical Communication
- Test plans, test results, and defect reports
- Quality and readiness updates during delivery and release reviews
- Acceptance-criteria discussions with the Product Manager

### How this role interacts with other roles
- Partners with Developers to design testable work, investigate defects, and maintain appropriate automated tests.
- Works with the Product Manager to clarify acceptance criteria and confirm feature behavior; the Product Manager remains accountable for product acceptance.
- Coordinates test timing, dependencies, and quality risks with the Project Manager.
- Shares verification results and outstanding risks with the Release / Operations Lead before deployment.

---

## UX / Research Designers

### Role Summary
UX / Research Designers investigate user needs and shape usable, accessible experiences through research, interaction design, and validation.

### Responsibilities
- Plan and conduct user research or usability evaluation appropriate to the initiative
- Translate evidence and requirements into user flows, prototypes, and design guidance
- Identify usability and accessibility needs and validate designs with users
- Share research findings and design decisions with the delivery team

### Goals
- Ensure solutions address real user needs
- Reduce usability risk before release
- Support a coherent and accessible user experience

### Typical Communication
- Research findings, design artifacts, and prototypes
- Product discovery and backlog refinement sessions
- Design reviews and usability feedback with Developers and QA / Test Leads

### How this role interacts with other roles
- Collaborates with the Product Manager to understand user problems and inform options; the Product Manager owns product direction and backlog priority.
- Works with Developers and Technical Leads / Architects to assess feasibility and resolve design questions during implementation.
- Partners with QA / Test Leads to make usability and accessibility expectations testable and to review validation findings.
- Shares research insights with the Project Manager to support planning and stakeholder updates.

---

## Release / Operations Leads

### Role Summary
Release / Operations Leads coordinate operational readiness and help ensure changes can be deployed, observed, and recovered safely. They may be an SRE, operations, or release-management specialist depending on the team.

### Responsibilities
- Define operational readiness checks and coordinate deployment planning
- Confirm monitoring, alerting, support handoff, and rollback or mitigation plans are prepared
- Identify reliability, capacity, and operational risks and communicate them before release
- Coordinate post-deployment verification and operational follow-up

### Goals
- Make releases predictable and recoverable
- Protect service reliability and provide timely visibility into issues
- Ensure teams are prepared to operate what they release

### Typical Communication
- Release checklists and deployment plans
- Readiness reviews and monitoring or incident handoff details
- Post-deployment verification and incident updates

### How this role interacts with other roles
- Coordinates with Developers and Technical Leads / Architects on deployment design, reliability, and rollback options.
- Works with QA / Test Leads to align smoke tests and verification with release plans.
- Aligns release timing, dependencies, and communications with the Project Manager and Product Manager; product decisions and delivery coordination remain with those roles.
- Coordinates support handoff and operational communications with Customer / Support Representatives.

---

## Customer / Support Representatives

### Role Summary
Customer / Support Representatives bring customer context and support experience into delivery and help prepare customer-facing teams for changes. They may represent a support, service, or customer-facing function.

### Responsibilities
- Share customer feedback, common support issues, and relevant service trends
- Review customer-facing information and identify support-readiness needs
- Coordinate support documentation, escalation routes, and launch communications with relevant teams
- Route post-release feedback and incidents to the appropriate owners

### Goals
- Reduce customer confusion and support friction during change
- Ensure customer-facing teams have accurate, timely information
- Help the team learn from customer outcomes after release

### Typical Communication
- Customer feedback summaries and support trend reports
- Release notes, FAQs, and support-readiness reviews
- Post-release issue and feedback channels

### How this role interacts with other roles
- Shares customer evidence with the Product Manager to inform discovery and prioritization; the Product Manager remains accountable for product decisions.
- Coordinates launch timing, stakeholder communications, and support readiness with the Project Manager.
- Works with the Release / Operations Lead on escalation routes and incident or service communications.
- Provides customer-facing feedback to Developers and QA / Test Leads through agreed triage channels, without bypassing the Product Manager's backlog process.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine roles when staffing or project size requires it, but should name an owner for each responsibility and decision so that handoffs and accountability remain clear.

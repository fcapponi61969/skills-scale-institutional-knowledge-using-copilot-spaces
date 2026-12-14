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
Release Managers coordinate the work needed to deliver changes safely to users, from readiness checks through deployment and post-release monitoring. They track release scope and operational dependencies without replacing the Project Manager's overall delivery accountability.

### Responsibilities
- Maintain release plans, deployment checklists, and rollback plans
- Coordinate readiness reviews and verify that required quality and security gates are addressed
- Facilitate go/no-go decisions with the accountable stakeholders and communicate outcomes
- Coordinate deployment timing and post-release monitoring with delivery and operations teams

### Goals
- Deliver predictable releases with clear ownership and minimal disruption
- Ensure risks and recovery options are understood before deployment

### Typical Communication and Interactions
- Work with Developers on technical readiness, deployment steps, and rollback feasibility
- Align with Product Managers on release scope, customer impact, and launch timing
- Coordinate milestones, dependencies, and release risks with Project Managers
- Partner with the QA Lead and Security and Compliance Lead on release gates, and with Support and Customer Success on operational readiness

---

## QA Lead / Quality Engineer

### Role Summary
The QA Lead or Quality Engineer helps the team build confidence that a solution meets its acceptance criteria and quality expectations. The role may be shared or performed by team members rather than a separate full-time position.

### Responsibilities
- Define a risk-based test strategy and agree on test coverage with Developers
- Establish quality checks and document test results, defects, and unresolved risks
- Verify acceptance criteria and coordinate defect triage
- Advise on quality risks and readiness evidence before release

### Goals
- Find important defects early and prevent regressions
- Make quality status and residual risk visible to decision-makers

### Typical Communication and Interactions
- Collaborate with Developers on testability, automation, and resolving defects
- Clarify acceptance criteria and edge cases with Product Managers
- Report quality risks and readiness evidence to Project Managers
- Coordinate release quality gates with Release Managers; quality findings inform decisions but do not alone substitute for the accountable go/no-go decision

---

## UX / Design Lead

### Role Summary
The UX / Design Lead guides research and experience design so that delivered solutions are usable, accessible, and grounded in user needs. The role can be fulfilled by a designer or another designated team member.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create interaction flows, prototypes, and design guidance
- Define usability and accessibility expectations and review the experience
- Surface design dependencies and usability risks during planning

### Goals
- Deliver coherent, inclusive experiences that solve validated user problems
- Reduce rework by making user needs and design decisions visible early

### Typical Communication and Interactions
- Partner with Product Managers to frame user problems, validate priorities, and measure outcomes
- Work with Developers on feasibility, design handoff, implementation details, and usability reviews
- Coordinate design milestones and dependencies with Project Managers
- Share research and design decisions with the wider team and Support and Customer Success to prepare customer-facing guidance

---

## Executive Sponsor / Steering Owner

### Role Summary
The Executive Sponsor or Steering Owner champions the project's strategic purpose, provides organizational support, and makes or secures decisions that exceed the delivery team's delegated authority.

### Responsibilities
- Confirm strategic alignment and expected business outcomes
- Help secure funding, capacity, and cross-organizational support
- Resolve escalated priority or resource conflicts and make major trade-off decisions
- Review project health and ensure accountable decision-makers are identified

### Goals
- Ensure the project remains aligned with organizational strategy and delivers intended value
- Enable timely decisions when delivery teams cannot resolve an issue themselves

### Typical Communication and Interactions
- Receive concise status, risks, dependencies, and decision requests from Project Managers
- Align with Product Managers on product outcomes and major scope or priority trade-offs
- Provide direction and remove organizational blockers while leaving day-to-day planning and coordination with the Project Manager
- Consult relevant leads, including Security and Compliance, before accepting significant residual risks

---

## Security and Compliance Lead

### Role Summary
The Security and Compliance Lead advises the team on applicable security, privacy, and regulatory requirements and helps make related risks and evidence visible. Formal risk acceptance remains with the organization's designated authority.

### Responsibilities
- Identify applicable security and compliance requirements and translate them into actionable controls or acceptance criteria
- Advise on threat, privacy, and compliance risks and recommend mitigations
- Coordinate required reviews, evidence, and remediation tracking
- Escalate unresolved or time-sensitive risks to the appropriate accountable decision-maker

### Goals
- Address security and compliance needs throughout delivery rather than only at release
- Ensure residual risks, required controls, and ownership are explicit

### Typical Communication and Interactions
- Work with Developers to apply secure design and implementation practices
- Coordinate with Product Managers to incorporate relevant requirements into scope and acceptance criteria
- Track mitigations and escalation paths with Project Managers
- Partner with Release Managers on deployment controls and readiness evidence; advise the Executive Sponsor or authorized risk owner when an exception or risk decision is required

---

## Support / Customer Success Lead

### Role Summary
The Support or Customer Success Lead represents customer adoption and post-launch operations, bringing support needs and customer feedback into delivery planning.

### Responsibilities
- Identify supportability, training, documentation, and customer communication needs
- Share customer feedback and adoption risks with the product and delivery team
- Prepare support teams for changes and coordinate post-launch feedback channels
- Help track operational issues after release and route them to the appropriate owners

### Goals
- Enable a smooth customer transition and effective ongoing support
- Ensure customer feedback and operational learning inform future improvements

### Typical Communication and Interactions
- Partner with Product Managers to share customer needs, adoption signals, and feedback
- Coordinate with Project Managers on support readiness, dependencies, and communications
- Work with Developers and Release Managers on known issues, runbooks, rollout plans, and post-release monitoring
- Provide release feedback to the team so that follow-up work can be prioritized and tracked

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Roles may be combined or shared in smaller teams; each project should still identify who owns the responsibilities and decisions described above.

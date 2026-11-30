---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: "AWS Cloud & AI Day 2026: HCMC Watch Party"

On **September 29, 2026, from 8:30 AM to 5:00 PM**, I attended the Ho Chi Minh City watch party for AWS Cloud and AI Day Hanoi at the AWS Vietnam office on the 26th floor of Bitexco Financial Tower, 2 Hai Trieu Street. The program brought together AWS perspectives and customer stories about Cloud, AI and the software development lifecycle. The [official event page](https://aws.amazon.com/events/cloud-day-hanoi/) provides the main event's agenda and keynote details.

### Event Objectives

- Learn about developments in data foundations, Cloud modernization and AWS Local Zones.
- Explore current Cloud, AI and agentic AI trends through enterprise use cases.
- Understand how AI can support coding, security, deployment and troubleshooting throughout the software development lifecycle (SDLC).

### Keynote Speakers

- **Jennifer Wicks** – U.S. Ambassador to Vietnam.
- **Werner Vogels** – Chief Technology Officer, Amazon.com.
- **Eric Yeo** – Country General Manager for Malaysia, Vietnam and Indochina, AWS.
- **Jens Lottner** – Chief Executive Officer, Techcombank.
- **Mai Le** – Director of Product Management, Katalon.

### Key Highlights

#### Keynote: Making ideas possible

- Werner Vogels reflected on the engineering culture behind AWS: working within constraints, questioning assumptions and investing in the foundational work that makes new ideas possible.
- Eric Yeo discussed how AWS provides tools and resources for builders, including agentic AI capabilities for software development, workload modernization and security.
- The keynote connected Cloud infrastructure and data foundations with the wider enterprise AI journey.
- Mai Le and Jens Lottner shared customer perspectives on building and operating with AWS, making the discussion more concrete through Katalon and Techcombank.

#### From Sprints to AI-Native Delivery: TCBS' Transformation of SDLC

- Techcom Securities (TCBS) shared how it adopted **Kiro** and the **AI Development Lifecycle (AI-DLC)** across software development.
- The session described a shift from traditional sprint-centered delivery toward AI-assisted engineering practices across the SDLC.
- TCBS reported a **26% reduction in development time** and explained how the team moved from a pilot toward broader adoption.
- The case highlighted that introducing AI tools also requires changes in engineering habits, team culture and how results are evaluated.

#### AWS Security Agent: Proactive AppSec from Design to Deployment

- The session examined how AI-assisted security reviews can reflect an organization's requirements and help teams identify issues earlier in development.
- AWS Security Agent, now part of **AWS Continuum**, was presented alongside capabilities such as design and code reviews and on-demand application penetration testing.
- Reviews and testing support security teams across different stages of delivery, while findings still need to be assessed and addressed by people.
- The discussion covered free and paid options. AWS currently lists certain review capabilities as free during preview and bills on-demand penetration testing by agent task hours; see the [AWS pricing and billing documentation](https://docs.aws.amazon.com/securityagent/latest/userguide/pricing.html) for current terms.

#### Tackling Anti-patterns with AI-Driven Development Lifecycle (AI-DLC)

- The session emphasized that producing code is only part of development: decisions, validation and oversight remain essential, especially in legacy systems and changing requirements.
- Developers still need to understand the end-to-end flow and be able to debug the code an agent produces.
- Break complex work into smaller tasks with relevant context about functions, files and responsibilities. Establish useful unit tests early so the agent has a way to check its work.
- Avoid overloading the context with unrelated details or giving an agent a scope too broad to reason about effectively.
- Open questions included how often teams should meet as productivity changes, how to scan and decompose an existing codebase for agent context, when to maintain or rewrite it, and which measures can replace lines of code as a useful indicator of productivity.

#### From Symptom to Source: AI-Driven Root Cause Analysis in Minutes

- GoTyme presented an investigation workflow using **AWS DevOps Agent** to trace incidents across services and accounts.
- The example combined application performance traces, Datadog metrics and infrastructure signals to connect visible symptoms with a possible underlying cause.
- The session showed how automated investigation can help reduce the time spent collecting evidence during an incident, while engineers use the findings to decide what to do next.

### Key Takeaways

#### AI-assisted development needs human direction

Clear task boundaries, relevant context, tests and an understanding of the complete system make AI assistance more useful. Developers remain responsible for evaluating generated code and deciding whether it meets the real requirement.

#### Security and operations belong throughout delivery

Design reviews, code checks, penetration testing and incident investigation address different stages of the lifecycle. Integrating them into the workflow can make risks and operational problems visible earlier.

#### Adoption is a team change

The TCBS example showed that an AI tool alone does not define a new development process. Teams also need to learn together, adapt their working practices and choose meaningful ways to measure outcomes.

### Applying to Work

- Break a development task into small, reviewable steps and give an AI assistant only the context relevant to each step.
- Write or update meaningful tests and inspect generated changes before accepting them.
- Explore security reviews and appropriately scoped testing earlier in the delivery process.
- Correlate logs, metrics and traces during troubleshooting, and assess whether an agent could help collect evidence.
- Track outcomes such as time saved and quality of results instead of relying on the volume of code produced.

### Event Experience

The watch party gave me a broad view of how organizations are applying Cloud and AI to real engineering work. The customer stories were especially useful because they connected new tools to team practices and operational challenges.

#### Learning from practical examples

- The TCBS session illustrated the organizational effort behind adopting AI throughout development.
- The security and GoTyme sessions connected AI assistance with two concrete needs: finding vulnerabilities and investigating incidents.

#### Discussion and reflection

- The event created an opportunity to learn alongside other Cloud and AI enthusiasts and reflect on questions raised by the sessions.
- I left with a stronger appreciation for the developer's role in providing context, validating outputs and understanding the systems being changed.

### Some Event Photos

![AWS Cloud and AI Day signage](/images/4-Event/2-cloud-ai-day.jpg)

*It's me at AWS Cloud and AI Day watch party.*

![The watch party's AWS Cloud and AI Day agenda](/images/4-Event/2-cloud-ai-day-2.jpg)

*The AWS Cloud and AI Day watch party agenda.*

![KimThiem team at the AWS Cloud and AI Day watch party](/images/4-Event/2-cloud-ai-day-3.jpg)

*KimThiem team at the AWS Cloud and AI Day watch party. (I'm the second one from the right)*

> The event helped me see AI-assisted development as a complete engineering practice: one that connects people, context, testing, security and operations.

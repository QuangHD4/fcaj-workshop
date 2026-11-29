---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: "FCAJ Meet Up"

On **October 24, 2026, from 9:00 AM to 12:00 PM**, I attended the First Cloud AI Journey (FCAJ) Meet Up on the 26th floor of Bitexco Financial Tower in Ho Chi Minh City. Five technical sessions connected Cloud and AI concepts with challenges encountered in real projects.

### Event Objectives

- Discover practical uses of Cloud computing, AI and AI agents.
- Learn about voice applications, resource sharing, security and the components needed to run agents.
- See how agents can support development, code review, monitoring and automated workflows.
- Exchange ideas with engineers, technology leads and the Cloud and AI community.

### Speakers

- **Kiet Tran**, Revve AI – “Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS.”
- **Long Huynh**, Styl Solution – “AWS Resource Access Manager.”
- **Thinh Nguyen**, Styl Solution – “AWS Pentest with AWS Continuum / Security Agent.”
- **Xuan An**, Leader of AWS Student Builder Group HCMUTE – “Amazon Bedrock AgentCore.”
- **Khoa Kieu**, Tech Lead at ACB, and **Nghi Danh**, AWS Community Builder – “Kiro Crew.”

### Key Highlights

#### Vietnamese Voice AI on AWS

Kiet Tran described a contact-center architecture and demonstrated an AI-led initial Cloud Engineer interview over a Vietnamese phone call. The example connected the phone and media systems to speech recognition, an LLM and text-to-speech.

- A natural conversation depends on the entire pipeline, including detecting when the caller has finished speaking and allowing interruptions.
- A presentation slide illustrated an end-of-turn wait of approximately **0.3–1.8 seconds**; this was one part of the interaction, not a measurement of the entire response.
- The architecture also illustrated the role of AWS services in application hosting, data storage, monitoring and access to models.

#### Sharing resources with AWS Resource Access Manager

- **AWS RAM** can share supported resources across AWS accounts, including accounts in an AWS Organization.
- Centralizing shared resources can simplify administration and avoid duplicating infrastructure unnecessarily.
- IAM policies and service control policies (SCPs) have different roles in governing access. The session reinforced the need to define permission boundaries and follow least privilege.

#### Earlier security checks with AWS Continuum / Security Agent

- The session covered reviewing infrastructure code such as Terraform and incorporating security checks into GitHub or GitLab pull request workflows.
- AI-assisted testing, including penetration testing against appropriate SIT/UAT environments, can help teams find issues before production.
- Earlier checks support a broader security process; people still need to review findings and decide how to address them.

#### Building agents with Amazon Bedrock AgentCore

- AgentCore Runtime provides an environment for running agents; isolated microVMs were discussed alongside deployment and cost considerations, including EC2 Spot.
- Short-term memory retains interaction events for a session, while long-term memory can extract and retain useful information across sessions. Long-term extraction happens asynchronously.
- Production agents need more than a model: tools, identity, memory, security, monitoring and operating costs all affect the design.

#### Kiro Crew and AI-assisted development

- The presenters showed how agents can assist with recurring tasks such as code review and system checks.
- The session also introduced creating artifacts from collected information, including visualizations in the chat interface.
- Context usage can be inspected to understand token consumption. The presenters discussed automatic compaction around **70–90%** context usage as a configurable approach, along with removing outdated memory.
- Guardrails and appropriate permissions matter when an agent can use tools or interact with infrastructure and credentials.

### Key Takeaways

#### Design for the complete interaction

The voice demo made latency tangible: even a capable model needs a responsive surrounding system. Speech processing, turn-taking and the infrastructure connecting each step all influence the experience.

#### Treat access and security as part of the architecture

Resource sharing is useful only when permissions are understood. IAM, SCPs, early code checks and security testing each contribute a different layer of control.

#### Plan for an agent's full lifecycle

Runtime, tools, memory and observability are as important to an agent application as its model. Context and memory need maintenance to keep information relevant and manage token use; actions against real systems also need clear boundaries and human oversight.

### Applying to Work

- Investigate AI assistance for code review, issue investigation and repeatable checks while retaining human review.
- Study multi-account resource sharing and apply least privilege when designing AWS access.
- Explore security checks in pull requests and testing in a suitable pre-production environment.
- Compare agent runtimes and memory options when designing a production-oriented AI feature.
- Measure latency, reliability, security and cost, and set appropriate permissions and guardrails before connecting agents to tools.

### Event Experience

The meet up brought together several perspectives on production Cloud and AI systems. The live voice demonstration made a complex architecture easier to follow, while the sessions on resource sharing and security showed why reliable systems require careful access control.

The AgentCore and Kiro Crew talks were particularly useful for understanding what happens around the model: how an agent runs, remembers, uses tools and remains observable. Hearing these examples from engineers and community speakers encouraged me to ask better questions and continue learning with other builders.

### Some Event Photos

![Participants at the October 24 FCAJ Meet Up](/images/4-Event/3-meetup-24-10-1.jpg)

*Participants at the October 24 FCAJ Meet Up.*

![AgentCore Memory branching presentation](/images/4-Event/3-meetup-24-10-2.jpg)

*The AgentCore Memory branching example.*

![Revve Voice AI architecture on AWS](/images/4-Event/3-meetup-24-10-3.jpg)

*Revve's Voice AI architecture on AWS.*

![Presentation slide showing the stages of a voice call](/images/4-Event/3-meetup-24-10-4.jpg)

*The stages of a Voice AI call, from speech input to the spoken response.*

> This meet up helped me connect individual AWS and AI concepts to the practical work of building, securing and operating a complete system.

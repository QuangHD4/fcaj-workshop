---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Summary Report: "Cloud Mastery"

### Event Overview

**Cloud Mastery** was organized by the First Cloud AI Journey (FCAJ) community for university students in Ho Chi Minh City. I attended on **Saturday, November 14, 2026, from 9:00 AM to 11:45 AM**, at the AWS Vietnam office on the 26th floor of Bitexco Financial Tower, 2 Hai Trieu Street.

### Event Objectives

- Strengthen Cloud fundamentals and connect them with practical AWS architectures.
- Learn from mentors about industry expectations, career paths, certifications and the skills needed in Cloud, DevOps and AI/ML.
- Explore AI adoption and the components needed to build an agent application.
- Review technical concepts through open Q&A and an interactive quiz, while meeting other students and FCAJ members.

### Speakers

- **Khang Duong** – FCAJ member.
- **Khuong Huynh** – FCAJ; speaker for the advanced Bedrock AgentCore introduction.
- **Bao Nguyen** – FCAJ; speaker for the chatbot application demo.

### Key Highlights

#### Technical sharing: AI adoption

- Examples of companies adopting AI showed how teams can introduce it into existing workflows to improve productivity.
- The discussion encouraged participants to identify a useful task, understand the people and process around it, and assess the results of AI assistance.
- These examples connected general AI trends with the practical question of how a team can use a tool in its daily work.

#### Advanced introduction to Amazon Bedrock AgentCore

The session introduced four concerns involved in operating an AI agent:

- **Runtime:** an environment for the agent to run and handle requests.
- **Identity:** authentication and controlled access to the resources and tools the agent needs.
- **Memory:** retaining conversation context and useful information for later interactions.
- **Observability:** examining the agent's behavior and operational signals to help understand and troubleshoot its work.

The presentation illustrated AgentCore Identity and Gateway authorization, as well as the distinction between short-term conversation events and information extracted into long-term memory.

#### Demo: a student-accessible chatbot

Bao Nguyen presented a simple chatbot using the AgentCore components as a guide to the capabilities an agent application needs. The example discussed student-accessible resources and free-tier options alongside these tools:

- **Strands Agents** to build the agent and connect its behavior with tools.
- **Tavily** as a source of web search capability.
- **Langfuse** to help observe and trace the application.
- **Amazon DynamoDB** as a data store for application information.

The architecture slide also showed AWS infrastructure including Amazon ECS on Fargate, an Application Load Balancer and NAT gateways. The example made it clear that a useful agent application involves more than a model and a prompt; access, storage, execution and monitoring matter too. Free-tier eligibility and overall cost depend on the actual resources and usage.

#### Open Q&A and interactive quiz

- The extended Q&A gave students space to raise technical questions and discuss learning paths and career preparation with mentors.
- Hearing questions from students at different universities revealed how much their challenges and goals had in common.
- A lively quiz at the end helped participants revisit the morning's topics and general AWS knowledge.
- The organizers also introduced the upcoming AWS Student Community Day Vietnam 2026.

### Key Takeaways

#### Use agent capabilities as a design checklist

Runtime, identity, memory and observability provide a useful way to reason about an agent system. A project can select tools for these needs according to its requirements rather than assuming one framework must provide everything.

#### Combine learning with practical feedback

Company examples, an architecture demo, Q&A and the quiz made the material easier to connect to real work. Building a small application and asking others to review it can expose questions that theory alone may not reveal.

### Applying to Work

- Sketch the runtime, access, memory and observability needs of an AI feature before choosing its components.
- Experiment with a small agent using a tool such as web search, while keeping permissions and sensitive information controlled.
- Add traces or logs to understand failures and review application behavior.
- Check free-tier conditions and estimate the cost of every resource before deploying a student project.
- Use mentor feedback, documentation and hands-on practice to refine my Cloud learning roadmap.

### Event Experience

Cloud Mastery connected practical AI examples with the questions students have about building a career in technology. The AgentCore overview and chatbot demo helped me see how individual services and tools fit into a larger application.

#### Learning through open discussion

- The extended Q&A made the event an interactive conversation shaped by students' questions.
- Listening to peers from different universities broadened my view of common technical obstacles and ways to prepare for a career.
- The quiz and the preview of AWS Student Community Day added to my motivation to keep building and participating in the FCAJ community.

### Some Event Photos

![Participants at Cloud Mastery on November 14](/images/4-Event/4-meetup-14-11-1.jpg)

*Participants at Cloud Mastery on November 14.*

![AgentCore Gateway authorization presentation](/images/4-Event/4-meetup-14-11-2.jpg)

*The presentation on authorization with AgentCore Gateway and Identity.*

![AgentCore short-term and long-term memory presentation](/images/4-Event/4-meetup-14-11-3.jpg)

*The AgentCore Memory overview.*

![Chatbot application architecture on AWS](/images/4-Event/4-meetup-14-11-4.jpg)

*The chatbot application's proposed AWS architecture.*

> Cloud Mastery gave me a practical way to think about AI agent architecture and reinforced the value of building, asking questions and learning with a community.

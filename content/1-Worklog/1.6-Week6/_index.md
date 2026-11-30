---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Reserve time for TINA application-flow work.
* Continue DynamoDB and study Route 53, CloudFront and Lambda.

### Tasks to be carried out this week:

The TINA references below use the repository’s first snapshot, dated October 31, 2026, and do not establish what was done on the earlier dates.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Define a self-hosted meeting assistant that joins meetings and transcribes speech.<br>- Practice selected DynamoDB lab steps for tables and items. | 2026-10-19 | 2026-10-19 | [DynamoDB lab](https://000060.awsfcaj.com/)<br>[TINA initial README](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/README.md) |
| Tuesday | - Map requests from the Terminal through the gateway to the meeting API.<br>- Introduce DNS with Route 53 and content delivery with CloudFront. | 2026-10-20 | 2026-10-20 | [Route 53 lab](https://000010.awsfcaj.com/)<br>[CloudFront lab](https://000094.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Wednesday | - Map the meeting bot, transcription service and stored transcript segments.<br>- Review selected Route 53 and CloudFront lab steps and the request flow. | 2026-10-21 | 2026-10-21 | [Route 53 lab](https://000010.awsfcaj.com/)<br>[CloudFront lab](https://000094.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Thursday | - Identify the meeting API’s PostgreSQL, object storage and Redis connections.<br>- Learn serverless concepts, Lambda functions, triggers and common use cases. | 2026-10-22 | 2026-10-22 | [Lambda lab](https://000022.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |
| Friday | - Trace how the gateway connects the Terminal to the agent API and meeting API.<br>- Follow selected Lambda lab sections and review the function's event flow. | 2026-10-23 | 2026-10-23 | [Lambda lab](https://000022.awsfcaj.com/)<br>[TINA initial architecture](https://github.com/poor-frog/TINA/blob/4e82a0c089e40bf73f7c00c0bf89de71d70c2e8e/docs/views/containers.mmd) |

### Week 6 Achievements:

* Outline the TINA meeting assistant flow, including the gateway, meeting bot, transcription and storage connections.
* Practice DynamoDB table and item basics and describe Route 53, CloudFront and Lambda request flows.

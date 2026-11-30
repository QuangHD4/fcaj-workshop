---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Continue local TINA development throughout the week.
* Review Kiro and availability, then study CI/CD, IaC, ECS and ECR.

### Tasks to be carried out this week:

TINA entries identify repository activity by the named contributors. The commits do not establish individual participation.

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Continue exploring Kiro features and how to review its suggestions.<br>- Revisit Multi-AZ availability, failure isolation and recovery. | 2026-11-02 | 2026-11-02 | [Kiro documentation](https://kiro.dev/docs/)<br>[Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)<br>[TINA setup commit](https://github.com/poor-frog/TINA/commit/5c5c930375659499cd79253623856139c990bc7d) |
| Tuesday | - Introduce CI/CD stages and the purpose of automated delivery.<br>- Introduce infrastructure as code and CloudFormation templates. | 2026-11-03 | 2026-11-03 | [CI/CD lab](https://000017.awsfcaj.com/)<br>[CloudFormation lab](https://000037.awsfcaj.com/)<br>[TINA Knowledge commit](https://github.com/poor-frog/TINA/commit/2c6affab1bd8f3eaae54ef1a19c84ef5b047c15c) |
| Wednesday | - Review selected pipeline lab steps and identify source, build and deployment stages.<br>- Review a small CloudFormation template and selected lab steps. | 2026-11-04 | 2026-11-04 | [CI/CD lab](https://000017.awsfcaj.com/)<br>[CloudFormation lab](https://000037.awsfcaj.com/)<br>[TINA transcript commit](https://github.com/poor-frog/TINA/commit/e3e919ef12b7e35735b04c971b911cf28eba66d8) |
| Thursday | - (Project TINA) Test live transcript feature for local deployment (done by other team members), inspect transcript storage, and plan discussion review feature <br>- Introduce ECS clusters, task definitions and services.<br>- Introduce ECR as a container image registry. | 2026-11-05 | 2026-11-05 | [ECS and ECR lab](https://000016.awsfcaj.com/)<br>[TINA ASR commit](https://github.com/poor-frog/TINA/commit/0c7efb1b03d364c9681626538093e6e578dcb645) |
| Friday | - (Project TINA) Add the discussion-review backend and meeting views, with a local model-backed smoke test.<br>- Walk through selected ECS deployment lab sections.<br>- Review the lab's image-to-ECR steps and their relationship to ECS. | 2026-11-06 | 2026-11-06 | [ECS and ECR lab](https://000016.awsfcaj.com/)<br>[TINA review backend](https://github.com/poor-frog/TINA/commit/b2ca5692e76f5279826df6d7d7bad86131d3d8f6)<br>[meeting views](https://github.com/poor-frog/TINA/commit/1d1c8d963df8c87ea88164c0e066185f6b2ed022)<br>[local smoke test](https://github.com/poor-frog/TINA/commit/d1a8006ba3da4f34f9e56c1bcf9136c43440e34a) |

### Week 8 Achievements:

* Review Kiro and availability concepts, and outline CI/CD, CloudFormation, ECS and ECR workflows.
* Review TINA transcript storage and prepare discussion-review features, including the backend, meeting views and a local smoke test.

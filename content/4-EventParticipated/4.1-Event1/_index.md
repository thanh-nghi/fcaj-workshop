---
title: "AWS Cloud and AI Day Hanoi 2026"
date: 2026-11-13
weight: 1
chapter: false
pre: " <b>4.1.</b> "
---

| Event detail | Information |
|---|---|
| Date | Tuesday, 29 September 2026 |
| Main conference | JW Marriott Hotel Hanoi |
| My role | Attendee (Ho Chi Minh City Watch Party) |

## Event overview

AWS Cloud and AI Day Hanoi 2026 gathered cloud engineers, enterprise customers, and community builders across more than 30 technical sessions, startup showcases, and expo booths. The full-day agenda opened at 07:30 with a 09:00 keynote featuring Amazon CTO Dr. Werner Vogels, Katalon's Mai Le, and Techcombank CEO Jens Lottner, followed by deep-dive tracks from 11:00 to 17:00. Joining from the Ho Chi Minh City watch party, I followed sessions covering internal developer platforms on Amazon EKS (such as VPBank's case study) and the practical realities of moving agentic AI from prototype to production.

{{< event-photo file="cloud_day_1.jpg" alt="Group photo in the watch-party room with conference video on the screens" caption="Joining the Ho Chi Minh City watch party alongside fellow FCAJ attendees." >}}

## Key takeaways

### Tracing an outage from gateway to database

One of the clearest demonstrations was GoTymeX's login incident walkthrough. What initially surfaced as an HTTP 5xx spike at the API gateway turned out to be a downstream bottleneck: by correlating metrics, logs, traces, and recent deployments, the team pinpointed a query blocked on a metadata lock in an Aurora MySQL reader. Requests backed up across upstream services until timeouts cascaded.

I found the human-in-the-loop boundary especially practical: AWS DevOps Agent operated with read-only permissions to gather evidence, while an engineer still had to approve any state-changing action such as terminating a query. Over six months of incident data, GoTymeX reported that median time from alert to first likely cause dropped from 34.5 minutes to 10 minutes—giving responders a concrete starting point much faster.

{{< event-photo file="cloud_day_2.jpg" alt="GoTyme incident investigation slide shown on the watch-party screens" caption="GoTymeX's incident walkthrough tracing gateway 5xx errors down to an Aurora MySQL metadata lock." >}}

### Confirming which IAM identity a workload actually assumes

From Kha Van's conference recap on Amazon EKS Pod Identity, a subtle operational lesson stood out: binding a Kubernetes service account to an IAM role does not guarantee the application uses that role if an environment variable or earlier credential provider in the AWS SDK chain takes precedence. When debugging access-denied errors, verifying the active caller identity from inside the running workload immediately separates a missing IAM policy from a misconfigured credential chain.

### Thinking beyond the AI demo

Another recurring theme was what happens after a prototype works once. Productionizing AI agents requires clear ownership, explicit permission boundaries, and auditable action logs. Similarly, infrastructure choices—such as using AWS Direct Connect in Hanoi for private connectivity or Hanoi Local Zone to place compute closer to end users—must be driven by latency targets, data residency constraints, and what the team can reliably maintain.

## Applying this to Ownword

As an AI student, it is easy to focus on model quality and overlook operational visibility. In Ownword, if a learner hits a sign-in failure or cannot save a word to WordBoard, structured logging should capture the failing step, timestamp, and component without ever leaking tokens or user text. That single habit makes it clear whether to inspect Cognito authentication, the API layer, or RDS storage first.

{{< event-photo file="cloud_day_3.jpg" alt="Conference badge showing Le Phan Thanh Nghi and FPT University" caption="My attendance badge for AWS Cloud and AI Day Hanoi 2026." >}}

## References

- [Conference overview](https://aws.amazon.com/events/cloud-day-hanoi/)
- [Official agenda](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [GoTymeX engineering write-up](https://www.linkedin.com/pulse/gotymexs-aiops-agent-diagnoses-incidents-35x-faster-aws-drkkc)
- [Conference recap](https://builder.aws.com/content/3KMpKxUhRFeSlclpmwu5ZxBQBYL/aws-cloud-and-ai-day-hanoi-2026-building-for-the-next-phase-of-cloud-and-ai)
- [Amazon EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

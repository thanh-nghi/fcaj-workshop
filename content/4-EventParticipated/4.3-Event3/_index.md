---
title: "Fireside Chat with Dr. Werner Vogels"
date: 2026-11-13
weight: 3
chapter: false
pre: " <b>4.3.</b> "
---

| Event detail | Information |
|---|---|
| Event theme | Navigating the Future of Cloud & AI in Vietnam |
| Date | Friday, 2 October 2026 |
| Location | Ho Chi Minh City |
| Guest | Dr. Werner Vogels, Chief Technology Officer at Amazon |
| My role | Attendee |

## Event overview

At the First Cloud AI Journey fireside chat, Dr. Werner Vogels reflected on real database outages at Amazon, designing for continuous availability, pay-as-you-go cloud economics, and what engineering accountability looks like when AI writes part of our code. What resonated most with me was his consistent framing: start from the exact friction experienced by users or operators, and let that dictate the architecture rather than the other way around.

{{< event-photo file="fireside_1.jpg" alt="First Cloud AI Journey opening slide showing the event title and 2 October 2026" caption="Opening slide from the 2 October fireside chat." >}}

## Key takeaways

### Let access patterns drive data storage choices

Following a peak shopping-season outage, Amazon audited what its services were actually asking the database to do. Most traffic consisted of straightforward key lookups—such as retrieving a shopping cart by its ID—rather than complex relational joins. That insight led to Dynamo, Amazon's distributed key-value store that later influenced Amazon DynamoDB, prioritizing high availability and using object versioning to reconcile conflicting writes. My takeaway is to map out dominant read and write paths before picking a database, and to explicitly define how the app behaves on stale reads or retried writes.

### Track tail latency and rehearse failures with GameDays

Two operational habits stood out for verifying system health in practice:
- **Measure tail latency, not just averages:** If P99.9 latency sits at two seconds, 99.9% of requests finish within two seconds while the slowest tail still waits longer—a bottleneck that healthy medians completely hide.
- **Run GameDays:** Intentionally inject controlled failures to verify that monitoring alerts, failover paths, and recovery runbooks actually work together. Recording when an alert fires, who responds, and which user flows recover turns theory into repeatable muscle memory.

### Tie reliability investments to real user workflows

Discussing pay-as-you-go cloud pricing, Dr. Vogels emphasized evaluating every architectural addition by the concrete value it buys. Extra redundancy or capacity makes sense when it protects a critical user journey; for an early pilot, estimating monthly spend and testing backup recovery first prevents over-engineering.

{{< event-photo file="fireside_2.jpg" alt="Dr. Werner Vogels speaking with the host during the fireside chat" caption="Dr. Werner Vogels sharing engineering lessons during the fireside chat." >}}

### Retain engineering ownership when coding with AI

Dr. Vogels's "Renaissance developer" ideal pairs deep technical rigor with curiosity, systems thinking, and clear communication. In practical terms, using AI tools does not reduce the engineer's responsibility: if AI drafts part of an authentication flow, the developer must still understand session lifecycles, audit IAM or role permissions, and test both happy paths and failure cases.

## Applying this to Ownword

In Ownword, learners immediately feel latency during sign-in, concept search, or WordBoard reloads. Timing each step individually ensures a fast overall average never masks a sluggish API call. On the recovery side, I would test with a staging account to confirm that a failed Bedrock or OpenRouter lookup displays a clear retry prompt while keeping previously saved WordBoard entries intact.

{{< event-photo file="fireside_3.jpg" alt="Group photo with other attendees at the First Cloud AI Journey event" caption="With my teammates at the First Cloud AI Journey fireside chat." >}}

## References

- [AWS Builder Center event recap](https://builder.aws.com/content/3KBSLeKsdkk6uMUPq7d9Xxa5jbS/the-invariable-lessons-of-tech-and-humanity-key-takeaways-from-amazon-cto-werner-vogels)
- [Amazon's Dynamo paper](https://www.amazon.science/publications/dynamo-amazons-highly-available-key-value-store)
- [Werner Vogels on the Renaissance developer](https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html)

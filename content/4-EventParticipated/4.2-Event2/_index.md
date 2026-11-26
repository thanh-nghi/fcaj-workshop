---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
date: 2026-11-13
weight: 2
chapter: false
pre: " <b>4.2.</b> "
---

| Event detail | Information |
|---|---|
| Date | Saturday, 26 September 2026 |
| Venue | Bitexco Financial Tower, 2 Hải Triều, Ho Chi Minh City |
| My role | Attendee |

## Event program

The Buildrathon kickoff introduced the competition goals, evaluation criteria, and an overview of generative AI on AWS before moving into a career panel and a hands-on AI agent exercise.

| Local time | Topic |
|---|---|
| 09:00–09:30 | Challenge briefing, judging criteria, and introduction to AWS & generative AI |
| 09:30–09:45 | Networking and participant introductions |
| 09:45–10:30 | Cloud and AI career talk with industry practitioners |
| 10:30–10:45 | Q&A on AWS, generative AI, certifications, and the challenge |
| 10:45–11:15 | Practical AI agent exercise: prompts, knowledge bases, and retrieval |
| 11:15–11:20 | Closing remarks and learning resources |

{{< event-photo file="cmc.jpg" alt="Group photo next to CMC Global and First Cloud AI Journey signage" caption="Group photo at the Buildrathon kickoff at Bitexco Financial Tower." >}}

## Key takeaways

### Scope an agent task so it can be judged objectively

Reviewing the judging criteria changed how I think about short technical demos. Rather than building an open-ended assistant, it is far more effective to scope a focused task—such as answering support questions from a curated document set—and demonstrate both a grounded answer with its supporting passage and how the agent behaves when a question falls outside the source material.

### Separate prompt instructions, retrieval, and tool permissions

The hands-on segment broke an agent workflow into three distinct responsibilities:
- **Prompting** sets the role, constraints, and expected output format.
- **Knowledge bases (RAG)** supply verifiable context retrieved from documents.
- **Tools** let the agent execute actions when permitted.

Keeping these layers separate matters for safety: answering a policy question only requires read-only retrieval, whereas modifying a record requires explicit authorization checks before any tool runs.

### Test failure modes when evidence is weak or missing

To evaluate an agent properly, I would test three cases in sequence: a straightforward question covered by the documents, an ambiguous request that requires clarification, and an out-of-scope question where the agent should decline to guess. If the agent has write tools, I would also verify that read-only prompts never trigger unintended state changes.

### Frame engineering decisions around user outcomes

During the career talk and Q&A, speakers emphasized explaining technical work from the user's perspective. In an interview or project review, starting with the concrete user friction, walking through one deliberate design choice, and backing it up with a reproducible test communicates far more clearly than listing tools.

## Applying this to Ownword

For an Ownword walkthrough, I would test the core happy path—searching a concept, saving a word, and reopening it in WordBoard—alongside edge cases like an empty search result or saving a duplicate entry. If we later add Q&A over curated study materials, I would benchmark when the model cites an actual passage versus when it hallucinates before deciding whether to introduce retrieval.

## References

- [Organizer's agenda](https://luma.com/8fe9vvps)
- [Event date listing](https://allai.events/event/buildrathon-kickoff-code-the-future-with-cmc-global)
- [How Amazon Bedrock Knowledge Bases works](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html)

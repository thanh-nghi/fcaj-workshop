---
title: "Self-evaluation"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

During my First Cloud AI Journey internship (14/09/2026 – 13/12/2026), I worked with my team to build **Ownword**, a web application that helps English learners turn passive vocabulary into words they can actively recall and use. As an Artificial Intelligence student at FPT University, my main responsibilities in the project were **Frontend development** and **AI prompt engineering**, while also learning how our application runs and scales on AWS as documented in the [Ownword workshop](../5-workshop/).

Looking back at the past three months, working under tight timelines pushed me to learn quickly and take ownership of the features I built. At the same time, it clearly exposed areas where I still need to grow, especially in reading and writing technical documentation and coordinating more smoothly within a team.

## Self-assessment

| No. | Criterion | What I assessed | Good | Fair | Average |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Work ethic and commitment | Staying focused, putting in steady effort, and pushing through tough tasks | ✅ | ⬜ | ⬜ |
| 2 | Initiative | Proactively picking up tasks, experimenting with prompts, and spotting UI issues early | ✅ | ⬜ | ⬜ |
| 3 | Frontend implementation | Building responsive screens and user flows for Ownword | ✅ | ⬜ | ⬜ |
| 4 | AI prompt design | Iterating on prompts to make vocabulary lookup and practice outputs more useful | ✅ | ⬜ | ⬜ |
| 5 | Problem-solving under pressure | Investigating bugs quickly when features broke during testing and demos | ✅ | ⬜ | ⬜ |
| 6 | Responding to mentor feedback | Listening to reviews and turning comments into product fixes | ✅ | ⬜ | ⬜ |
| 7 | Meeting deadlines | Delivering assigned frontend and prompt updates on time | ✅ | ⬜ | ⬜ |
| 8 | Understanding AWS fundamentals | Grasping how AWS services support our web app and AI requests | ⬜ | ✅ | ⬜ |
| 9 | Reading technical documentation | Navigating AWS docs and library references accurately without rushing | ⬜ | ✅ | ⬜ |
| 10 | Writing documentation | Recording design choices, setup notes, and prompt changes clearly for others | ⬜ | ⬜ | ✅ |
| 11 | Teamwork and coordination | Syncing early with teammates, sharing context, and aligning interfaces smoothly | ⬜ | ⬜ | ✅ |
| 12 | End-to-end testing habits | Checking edge cases across frontend states before handoff | ⬜ | ✅ | ⬜ |

## My contributions to Ownword

- **Frontend user experience:** I built and refined the user-facing screens of Ownword so learners can describe an idea, review suggested words, save them to WordBoard, and go through practice flows smoothly. Working closely on the interface taught me how small layout or state issues can disrupt a learner's focus.
- **AI prompt engineering:** I designed and iterated on the prompts powering Ownword's AI features so responses stayed relevant, structured, and easy for the frontend to render. Adjusting prompt instructions and output constraints required constant testing against real learner inputs rather than idealized examples.
- **Resolving request bottlenecks and user quota exhaustion:** One of the toughest bugs I had to tackle happened early in testing, when initial requests piled up, became bottlenecked, and quickly burned through user quota. Tracing how the frontend triggered calls alongside how prompts were structured helped us reduce unnecessary requests, handle loading and error states more gracefully, and prevent users from hitting quota limits unexpectedly.

## What I need to improve

- **Reading and writing technical documentation:** When facing a new AWS service or library, I sometimes skim documentation too quickly and jump straight into trial-and-error, which wastes time when a detail is already explained in the docs. On the writing side, I need to document my frontend changes, prompt iterations, and assumptions much more clearly so teammates do not have to guess how something works.
- **Teamwork and communication:** While I am comfortable taking initiative and working hard on my own tasks, I realized that moving fast independently is not enough in a group project. There were moments where I could have synced earlier with backend and infrastructure teammates before making frontend or prompt assumptions. Going forward, I want to communicate blockers, interface changes, and progress more proactively so the whole team stays aligned.
- **Deepening cloud awareness alongside AI:** Because my main focus was on the frontend and AI prompts, I want to keep strengthening my hands-on AWS knowledge so I can collaborate even more effectively with cloud engineers when debugging full-stack issues.

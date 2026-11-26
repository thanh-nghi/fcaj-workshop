---
title: "Self-evaluation"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

During my First Cloud AI Journey internship (14/09/2026 – 13/12/2026), my team and I built **Ownword**, a vocabulary learning application tailored for English learners who recognize words passively when reading but struggle to recall and use them actively. Learners can describe an idea to search for the right word, save entries to WordBoard, and reinforce recall through spaced practice. Coming from an AI background at FPT University, I focused on shaping the vocabulary and practice experience while also getting hands-on with deploying and verifying our pilot on AWS.

The [Ownword workshop](../5-workshop/) documents our deployment architecture—running the application on Amazon Lightsail backed by a private Amazon RDS instance. My AWS responsibilities centered on configuring Google sign-in via Amazon Cognito and validating automated backup notifications. Whenever live AWS behavior diverged from lab instructions, our team debugged the service behavior together rather than guessing.

## Self-assessment matrix

| No. | Criterion | What I assessed | Good | Fair | Average |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Share of the work | Ownership of assigned tasks and follow-through to completion | ✅ | ⬜ | ⬜ |
| 2 | Impact of my work | Tangible improvements brought to Ownword and team workflow | ✅ | ⬜ | ⬜ |
| 3 | Initiative | Spotting UX or technical gaps early and proposing practical fixes | ⬜ | ✅ | ⬜ |
| 4 | Teamwork | Keeping teammates aligned, listening to feedback, and pitching in | ✅ | ⬜ | ⬜ |
| 5 | Learning efficiency | Managing time when blocked and knowing when to ask for help | ⬜ | ✅ | ⬜ |
| 6 | Responding to feedback | Turning peer and mentor reviews into concrete improvements | ✅ | ⬜ | ⬜ |
| 7 | Understanding AWS basics | Explaining core AWS services clearly and choosing when to apply them | ✅ | ⬜ | ⬜ |
| 8 | Applying AWS to Ownword | Matching cloud services to actual project constraints and scale | ⬜ | ✅ | ⬜ |
| 9 | Meeting deadlines | Delivering commitments on schedule and flagging blockers early | ✅ | ⬜ | ⬜ |
| 10 | Prioritizing work | Focusing effort on what unblocked the team most | ✅ | ⬜ | ⬜ |
| 11 | Consistency | Maintaining steady weekly progress and accurate worklogs | ✅ | ⬜ | ⬜ |
| 12 | Quality of work | Pre-handoff verification and minimizing rework for teammates | ⬜ | ✅ | ⬜ |

## Key contributions to Ownword

Working closely with my teammates, I translated learner pain points into concrete product behaviors, iterated on implementation with Codex, and tested our AWS pilot end-to-end:

- **Vocabulary & WordBoard UX:** I noticed that manually added words initially appeared with blank definitions on WordBoard and in flashcards. I proposed saving the word immediately for responsiveness while populating its definition asynchronously in the background. I also suggested displaying Vietnamese meanings in the initial suggestion list and scaling down the pronunciation button on WordBoard cards for cleaner layout balance.
- **Practice & Flashcard Mechanics:** I defined keyboard shortcuts and mobile touch-to-flip interactions for Quick Review, and caught a bug where the first-letter hint rendered before the learner requested it. For sentence-writing practice, I advocated letting learners write freely on any contextually valid topic—leading the team to remove the rigid preset topic from the grading payload.
- **AWS Identity & Backup Verification:** I configured Google as an identity provider in Amazon Cognito, ran the account-linking deployment via AWS CloudShell, and verified that signing in with Google preserved access to the learner's existing WordBoard. I also executed the Amazon S3 backup setup, applied the KMS permission fix for our operator alert SNS topic, and confirmed test alerts arrived in my inbox.

## Areas I want to improve

- **Cost awareness earlier in design:** I overlooked several straightforward opportunities to trim AWS expenses, which my teammates caught in time. Going forward, I want to estimate and compare service costs while architecture choices are still fluid.
- **Structured cloud troubleshooting:** Early in the internship, diagnosing AWS issues (such as missing IAM permissions) took longer than it should have. I have improved at narrowing down root causes, but I need to log each diagnostic step more systematically so I never re-test the same hypothesis twice.
- **Evaluating services before adopting them:** Whenever I learned a new AWS service, I was eager to plug it into Ownword right away—sometimes realizing later it was over-engineered for our actual workload. Next time, I will benchmark alternatives against real app requirements before integrating anything new.
- **Thorough pre-handoff checks:** Even while aiming for clean Git commits and readable code, a few of my changes introduced regressions that teammates had to clean up. Before merging or handing off work, I need to run stricter self-reviews and clearly document any setup or testing impact.

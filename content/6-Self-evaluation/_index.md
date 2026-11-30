---
title: "Self-evaluation"
date: 2026-11-13
weight: 6
chapter: false
pre: " <b>6.</b> "
---

During my First Cloud AI Journey internship, my team and I built Ownword for English learners who recognize words they rarely use. Learners can search for a word by describing an idea, save it to WordBoard, and practice recalling it later. I helped decide how vocabulary and practice should work and helped set up the pilot on AWS.

The [Ownword workshop](../5-workshop/) walks through the setup we used, with Lightsail running the app and a private RDS database storing learner data. My work included setting up Google sign-in through Cognito and checking that the backup alert reached the operator. When a lab instruction didn't match what we saw, my teammates and I checked how the service behaved and worked through the problem together.

## My ratings

| No. | Criterion | What I assessed | Good | Fair | Average |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | Technical knowledge | Understanding the AWS services used in Ownword (Lightsail, RDS, Cognito, S3, CloudWatch, SNS, KMS, Bedrock) and picking services that fit both the workload and budget | ⬜ | ✅ | ⬜ |
| 2 | Self-learning & research | Completing the Cloud Journey labs, researching AWS documentation when console behavior differed, and comparing existing language-learning apps to shape Ownword | ✅ | ⬜ | ⬜ |
| 3 | Proactiveness at work | Spotting missing definitions on manual word entry, reporting the early first-letter hint bug, and proposing UI and practice improvements on Ownword | ⬜ | ✅ | ⬜ |
| 4 | Discipline & compliance | Following internship guidelines, keeping steady weekly progress, updating my worklog consistently, and meeting milestones on time | ✅ | ⬜ | ⬜ |
| 5 | Communication skills | Sharing ideas clearly with my mentor, FCAJ admins, and teammates, acting on feedback, and flagging changes that affect how the team runs or tests the app | ✅ | ⬜ | ⬜ |
| 6 | Teamwork | Collaborating closely with Gi Group teammates, listening to cost-optimization feedback, and debugging AWS infrastructure issues together | ✅ | ⬜ | ⬜ |
| 7 | Problem-solving ability | Resolving practical issues such as missing IAM permissions, the KMS key policy for SNS backup alerts, and Cognito Google account linking, while still working on narrowing down root causes faster | ⬜ | ✅ | ⬜ |
| 8 | Contribution to the Workshop | Shaping Ownword's vocabulary and practice flows, setting up Cognito Google sign-in, S3 backups, and KMS/SNS alerts, and assembling the bilingual workshop report | ✅ | ⬜ | ⬜ |

## My contribution to Ownword

My teammates and I discussed what learners needed from Ownword. I worked out how the vocabulary and practice features should behave, built and revised them, and helped set up and test the AWS pilot.

On the vocabulary side, I noticed that words added by hand had blank definitions on WordBoard and in flashcards, so I asked for the app to save the word right away and fill in the definition in the background. I also proposed showing Vietnamese meanings in the first set of suggestions and making the pronunciation button smaller on WordBoard cards.

For practice and flashcards, I specified keyboard and touch controls for Quick Review and reported a first-letter hint that appeared before the learner asked for it. In sentence practice, learners needed to be free to choose any topic where the word fits, which led to removing the preset topic from the information sent to the grader.

On AWS, I configured Google as a sign-in provider in Amazon Cognito, ran the account-linking deployment in AWS CloudShell, and verified that Google sign-in opened the learner's existing WordBoard. I also ran the S3 backup setup, applied the KMS fix for the operator alert topic, and confirmed that the test notification reached my inbox after the fix.

## Needs improvement

- I missed several major ways to cut AWS costs. My teammates caught most of them and helped us avoid a more expensive setup, so going forward I need to compare costs earlier while the design is still easy to change.
- Early in the internship, troubleshooting AWS infrastructure took me too long. Working through problems like missing IAM permissions helped me narrow down causes faster, though I still want to record what I tried more carefully so I do not repeat the same checks.
- Whenever I learned a new AWS service, I tended to try it on Ownword right away. Some early choices turned out to be a poor fit and had to be replaced once I understood the project and the alternatives better. Next time, I should compare options against what the app needs before adding a service.
- Even when I tried to keep our Git history tidy and write readable code, some of my changes still caused issues that left my teammates with extra work. Before handing off changes, I need to review them more carefully and explain anything that affects how the team runs or tests the app.

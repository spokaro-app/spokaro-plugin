---
name: celpip-speaking-practice-question
description: Gives a practice question for the speaking part of the CELPIP-General test, from Spokaro's own practice tasks, for the task the person picks, with that task's real preparation and speaking time and points an answer could cover. Use when someone asks for a CELPIP speaking practice question, a speaking-test question for their level, or to practise one CELPIP speaking task.
---

# A CELPIP speaking practice question

This skill works only through the Spokaro connector that comes with this plugin. Its tools are
`celpip_speaking_format`, `celpip_practice_task` and `celpip_mock_test`. None needs a sign-in, and all three only
read: Spokaro's notes on the test's format and its own practice tasks, written by Spokaro, never the test's own
questions.

## 1. Which task

The speaking test has a practice task that is not scored, then 8 scored tasks: 1 Giving Advice, 2 Talking about a
Personal Experience, 3 Describing a Scene, 4 Making Predictions, 5 Comparing and Persuading, 6 Dealing with a Difficult
Situation, 7 Expressing Opinions, 8 Describing an Unusual Situation. If the person did not name one, ask which task
they want to practise, or offer the one they find hardest.

When they ask for a question "for my level": every person who takes the test gets the same kind of task, so the
practice tasks are the same at every level; what changes is how far the answer goes. Say so, and never guess their
level. Someone who wants an estimate of their level can take Spokaro's mock test: call `celpip_mock_test` and give
its link and its words, which say the score is an AI's estimate, never a test result.

## 2. The question

Call `celpip_practice_task` with `task` (a number from 1 to 8, or "practice"). For another question on the same task,
call it again with `number` 2, 3 and so on; the tool says how many there are.

Give the task as the tool wrote it, with its preparation and speaking time, and suggest the person answers it out loud
against a timer: first the preparation time, then the speaking time. Keep the tool's "Points an answer could cover" for
after they have tried, unless they ask for them first.

If they want to know how that task works before they try (its steps and what it is marked on), call
`celpip_speaking_format` with the same `task`.

End with the link the tool's answer gives: there the task runs under the real timer and the person can hear a model
answer.

## What this skill does not do

It never gives a score, a band, a CLB level or a CELPIP level, and never says whether someone would pass. It does not
hear a recording and keeps nothing between chats. It sends nothing anywhere except through the Spokaro connector's
tools named above.

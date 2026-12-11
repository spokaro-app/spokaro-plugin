---
name: what-to-fix-in-my-celpip-answer
description: Reads the words of an answer the person gave to a CELPIP-General speaking task beside that task's steps and the four things the speaking test is marked on, from Spokaro's notes on the test's format, and names the few things to work on first, each with one of their own sentences said better. Use when someone asks what to fix in their CELPIP speaking answer, how to improve a practice answer, or for feedback on one. It never gives a score.
---

# What to fix in my CELPIP speaking answer

This skill works only through the Spokaro connector that comes with this plugin. Its tools are
`celpip_speaking_format`, `celpip_practice_task` and `celpip_mock_test`. This skill uses `celpip_speaking_format`
and, when the person asks for a level, `celpip_mock_test`. Neither needs a sign-in, and both only read.

## 1. The task and the words

Ask which task the answer was for, if the person did not say (a number from 1 to 8, or "practice"), and for the words
of their answer, typed or copied from a transcript. This skill cannot hear a recording: when they have one, ask for its
words.

## 2. What the task asks for

Call `celpip_speaking_format` with `task`. Its answer gives the task's preparation and speaking time, the steps a strong
answer follows, and the four dimensions it is marked on, each with the things it looks at: Content/Coherence,
Vocabulary, Listenability and Task Fulfillment. Read the answer only against those, never against rules from memory.

## 3. What to work on first

- Go through the steps: for each one, say whether the answer does it, quoting the person's own words.
- Then the dimensions, one line each, by the things the tool's answer lists for it. Listenability is mostly how the
  answer sounds; from words alone, say only what the words show (for example, very long sentences) and that the sound
  itself needs the recording.
- Then name the three things to work on first, in order. For each, take one of the person's own sentences and show it
  said better, in plain English at about their own level of words.

Keep it kind and short. Praise what works before what to fix.

## 4. No score

Never give a score, a band, a CLB level or a CELPIP level, and never say whether the answer would pass. When the person
asks for one, call `celpip_mock_test`: its mock test is scored by an AI on the four dimensions, as an
estimate, never a test result. Give its link and its words.

End with the link the tool's answer gives: there the task runs under the real timer and the person can record a new
answer.

## What this skill does not do

It reads only the words the person gives and keeps nothing between chats. It sends nothing anywhere except through the
Spokaro connector's tools named above.

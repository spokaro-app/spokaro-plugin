# Spokaro

Two skills for practising the speaking part of the CELPIP-General test with [Spokaro](https://spokaro.com), answered
from Spokaro's own practice tasks and its notes on the test's format:

- **A CELPIP speaking practice question**: a practice task for the task you choose, with that task's real preparation
  and speaking time, and points an answer could cover once you have tried it.
- **What to fix in my CELPIP answer**: the words of an answer you gave, read beside that task's steps and the four
  things the test is marked on, and the three things to work on first, each with one of your own sentences said better.

Neither gives a score. For an estimate of your level, Spokaro's mock test is scored by an AI, as an estimate,
never a test result.

Try: "Give me a CELPIP speaking practice question for Task 5", "Another one for Task 5", "Here is my Task 1 answer:
what should I fix first?"

## What it runs, sends and fetches

The plugin is the two skills and a reference to Spokaro's connector, `https://spokaro.com/api/mcp/`. Nothing else runs
and nothing is sent anywhere else. The skills use the connector's three tools:

- `celpip_speaking_format`: how the speaking test works, or one `task`: its timing, the steps a strong answer follows
  and what it is marked on.
- `celpip_practice_task`: one of Spokaro's own practice tasks for a `task` (the `number` picks another one), written
  by Spokaro, never the test's own questions.
- `celpip_mock_test`: the link to the mock test and the practice room.

All three only read. There is no sign-in and no account. The skills send the connector only a task's number (and which
practice task); your answer stays in your chat with Claude. The connector keeps one line per call (the time, the tool,
whether it answered, the name the app gives itself, and whether it was one of our own checks) for 90 days, and never
your question or your answer (https://spokaro.com/privacy/).

## Install in Claude Code

```
/plugin marketplace add spokaro-app/spokaro-plugin
/plugin install spokaro@spokaro
```

Help: hello@spokaro.com · https://spokaro.com/contact/ · Privacy: https://spokaro.com/privacy/ · Terms:
https://spokaro.com/terms/

Spokaro is not affiliated with or endorsed by Paragon Testing Enterprises. CELPIP is a trademark of Paragon Testing Enterprises.

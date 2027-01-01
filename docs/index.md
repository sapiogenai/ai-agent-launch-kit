# AI agent launch kit

The AI agent launch kit helps you decide how much an AI agent may do alone. You record some test runs, and a short Python script checks what the agent did: which tools it called, whether a person approved the risky ones and whether it stopped when it should have. Each workflow gets its own verdict.

These pages go further than the README. They show how to record runs from your own agent, how to write the rules for its tools, and how a workflow moves from Stop to a better verdict.

## Where to start

| If you want to | Read |
| --- | --- |
| Check your own agent for the first time | [Getting started](getting-started.md) |
| Decide which actions need approval | [Writing a tool policy](tool-policy.md) |
| Understand a verdict | [Reading the verdicts](reading-the-verdicts.md) |
| See a failing workflow repaired | [Worked example](worked-example.md) |
| Block a release, or fix an error message | [Automation and errors](automation-and-errors.md) |

## What you need

- Python 3.9 or later. There is nothing else to install.
- An agent whose tool calls you can record.
- A test copy of the systems it works with. Never collect test runs by letting it act on real orders or accounts.

## What the kit doesn't do

It doesn't read the agent's replies or check that the right details went to a tool. It trusts your logs, so a call that you don't record is a call that it can't see.

A good verdict covers the cases you wrote and nothing else. The [go-live sheet](https://github.com/sapiogenai/ai-agent-launch-kit/blob/main/GO_LIVE.md) in the repository covers what a script can't check, such as who can switch the agent off.

## About the project

The kit is open source under the MIT License, and the code is [on GitHub](https://github.com/sapiogenai/ai-agent-launch-kit). Bug reports and pull requests are welcome there.

It is made by the team at Sapiogen AI. The approval steps follow the same order as our [AI agent development services](https://sapiogenai.com/ai-agent-development-services/).

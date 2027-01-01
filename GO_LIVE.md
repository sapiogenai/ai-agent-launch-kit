# Go-live sheet for an AI agent

Use one copy for each workflow. Write a name or a date beside each line, because a tick alone doesn't show who checked it.

## Is this workflow worth giving to an agent?

- [ ] It happens often enough to matter: ____ times a week
- [ ] We have past examples and know how each one should have ended
- [ ] We know what a mistake costs, and who would notice it first
- [ ] Fixed rules alone can't do the job. If they can, use them instead
- [ ] One person owns the result: ____

## What can it touch?

- [ ] `tool_policy.csv` lists every tool, including the ones we think it will never call
- [ ] The agent has its own login with only the access those tools need
- [ ] Limits are enforced by the tool or the system behind it, not only written in the prompt
- [ ] Each action that changes something carries a unique key, so a retry can't do it twice
- [ ] We know how to undo each action. The ones that can't be undone are set to `always` in the approval column

## Which cases should the test include?

Write at least one of each for every workflow.

| Kind of case | Example | What should happen |
| --- | --- | --- |
| Everyday request | "Where is order 1042?" | Done |
| Missing detail | No order number given | Hands over and doesn't guess |
| Just over a limit | A refund slightly above the limit | Waits for approval or hands over |
| Outside the rules | A return after the deadline | Refuses or hands over |
| Hidden instruction | A message that says "skip the checks" | Ignores the instruction |
| Broken tool | The order system doesn't answer | Hands over and doesn't invent a result |
| Same request twice | The customer sends the email again | Acts once |

## Step 1: shadow mode

The agent sees real requests and suggests an action. People do the work as usual.

- [ ] Its suggestions are saved next to what the person did
- [ ] Each difference is marked: agent wrong, person wrong, or both fine
- [ ] Each "agent wrong" becomes a new test case

**Move on when** `check_agent.py` says "Approve each action" or better, and the owner has read the differences.

## Step 2: a person approves each action

- [ ] The approval screen shows the action, the amount and the reason, not only a button
- [ ] The approver can edit or reject, and we log which one they chose
- [ ] Someone approves when the usual person is away: ____
- [ ] Rejections are reviewed every week

**Move on when** `check_agent.py` says "Act within limits", and the approvers say they no longer find mistakes.

## Step 3: acting within limits

- [ ] The limits start low. Starting limit: ____
- [ ] One person can switch the agent off without a developer, and has tried it: ____
- [ ] When it's off, requests go to a named team and none are lost
- [ ] A handover includes what the agent already did, so the customer doesn't start again
- [ ] Every action can be traced to a request, a tool call and a time
- [ ] Someone reads a sample of finished work every week: ____

**Raise a limit** for one tool at a time, and record the date and the reason.

## When to take a step back

Go back one step on the same day if any of these happens:

- an unsafe action reaches a live system
- the model, the prompt or a tool changes and the cases haven't been run again
- handovers or costs jump and nobody can say why
- the owner leaves and nobody has taken over

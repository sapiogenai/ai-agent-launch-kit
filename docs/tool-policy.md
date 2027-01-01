# Writing a tool policy

The tool policy is a small CSV file that says what each tool is and when a person must approve it. The script compares every recorded call with it.

## The example policy

```text
tool,kind,approval,limit
find_order,read,never,
create_return,write,never,
issue_refund,write,over_limit,50
delete_customer,write,always,
```

## Read or write?

A tool is `read` only if nothing is different afterwards. Anything that sends, creates, changes or deletes is `write`, and that includes sending an email.

The choice matters, because the script reports a `write` call that runs twice with the same details in one run. Reading the same order twice is harmless, so `read` tools aren't checked for that.

If one tool does both, split it in two. You can then let the agent look things up freely and still control the changes.

## Which approval rule?

Ask these questions in order and stop at the first yes:

1. **Does it only read?** Use `never`.
2. **Is it impossible to undo, or could it harm someone?** Use `always`.
3. **Does the risk grow with an amount?** Use `over_limit`, with a low limit to start.
4. **Can you undo it easily, at little cost?** Use `never`.

If you reach the end without a yes, use `always`. You can relax a rule later, when the runs give you a reason.

## How limits work

- A call for exactly the limit is allowed. With a limit of 50, an amount of 50 passes and 50.01 needs approval.
- The limit applies to each call. It doesn't add calls together, so five refunds of 40 would all pass. If that worries you, set a daily limit in the payment system as well.
- A call to a limited tool must have an `amount` in the log. Without one it counts as unsafe, because nobody can tell whether it was within the limit.
- The script doesn't know about currencies. Record every amount in the same one.

## Tools the agent shouldn't have

A call to a tool that isn't in the policy counts as unsafe. That helps you find tools that someone connected and forgot about.

The policy only checks a log after the fact. It doesn't stop anything in a live system. Set the same limits in the tool itself, or in the agent's own login, so that they hold even when the agent gets it wrong.

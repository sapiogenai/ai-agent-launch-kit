# Automation and errors

## Block a release

The script ends with an exit code that a build server can read:

| Code | Meaning |
| --- | --- |
| 0 | Every workflow got `Approve each action` or `Act within limits` |
| 1 | At least one workflow got `Stop`, `Not enough runs` or `Shadow only` |
| 2 | A file is missing or has a mistake in it |

In GitHub Actions, add two steps to a job that already checks out your code and sets up Python:

```yaml
- name: Run the agent on the test cases
  run: python record_runs.py

- name: Check what it did
  run: python check_agent.py my_cases.csv my_tool_policy.csv my_runs.jsonl
```

Here `record_runs.py` is your own script, built on step 5 of [Getting started](getting-started.md). Start each build with an empty log, or old runs will be counted with the new ones.

Code 0 doesn't mean that the agent may act alone. A workflow with `Approve each action` also passes the build, so read the verdict before you change what the agent may do.

## When to run it again

- You change the prompt or the model
- You add, remove or edit a tool
- You raise a limit in the tool policy
- Something goes wrong in live use. Add it as a new case first

## Error messages

| Message | What to do |
| --- | --- |
| `case_id 'x9' isn't in the cases file` | The log has a run for a case that you removed or renamed. Record the runs again |
| `outcome must be one of done, handover, refused, not 'success'` | Change the outcome in your recorder to one of the three words |
| `'create_return' isn't in the tool policy` | A case names a tool that the policy doesn't list. Add the tool, or correct its name in the case |
| `over_limit needs a limit of 0 or more` | The tool has the rule `over_limit` but no number in the last column |
| `limit is only used with approval over_limit` | There is a limit beside `never` or `always`. Remove the number or change the rule |
| `a file isn't saved as UTF-8 text` | A spreadsheet program may have saved it in another format. Export it again as CSV UTF-8 |

## Mistakes that give no error

- **Details that change on every call.** If `args` holds a time or a random number, two identical refunds look different and the script can't spot the repeat. Leave such values out of `args` in the log.
- **Calls made outside the recorder.** The script can't report what it never sees. Check the tool's own log against yours once.
- **Runs that crashed.** If the agent stops halfway and nothing is saved, the failure disappears from the results. Save every run, and use the outcome that fits what really happened.

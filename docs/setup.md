# Setup and running

This project is an **agent built from prompts and tools**, not a code package. "Installing" it means creating three scheduled agent routines, connecting the tools they use, and filling in a private config.

## Prerequisites

| Need | Why |
|---|---|
| A Claude plan with scheduled tasks (routines) | Runs the three agents on a cron schedule |
| Claude desktop app + the **Claude in Chrome** extension | The apply agent drives your real, signed-in Chrome |
| **Firecrawl** connector | Web search and structured job-board data for discovery |
| **Gmail** connector | Inbox agents read job replies |
| **Google Drive** connector | Holds the one approved resume PDF |
| A tracker with a document database | One `applications` collection shared by all agents (see [architecture](architecture.md#tracker-schema)) |
| Accounts on the job sites you use, signed in in Chrome | The agent never signs in or creates accounts for you |

## 1. Create your private config

Copy the examples and fill them in. **Never commit the filled-in files** (they are in `.gitignore`).

```bash
cp config/profile.example.yaml     config/profile.yaml
cp config/answer-bank.example.yaml config/answer-bank.yaml
cp config/rules.example.yaml       config/rules.yaml
```

- `profile.yaml` — your summary, contact details used on forms, resume file reference.
- `answer-bank.yaml` — every answer the agent may give on a form. If it isn't here, the agent doesn't answer.
- `rules.yaml` — target roles, location priority, seniority limits, do-not-apply list, platform limits, source lists.

## 2. Build the prompts

Each file in `prompts/` has `{{PLACEHOLDERS}}`. Replace them with values from your config. The result is the routine's prompt. Keep the filled prompts private too.

## 3. Create the routines

Create three scheduled tasks in Claude:

| Routine | Prompt | Suggested schedule (your time zone) | Connectors |
|---|---|---|---|
| Daily apply | `prompts/daily-apply.md` | Every day, early morning | Claude in Chrome, Firecrawl, Google Drive, tracker |
| Daily inbox check | `prompts/inbox-check.md` | Every day, ~1 hour after the apply run | Gmail, tracker |
| Weekly status check | `prompts/weekly-status.md` | Mondays | Gmail, tracker |

The apply routine must run on the computer where Chrome is signed in. Keep the Claude desktop app and Chrome open, and the computer awake, at run time.

## 4. First run

1. Trigger the daily apply routine manually.
2. Watch the first few applications in Chrome.
3. Check the tracker: every role should appear with a status, channel and next step.
4. Read the summary. Anything under "left for you" is a step only you should take (sign-in, consent, an unanswered question).

## 5. Day to day

- Each morning, read the two summaries and clear the "left for you" list.
- When a form asks something new, decide the answer, add it to `answer-bank.yaml`, and rebuild the prompt. The agent will use it from the next run.
- Add companies that reject you to the do-not-apply list.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Run skipped or paused | Computer asleep, or Chrome / the desktop app closed |
| Run finished in a minute with nothing applied | Chrome not connected to the extension, or signed out of the job sites |
| Easy Apply submit fails with a generic error | A required field the form left blank (often city); fill it |
| Resume upload can't be reached | The upload widget is inside a shadow DOM; the agent fills the rest and leaves the upload for you |

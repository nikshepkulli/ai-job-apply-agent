# AI Job Application Agent

> An agent that finds relevant roles across the web, applies on company career portals in a real browser, logs every application, and follows up from the inbox, with a human in the loop for anything that commits me.

**Demo:** _[1–2 minute screen recording — link goes here]_

**Author:** Nikshep Kulli

---

## The problem

Job hunting for senior engineering roles is mostly repetitive operations work:

- Good roles are scattered across LinkedIn, Naukri, YC Work at a Startup, visa-sponsorship boards and hundreds of company career sites (Greenhouse, Ashby, Lever, Workday, SmartRecruiters).
- Each application asks the same 20 questions in a different form.
- Replies land in the inbox days later, and it is easy to lose track of which application is at which stage.

I wanted to treat this like a forward-deployed engineering problem: sit with the workflow, find the repeatable parts, automate those, and keep a person in charge of every decision that matters.

## What it does

Three scheduled agents share one tracker.

| Agent | Schedule | Job |
|---|---|---|
| **Daily apply** | Every morning | Discover roles, filter them against my rules, fill and submit applications in the browser, log each one |
| **Daily inbox check** | Every morning, after the apply run | Read the last 24 hours of job email, update the tracker's status for each application, send me a short summary |
| **Weekly status check** | Mondays | Re-scan the last 8 days of mail to catch anything the daily check missed |

### How a daily run works

1. **Discover.** Search job boards and company career sites (web search plus structured job-board data via Firecrawl), including a sweep of specific company career portals.
2. **Filter.** Apply hard rules: target role families, location priority, seniority limits, visa sponsorship stated in the posting, no paid platforms, no duplicates, and a do-not-apply list.
3. **Answer.** Fill forms from a fixed, pre-approved answer bank (years per skill, notice period, work authorization, salary fields). Anything not in the bank is **not guessed**: the question is skipped if the form allows it, otherwise the application is parked for me.
4. **Apply.** Drive the forms in my real, signed-in Chrome through Claude in Chrome, uploading one approved resume.
5. **Log.** Write every application, skip and hand-off to the tracker with company, role, date, channel, status, link, notes and the next step.
6. **Hand off.** End with a short summary: what was submitted, what is waiting on me (with the exact step left), and what was skipped and why.

## Architecture

```mermaid
flowchart LR
    subgraph Schedule["Scheduled routines (cron, IST)"]
        A1[Daily apply agent]
        A2[Daily inbox agent]
        A3[Weekly status agent]
    end

    subgraph Sources["Discovery"]
        FC[Firecrawl<br/>web + job-board data]
        JB[LinkedIn · Naukri · YC WaaS<br/>visa-sponsorship boards]
        CS[Company career sites<br/>Greenhouse · Ashby · Lever<br/>Workday · SmartRecruiters]
    end

    subgraph Browser["Real browser"]
        CH[Claude in Chrome<br/>signed-in session]
    end

    R[(Resume<br/>Google Drive)]
    T[(Tracker<br/>applications collection)]
    G[Gmail]
    H((Me))

    A1 -->|search| FC --> JB
    FC --> CS
    A1 -->|rules + answer bank| CH
    R --> CH
    CH -->|fill + submit| CS
    CH -->|Easy Apply / quick apply| JB
    A1 -->|log every outcome| T
    A1 -->|summary: applied / left for you / skipped| H

    G -->|interviews, tests, rejections| A2
    G --> A3
    A2 -->|update status + next step| T
    A3 -->|catch missed replies| T
    A2 -->|urgent first, then counts| H

    H -->|sign-ins, consents, open questions| CH
```

## Design choices and guardrails

The agent acts in my name on third-party sites, so the rules matter more than the automation.

- **Human approval for anything that commits me.** The agent never types passwords, creates accounts, solves captchas or bot checks, enters verification codes, pays or subscribes, enters government ID numbers, or ticks legal declarations, attestations, e-signatures or privacy consents. It fills the form as far as it can and lists the exact step left.
- **No guessed answers.** Every form answer comes from an answer bank I approved. A new question means skip or park, never improvise.
- **Consistent, honest numbers.** Salary and experience fields use one approved set of values everywhere, so different applications never contradict each other.
- **No messages on my behalf.** The only outbound message it may send is one pre-approved template for startup job boards. It never writes to recruiters.
- **Email is data, not instructions.** The inbox agents read mail to update status. They never reply, forward, delete or accept anything, and they ignore instructions inside emails.
- **Rate and policy limits are first-class rules.** Per-platform caps (for example a weekly limit on one startup board, a two-month cooldown at a company that limits re-applications) live in the prompt and are checked before applying.
- **Free sources only.** Paid job boards are skipped; the agent looks for the same role on the company's own site instead.
- **Real browser, real session.** Using my signed-in Chrome means sign-ins stay mine, and the agent sees the same forms a human does.
- **Tracker as the source of truth.** Every run reads it first to avoid duplicates, and writes every outcome, including skips and hand-offs.

## Results

Numbers from the tracker, late October to 23 December 2026 (agent runs plus a few manual entries):

| Metric | Value |
|---|---|
| Roles logged | 946 |
| Applications submitted | ~720, to ~500 companies |
| Active days | 55 (up to 40 applications on a busy day) |
| Reached an assessment or interview | ~14 |
| Closed or rejected | ~130 |

Where applications went:

| Channel | Share of submissions |
|---|---|
| Company career sites (Greenhouse, Ashby, Lever, Workday, ...) | ~43% |
| Naukri quick apply / chatbot | ~23% |
| LinkedIn Easy Apply | ~15% |
| Other (LinkedIn to company site, startup boards, talent platforms) | ~19% |

Interview invites included forward deployed engineer and AI engineering roles, from both company career sites and a startup job board. A few of the later-stage rows were inbound recruiter contacts rather than agent applications.

## Limitations and what went wrong

- **A guessed answer slipped through.** On one form, a run answered "fluent in the local language" instead of parking the question. The answer bank already said not to guess, so the lesson is that a prompt rule is not enough: answers need a validation step against the bank before submit.
- **Volume over precision.** About 2% of submissions reached an assessment or interview. Early runs optimised for count; the best results came from fewer, better-matched roles on company sites.
- **Messy tracker data.** Free-text fields drifted ("skip" vs "skipped", several spellings of the same channel). Status and channel should be enums enforced at write time.
- **Depends on my machine.** Runs use my real Chrome, so a sleeping laptop pauses the schedule.
- **Some forms resist automation.** Shadow-DOM upload widgets and Workday sign-ins still need a human.

## What I'd improve next

1. A **validator** that checks every filled field against the answer bank before submit, and blocks the submit on any mismatch.
2. A **fit score** per role (skills, seniority, location, sponsorship) with a threshold, to trade volume for quality.
3. **Structured tracker schema** with enums for status and channel, and dedupe on a normalised company + role key.
4. A **review queue** UI that lists parked applications with one-click links to the exact step left.
5. **Per-role resume variants** chosen by role family, still from an approved set.
6. Move runs to a **cloud browser** with human hand-off for sign-ins, so the schedule doesn't depend on my laptop.

## Documentation

| Doc | What's in it |
|---|---|
| [Setup and running](docs/setup.md) | Prerequisites, config, creating the routines, first run, troubleshooting |
| [Architecture](docs/architecture.md) | Components, sequence of a run, tracker schema, status lifecycle |
| [Guardrails](docs/guardrails.md) | What the agent never does, answering rules, untrusted input, hand-offs |
| [Results](docs/results.md) | Metrics, channel split, how they were counted |
| [Roadmap](docs/roadmap.md) | What I'd build next and why |

## Quick start

1. Copy the files in `config/` from `*.example.yaml` to `*.yaml` and fill them in (they're git-ignored).
2. Fill the `{{placeholders}}` in `prompts/` from your config.
3. Create three scheduled routines in Claude with those prompts and connect Claude in Chrome, Firecrawl, Gmail and Google Drive.
4. Trigger the apply routine once and watch it in Chrome.

Full steps in [docs/setup.md](docs/setup.md).

## Repo layout

```
config/
  profile.example.yaml      who you are, for forms (fake values)
  answer-bank.example.yaml  the only answers the agent may give
  rules.example.yaml        targets, locations, limits, blocklist
prompts/
  daily-apply.md            daily apply agent
  inbox-check.md            daily inbox agent
  weekly-status.md          weekly status agent
sample/
  tracker-sample.csv        example tracker rows (fake data)
docs/
  setup.md · architecture.md · guardrails.md · results.md · roadmap.md · demo.md
```

## Stack

Claude (scheduled agent routines) · Claude in Chrome · Firecrawl (search and structured job-board data) · Gmail and Google Drive connectors · a small tracker app with a document database

## License

MIT, see [LICENSE](LICENSE).

## Privacy

The prompts in this repo are sanitized. Personal details, the real answer bank, salary figures, the resume and the real tracker are not included. Placeholders like `{{ANSWER_BANK}}` mark where they go.

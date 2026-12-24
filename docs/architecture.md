# Architecture

## Components

| Component | Role |
|---|---|
| **Scheduler** | Claude routines with cron expressions; each run starts a fresh agent session with the routine's prompt |
| **Daily apply agent** | Discovers, filters, fills and submits applications; logs every outcome |
| **Daily inbox agent** | Reads the last 24 h of job email and moves applications through stages |
| **Weekly status agent** | Re-reads the last 8 days to catch missed replies |
| **Firecrawl** | Web search plus structured job-board data (for example SmartRecruiters listings) |
| **Claude in Chrome** | Drives the user's real browser session: navigate, read, fill, upload, submit |
| **Google Drive** | Single source for the approved resume |
| **Gmail** | Inbound replies: invites, tests, rejections, recruiter messages |
| **Tracker** | Document database, collection `applications`; the shared state between agents |
| **Human** | Owns sign-ins, consents, attestations, new questions and final decisions |

## System view

```mermaid
flowchart TB
    S[Scheduler] --> AP[Daily apply agent]
    S --> IN[Daily inbox agent]
    S --> WK[Weekly status agent]

    AP --> FC[Firecrawl search] --> L[Candidate roles]
    L --> F{Filter rules}
    F -- skip --> T[(Tracker)]
    F -- dedupe check --> T
    F -- apply --> B[Claude in Chrome]
    B --> Q{Every field in<br/>answer bank?}
    Q -- yes --> SUB[Submit] --> T
    Q -- no --> PARK[Park: left for human] --> T
    B --> GATE{Sign-in, consent,<br/>attestation, captcha?}
    GATE -- yes --> PARK

    IN --> G[Gmail] --> IN
    WK --> G
    IN --> T
    WK --> T
    AP --> H((Human summary))
    IN --> H
```

## One apply run

```mermaid
sequenceDiagram
    participant Sch as Scheduler
    participant A as Apply agent
    participant FC as Firecrawl
    participant T as Tracker
    participant C as Chrome (signed in)
    participant ATS as Career site / job board
    participant H as Human

    Sch->>A: start run (prompt + rules)
    A->>T: list applications (dedupe set)
    A->>FC: search roles per source and region
    FC-->>A: listings
    A->>A: filter (role, location, seniority, sponsorship, blocklist, limits)
    loop each shortlisted role
        A->>C: open posting / apply form
        C->>ATS: load form
        A->>C: fill from answer bank, upload resume
        alt all fields covered and no human gate
            C->>ATS: submit
            A->>T: status = applied
        else gate or unknown question
            A->>T: status = left for human, next = exact step
        end
    end
    A->>H: summary: applied / left for you / skipped
```

## Tracker schema

Collection `applications`, one document per role.

| Field | Type | Notes |
|---|---|---|
| `company` | string | |
| `role` | string | |
| `date` | `YYYY-MM-DD` | Date applied or found |
| `status` | enum | see lifecycle below |
| `via` | string | Channel, e.g. `Company site (Ashby)`, `Naukri quick apply` |
| `link` | URL | Posting or application page |
| `notes` | string | What happened, which answers were used |
| `next` | string | The single next step, and whose it is |

Writes are pinned to the version that was read, so two agents can't overwrite each other's update.

## Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> to_apply
    to_apply --> applied
    to_apply --> left_for_human
    to_apply --> skipped
    left_for_human --> applied: human finishes
    applied --> assessment
    applied --> interview
    applied --> closed
    assessment --> interview
    assessment --> closed
    interview --> offer
    interview --> closed
    offer --> [*]
    closed --> [*]
    skipped --> [*]
```

## Why this shape

- **Prompt as program.** Rules change weekly during a job search (new region, a new cap, a new answer). Keeping behaviour in a readable prompt plus config makes every change a one-line edit that I can review.
- **Shared state, separate agents.** Applying and reading mail are different risks. Splitting them keeps the inbox agents read-only towards email and stops the apply agent from acting on email content.
- **Real browser over APIs.** Most career sites have no public apply API. Driving a signed-in browser covers every ATS, and keeps sign-ins in the human's hands.

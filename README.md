# Solaris Sponsorship Tracker

Internal web app that replaced years of scattered spreadsheets for the sponsorship team of **Solar Team Solaris**, the solar car team at Dokuz Eylül University (Izmir, Türkiye).

> **This is a case study, not the source code.** The app is a private internal tool, so the code stays in the team's private repository. Every screenshot below shows the real app running on a local demo database. All companies, people and contact details in them are fictional. The interface is in Turkish.

![Home page: recent conversations and companies per category](docs/screenshots/home.png)

## The problem

Every season the team contacts hundreds of companies for logistics, materials and funding. Records lived in a new spreadsheet each year, split into tabs by person, date and category. As a result:

- two members could call the same company without knowing it,
- the history of a company was lost when a member graduated,
- everyone with the link could see every phone number and note.

## What it does

- **Company history:** one page per company with its conversations, contacts and sponsorships, season by season
- **Typo-tolerant search:** finds companies by name, alternative spelling or contact person, and warns about similar names before a duplicate is added
- **Approval list:** new companies wait for a decision before anyone calls them, and an admin approves them in bulk
- **Who is talking to whom:** a team view of each member's companies and their status
- **Reminders:** "call again in January" shows up in the app when the day comes
- **Season handover:** season switching, archive, change log and Excel export
- **Works on phones:** installable PWA with light and dark themes

## Architecture

```mermaid
flowchart LR
    U["Team member<br/>phone or desktop"] --> P["React + TypeScript PWA<br/>static hosting on Cloudflare"]
    P -->|"sign in"| G["Google OAuth"]
    G --> A["Supabase Auth<br/>signed JWT"]
    A --> P
    P -->|"HTTPS + JWT"| R["REST and RPC API"]

    subgraph DB["PostgreSQL (Supabase)"]
        R --> S["Row Level Security<br/>role + ownership checks"]
        S --> T[("Tables")]
        T --> L["Audit triggers<br/>change log"]
        C["Scheduled job<br/>30-day rule"] --> T
    end

    subgraph CI["GitHub Actions"]
        M["SQL migrations"] --> Q["pgTAP tests"]
    end
    M -->|"on merge"| DB
```

There is no custom backend server. The browser talks to the database API directly, so **the database itself has to enforce every permission**. That decision shaped the rest of the design.

## Access control in the database

There are three roles: new members (*orientation*), full members and admins. New members need to know that a company is already being contacted, but not what was said or whom to call.

Below is the same company page, opened by two roles:

| Admin | New member |
|---|---|
| ![Admin sees status, notes, contacts and past seasons](docs/screenshots/firm-admin.png) | ![New member sees only that a conversation exists](docs/screenshots/firm-orientation.png) |

The hidden fields are not hidden by the interface. The API never returns them.

```mermaid
sequenceDiagram
    participant N as New member
    participant API as REST API
    participant DB as PostgreSQL + RLS
    N->>API: company page request with JWT
    API->>DB: SELECT interactions, details, contacts
    DB->>DB: email in invite list? active? which role?
    DB-->>API: interactions of the active season
    DB-->>API: details: 0 rows, contacts: 0 rows
    API-->>N: who and when, no notes or phone numbers
```

## Data model (simplified)

```mermaid
erDiagram
    SEASON ||--o{ INTERACTION : has
    MEMBER ||--o{ INTERACTION : holds
    COMPANY ||--o{ INTERACTION : "is contacted in"
    COMPANY ||--o{ CONTACT_PERSON : employs
    COMPANY ||--o{ SPONSORSHIP : gives
    SEASON ||--o{ SPONSORSHIP : covers
    CATEGORY ||--o{ INTERACTION : groups
    CATEGORY |o--o{ CATEGORY : "parent of"
    INTERACTION ||--|| INTERACTION_DETAIL : "sensitive part"

    INTERACTION {
        uuid company_id
        uuid member_id
        date interaction_date
    }
    INTERACTION_DETAIL {
        enum status
        text note
        uuid contact_person_id
        date reminder_date
    }
```

## Engineering decisions

**Splitting a table to get column-level privacy.** Row Level Security filters rows, not columns. Each conversation is therefore stored in two tables: a visible part (company, member, date) and a sensitive part (status, note, contact). Each has its own policy, so new members can read the first and not the second.

**Permissions are tested like code.** pgTAP tests sign in as each role and check what it can read, add, change and delete. They run in CI when the database code changes.

**Importing messy spreadsheets.** In the old files, row colour carried meaning and names were spelled in several ways. Rows go to a staging table first, where the database suggests a status, category and matching company, and an admin reviews them before the import. The first full import of about 700 rows hit the API's statement timeout. An expression index on the normalised company name and batches of 100 rows fixed it.

**Rules live in the database.** A conversation that stays "under evaluation" for 30 days without an update becomes "no reply" through a scheduled job. Triggers log every change with its author, including changes made by the system.

**Free and easy to hand over.** The team changes every year, so the app runs only on free tiers, belongs to team accounts instead of personal ones, and comes with a non-technical handover guide.

## In numbers

| | |
|---|---|
| Tables | 13 |
| Row Level Security policies | 34 |
| Database tests | 130 |
| Versioned migrations | 20 |

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Query, React Router, PWA |
| Backend | Supabase: PostgreSQL, Row Level Security, PL/pgSQL functions, pg_cron |
| Sign-in | Google OAuth with an invite list |
| Testing and delivery | pgTAP, GitHub Actions, Cloudflare Pages |

## More screens

| Team view | Phone, dark theme |
|---|---|
| ![Each member's companies with a status bar](docs/screenshots/team.png) | <img src="docs/screenshots/mobile-dark.png" alt="Home page on a phone in dark theme" width="260"> |

## My role

I am a member of the sponsorship team and started this project to fix a problem I had myself. I gathered the requirements from the team, made the product, access and data model decisions, tested each version, and handled the rollout, data import and handover documents.

The code was developed with **Claude** (Anthropic) as an AI coding assistant, under my direction and review.

## Status

In use by the team since December 2026.

---

© 2026 Arda Alim Filazi. Shared for portfolio purposes only. The Solaris name and logo belong to the team.

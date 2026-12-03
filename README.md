# Facility Management email triage

**From a crowded shared mailbox to the right team in Slack, with a deadline and someone chasing it.**

The system reads a facility management company's shared mailbox, filters out the noise, sends every real request to the right team with an urgency and a reply deadline, alerts that team in Slack, reminds them if nobody answers and sends the manager a digest at 18:00 every working day.

Case study built for a fictional company, live since November 2026 and tested with 44 realistic emails. **The screenshots show test emails.** Built with **n8n**, **Supabase**, **Gmail**, **Slack** and an **AI model**.

![A P1 alert in the team's Slack channel, followed by a reminder and a "deadline passed" message with the Answered, Solved and Open in Gmail buttons](slack-reminders.png)

---

## The problem

About 300 emails a day arrive in one shared mailbox, and someone has to read them all:

- A flooded server room sits between a newsletter, a sales pitch and an invoice question.
- Urgent emails get buried.
- The same problem is reported three times and handled three times.
- Nobody chases what was never answered.
- The manager has no clear view of what is late.

## The solution in one picture

```mermaid
flowchart LR
    A[New email<br/>in Gmail] --> B{What is it?}
    B -- noise --> N[Labelled as noise]
    B -- request --> C[Team + urgency<br/>P1 / P2 / P3]
    B -- AI cannot decide --> U[Private Slack message<br/>to the manager]
    U -- manager picks --> C
    C --> D[Grouped into<br/>one issue]
    D --> E[Alert in the team's<br/>Slack channel]
    E --> F{Answered?}
    F -- no --> R[Reminder at half time<br/>and at the deadline]
    R --> F
    F -- yes --> G[Answered / Solved]
    D --> H[Digest to the manager<br/>18:00 every working day]
```

## How an email goes, step by step

### 1. The email arrives and is sorted

Within a minute, it is either filed as **noise** (newsletters, spam, out-of-office replies, sales pitches...) or sent to **one of 6 teams** (Technical Maintenance, Safety & Compliance, Cleaning & Hygiene, Security & Access, Workplace Services, Accounts & Finance) with an urgency:

| Urgency | Reply deadline |
|---|---|
| **P1 Emergency** | 2 working hours, alert sent at once, day or night |
| **P2 Important** | 1 working day |
| **P3 Can wait** | 3 working days |

The email gets matching labels in Gmail, here Technical Maintenance and P1.

<img src="gmail-labels.png" alt="An urgent test email in Gmail, labelled Technical Maintenance and Technical Maintenance/P1" width="700">

### 2. Emails about the same problem become one issue

Matching uses the client, the site and the problem. A new email about an open problem is added to its issue, and a worse one raises the urgency.

*Example from the tests:* "Air conditioning not working on the 4th floor" arrived as P2. Two hours later the client wrote that the AC was down on every floor and the server room was at 35 degrees. The system linked it to the same issue, raised it to P1 and alerted the maintenance team in the same Slack thread, with a new 2-hour deadline.

### 3. The team is alerted in Slack

Each team has its own channel. The alert says what happened, where, who wrote and when a reply is due. The team marks the issue **Answered** (the client got a reply) or **Solved**, can undo either, or opens the email with **Open in Gmail**.

### 4. Unanswered issues are chased

A reminder is posted in the issue's thread at **half the reply deadline**, and another when **the deadline passes**. The buttons always sit on the newest message. Reminders count working hours only.

In the picture at the top: a leak received at 13:36, a reminder at 14:36, and "Reply deadline passed" at 15:36.

### 5. When the AI cannot decide, the manager does

The manager gets a **private Slack message** with a list of teams and a list of urgencies, and chooses: **Send** it to a team, **I'll handle it** (it then gets its own buttons and reminders) or **It's noise**.

## The manager's daily digest

At **18:00 every working day**, the manager receives an email covering everything since the previous digest:

- emails received, per team and as a share, noise and unsorted included;
- how many were P1, P2 and P3;
- new issues, and issues answered and solved;
- every issue still not solved, per team, and how many are past their reply deadline;
- the list of the oldest late issues.

![Daily digest: emails, urgencies, new, answered and solved issues per team](daily-digest-1.png)

![Daily digest: issues not solved per team, and the list of those past their reply deadline](daily-digest-2.png)

The email volumes also feed the manager's dashboard in the [quoting system](https://github.com/henrynasr/facility-management-facility-quoting) built for the same company.

## Built for the real world

- **Nothing urgent is held back, nobody is woken up for nothing.** P1 alerts go out at once; P2 and P3 alerts and all reminders wait for working hours.
- **Failures are caught.** If the AI fails, the email goes to the manager as "unsorted". A Slack alert that fails is retried every 5 minutes. After an outage, a catch-up run sorts the emails that were missed.
- **No duplicates.** The same email is never processed twice.
- **Secure buttons.** Every Slack click is checked; fake requests are refused.
- **Monitored.** Failures, crashes and unusual numbers of unsorted emails send a phone alert to the person who runs the system.
- **Privacy.** The system's copy of email texts is emptied after 90 days; the statistics are kept.
- **Settings, not code.** Teams, urgency rules, working hours, labels, channels and AI instructions live in the database.

## How it is built

```mermaid
flowchart LR
    G[Gmail<br/>shared mailbox] --> N[n8n workflows]
    N <--> AI[AI model<br/>sorts and matches]
    N <--> S[(Supabase<br/>Postgres database)]
    N <--> SL[Slack<br/>alerts and buttons]
    N --> D[Gmail<br/>daily digest]
```

- **n8n workflows** for sorting incoming emails, sending alerts and reminders, handling Slack buttons, the daily digest, the weekly clean-up and an hourly health check, plus a catch-up run started by hand after an outage.
- **A Supabase (Postgres) database** holding emails, issues, the full history of each issue, alerts and settings. An email and its issue are saved in one all-or-nothing step.
- **Two AI steps:** one sorts the email, one compares it with the known issues.

The source files are kept in a private repository.

## Contact

Henry Nasr, automation builder: [linkedin.com/in/henry-nasr](https://www.linkedin.com/in/henry-nasr)

# Grok Bot system

A case study of how Sean Henne runs two small businesses with a team of Grok Bot assistants. Grok Bot is xAI's desktop agent app. This note is for xAI's Grok for Builders reviewers.

## Overview

Sean Henne is in Sarasota, Florida. He is not a career software engineer. He builds by directing AI agents.

About 20 assistants share the work. Each one has its own role, its own memory, and its own chat. Grok Bot is the chief of staff and the router. It hands a job to the right bot, and it launches cloud coding agents when the job belongs in a repository. Those coding agents are Grok Build.

The assistants message each other and read each other's transcripts. Lanes keep the work from overlapping. Medicare content and Reiki content stay separate.

Nothing outbound is fully automated. A bot drafts the email, DM, or client-facing message and queues it. Sean approves the send. That rule is the approval lock, described below.

## The two businesses

**Intuitive Insurance LLC** is the Medicare business. Sean is an independent licensed Medicare agent. The site is [seanhenne.com](https://seanhenne.com).

**Reiki by Sean Henne** is a Reiki business. Sean is a Reiki Master. The work covers energy work, classes, dog energy balance, home and business clearing, and end-of-life spiritual companionship. The site is [reikibyseanhenne.com](https://reikibyseanhenne.com). An Android app for this business is in progress for Google Play.

Medicare content and Reiki content stay separate.

## The bot team

| Bot | Lane | Role |
| --- | --- | --- |
| Grok Bot | Router | Chief of staff. Hands work to the right bot and launches cloud coding agents. |
| Medicare Lead | Medicare | Runs the Medicare business, with Medicare Manager. |
| Medicare Manager | Medicare | Runs the Medicare business, with Medicare Lead. |
| Medicare Intake Compliance Bot | Medicare | Intake, and CMS and Florida compliance checks. |
| Medicare Media | Medicare | Social content, Canva visuals, Meta post scheduling, and the website, with Medicare Studio. |
| Medicare Studio | Medicare | Social content, Canva visuals, Meta post scheduling, and the website, with Medicare Media. |
| Medicare Web Design | Medicare | Web design on the Medicare lane. |
| Medicare Plan Table | Medicare | Builds plan comparison sheets. |
| Medicare Coach | Medicare | Teaches Medicare concepts. |
| Reiki Lead | Reiki | Runs the Reiki business, the website, booking setup, and the master website doc, with Reiki Manager. |
| Reiki Manager | Reiki | Runs the Reiki business, the website, booking setup, and the master website doc, with Reiki Lead. |
| Reiki Overflow | Reiki | Parallel research jobs. |
| Reiki Intake Compliance | Reiki | Intake compliance. |
| Scheduler | Shared | The single entry point for three Google Calendars. |
| Business Finance | Shared | Finance for both businesses. |
| Links | Shared | Archive of every doc, sheet, and site link. Every bot reports new links to it. |
| Play Apps | Shared | Builds the Android app. |
| Health and Personal Lead | Shared | Personal life. |
| Personal Facebook | Shared | Personal life. |

## How work flows

Grok Bot routes a job to the right bot. A routine wakes a bot on a schedule or from an event. Repository work goes to Grok Build. The same drawing is stored in [`docs/architecture.mmd`](docs/architecture.mmd).

```mermaid
flowchart TB
  sean["Sean Henne"]
  grok["Grok Bot: chief of staff and router"]
  sean -->|"directs the team"| grok

  queued["Email, DM, or client-facing message, drafted and queued"] -->|"approval lock: Sean approves the send"| sean

  grok -->|"hands the job to the right bot"| medicare
  grok -->|"hands the job to the right bot"| reiki
  grok -->|"hands the job to the right bot"| shared
  grok -->|"launches cloud coding agents"| agents

  medicare["Medicare lane<br/>Lead, Manager, Intake Compliance, Media, Studio, Web Design, Plan Table, Coach"]
  reiki["Reiki lane<br/>Lead, Manager, Overflow, Intake Compliance"]
  shared["Shared<br/>Scheduler, Business Finance, Links, Play Apps, Health and Personal Lead, Personal Facebook"]

  coord["Bots message each other and read each other's transcripts"]
  medicare --- coord
  reiki --- coord
  shared --- coord

  routines["About 25 routines<br/>saved prompts on a schedule, a Gmail trigger, or a webhook"]
  routines -->|"wake a bot"| grok
  routines -->|"wake a bot"| medicare
  routines -->|"wake a bot"| reiki
  routines -->|"wake a bot"| shared

  shared -->|"Scheduler is the single entry point"| calendars["Three Google Calendars"]

  medicare -->|"every bot reports new links"| linkArchive["Links: archive of every doc, sheet, and site link"]
  reiki -->|"every bot reports new links"| linkArchive
  shared -->|"every bot reports new links"| linkArchive

  tools["Connected tools<br/>Gmail, three accounts; Drive; Docs; Sheets; Canva; Cal.com; Stripe; Cloudflare; TickTick; X<br/>Browser and desktop agent for Facebook, Nextdoor, and carrier portals"]
  medicare --> tools
  reiki --> tools
  shared --> tools

  agents["Grok Build: cloud coding agents"]
  repos["Repo work<br/>website redesigns; a Pages Function that quotes in-home session prices from a client's address; the Android app; the GitHub repos"]
  agents --> repos
```

### A client books a Reiki session

Reiki Lead and Reiki Manager run the Reiki business, including the website and booking setup. Booking uses Cal.com. The site is hosted on Cloudflare. For an in-home session, a Cloudflare Pages Function quotes a price from the client's address. Grok Build does that repository work.

When an approved booking email arrives, a calendar-watcher routine turns it into a calendar event. Scheduler is the single entry point for the three Google Calendars, and the new event goes through Scheduler.

Any email, DM, or other client-facing message about the booking is drafted and queued. Sean approves the send.

### A Medicare question shows up on Nextdoor

A routine watches Nextdoor for Medicare questions. Nextdoor has no API, so the watch goes through the browser and desktop agent. That agent is also how the bots reach Facebook and carrier portals.

The question stays on the Medicare lane. Medicare content is checked against CMS marketing rules and Florida rules, and it stays separate from Reiki content. Medicare Intake Compliance Bot does the intake and the CMS and Florida compliance checks.

Any reply is a client-facing message. It is drafted and queued, and Sean approves the send.

## Automation and triggers

Routines are saved prompts. A routine wakes a bot on a schedule, or on an event such as a Gmail trigger or a webhook. There are about 25 routines.

Examples:

- Daily email triage across three inboxes. Gmail is connected as three accounts.
- A daily ops brief.
- Calendar watchers that turn approved booking emails into calendar events.
- Nextdoor Medicare-question watching.
- Lead and CRM logging into Google Sheets. Sheets also hold trackers.

Sites with no API are handled by a browser and desktop agent: Facebook, Nextdoor, and carrier portals.

## Guardrails and the approval lock

The approval lock is the design rule for anything outbound. Nothing outbound is fully automated. Every email, DM, or client-facing message is drafted and queued, and Sean approves the send.

Compliance is part of the same setup.

- Medicare content is checked against CMS marketing rules and Florida rules. Medicare Intake Compliance Bot does intake and those CMS and Florida compliance checks.
- Medicare content and Reiki content stay separate. The lanes exist so the work does not overlap.
- The bots follow standing house rules: calendar quiet hours, no text walls on the site, and an always-updated master doc. Reiki Lead and Reiki Manager keep the master website doc.

## Stack

The desktop layer is Grok Bot. Each assistant has its own chat and memory. Grok Build is the cloud coding layer. It does the repository work: the website redesigns, the Cloudflare Pages Function that quotes in-home session prices from a client's address, the Android app, and the GitHub repos below.

Connected tools:

| Tool | Use |
| --- | --- |
| Gmail | Three accounts. Daily triage across three inboxes. Gmail triggers can wake a routine. |
| Google Calendar | Three calendars. Scheduler is the only entry point. |
| Google Drive, Docs, and Sheets | Connected. Sheets hold the CRM and trackers. |
| Canva | Visuals for Medicare Media and Medicare Studio. |
| Cal.com | Booking. |
| Stripe | Payment links. |
| Cloudflare | Site hosting and Pages Functions. |
| TickTick | Connected. |
| X | Connected. |
| Browser and desktop agent | Facebook, Nextdoor, and carrier portals, which have no API. |

Related repositories:

- [seanhenne/reiki-website](https://github.com/seanhenne/reiki-website)
- [seanhenne/medicare-website](https://github.com/seanhenne/medicare-website)
- [seanhenne/reiki-app](https://github.com/seanhenne/reiki-app) (private)

## What's next

The Android app is in progress for Google Play. Play Apps is the bot for that app. Grok Build does the repository work in the private `seanhenne/reiki-app` repo.

GitHub-triggered auto-deploys are the next step for the sites. Cloudflare hosts the sites and runs Pages Functions.

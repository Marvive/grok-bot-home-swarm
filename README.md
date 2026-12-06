# My Grok Bot home swarm

I run a small team of [Grok Bots](https://grok.com) at home. Beans is chief of staff and the one front door: I talk to Beans, Beans routes work to specialists, and Beans is the only bot that messages me by default.

The specialists cover calendar conflicts, to-dos, email triage, travel research, nearby kids' activities, holiday price watching, and worship-night planning. Bouncer audits the swarm each week, AutoBot looks for new automations, and dr eggbot designs new bots when we need one. Beans keeps a swarm map of who exists, what each one owns, and which routines are running.

```mermaid
flowchart TB
  M([Michael])
  Beans[["Beans · Chief of Staff"]]
  M -- "asks" --> Beans
  Beans -- "only when something needs me" --> M

  subgraph Specialists
    Cal[Calendar Bot]
    Todo[Todoist Bot]
    Mail[Gmail triage]
    Tripp[Tripp · travel]
    Kids[Kids Activities]
    Deals[Deal Hunter]
    Worship[Worship Night Planner]
  end

  subgraph Reviewers
    Bouncer[Bouncer · weekly audit]
    Auto[AutoBot · automation ideas]
    Design[dr eggbot · bot designer]
  end

  Beans --> Specialists
  Beans --> Reviewers
  Specialists --> Beans
  Reviewers --> Beans

  subgraph Systems
    Gmail[(Gmail)]
    Cals[(Google and iPhone calendars)]
    TD[(Todoist)]
    HA[(Home Assistant and Apple Home)]
    Notes[("Shared notes and swarm map")]
  end

  Mail --> Gmail
  Cal --> Cals
  Todo --> TD
  Beans -.-> HA
  Specialists --- Notes
  Reviewers --- Notes
  Beans --- Notes
```

## How it is supposed to work

The design is quiet. I do not get a morning briefing. A bot pings me only when something needs a decision.

Hard rules apply to every bot:

- Never send an email or message without my approval. Bots draft; I send.
- Never delete emails, calendar events, or tasks without my approval. The same goes for retiring a bot.
- Never spend or move money without my approval. Travel bookings and points transfers wait too.
- Changes to the team go through Beans, and only my own words count as approval.
- Specialists do not message each other. If one bot needs another, it goes through Beans.

Bouncer and AutoBot recommend; they do not make the change. I decide, and Beans carries it out. If I decline an idea, they should not pitch it again unless the evidence changes.

Working memory stays lean. Lasting facts live in each bot's built-in memory. Checklists, last-run results, and work in flight live in a shared `bot-notes/` folder, one file per bot, plus a short shared log. We rewrite those files instead of letting them grow forever. Notion is an archive unless I ask otherwise.

Every recurring routine has to write a short last-run note after it finishes. If a routine cannot show what it did, we treat that as a problem.

## What it connects to

From the swarm map and working notes, the team uses Gmail, including event-triggered triage that only escalates mail I need to see; Google Calendar and a read-only view of my iPhone calendar; Todoist, for intake, overdue flags, and safe tidy-ups; an iCloud activities calendar, written only after I approve an event; Home Assistant running on a Raspberry Pi, which ties together a Nanit baby monitor, Hatch sound machines, a Moen Flo water shutoff, Govee lights and Meross outdoor plugs, with Apple Home alongside it for locks and some lights; GitHub, Google Drive and Docs, Canva, and X, used on request or for research; a money connector that must never move money without my approval; Partiful, for draft invites I approve before anything is published; and Obsidian song-key notes, used by the worship-night planner.

## What it actually does

**Mail that can wait stays quiet.** Shipping notices, login alerts, and statements get logged and dropped. A vendor thread only comes to me when the sender needs a decision, such as a refund versus a replacement. Follow-ups are drafted for me to send.

**Calendars are checked without a daily report.** Calendar Bot looks across all of my Google calendars twice a day for real same-person clashes, plus one-time bill or birthday heads-ups. When the phone calendar cannot be read, it logs the failure and stays quiet. I cut the calendar and to-do checks down from four times a day after the extra runs were not surfacing much.

**Kids' activities and travel stay on a short leash.** Kids Activities sends a short weekend digest and a midweek look-ahead, and stays silent if nothing is worth a look. Approved events go on the activities calendar; if that write fails, I get told. Travel research is on demand, and that bot does not book, pay, or move points on its own.

**Deals have to be real.** Deal Hunter checks the live store page and only pings me when a discount is actually worth a look. A high-frequency sale check burned usage and left no notes, so I cut it to a daily run with an end date and made it write last-run notes like everyone else.

**Invites do not go out on their own.** The worship-night planner picks a date, builds a set in one key from my notes, and drafts an invite. Nothing is published until I say so.

**The team audits itself.** On Mondays, Bouncer reviews whether a bot should be merged, retired, or turned into a skill, and AutoBot looks for automations worth trying. Those reports go to Beans, not to me, unless a recommendation needs a decision.

## What I have learned

A swarm map that depends on someone remembering to update it will drift. We added, renamed, and retired bots in the same week the map went stale. The fix was structural: a small script compares live bot profiles to the map and wakes Beans only when they differ.

Quiet is a design choice you have to keep choosing. Four daily checks felt thorough and mostly produced silence, so we cut them. If a read fails, the bot should tell me once, then stay quiet until it works again.

If a routine does not write down what it did, you cannot tell whether it is earning its keep. Last-run notes made the weekly audit real and showed which bots were idle, which let me pause or retire work that was not paying off.

Recommend-don't-act only works if I stay the bottleneck on purpose. I want drafts, short lists, and a clear ask. I do not want a bot sending mail, adding calendar events, or spending money because it was pretty sure I would have agreed.

I have not tried to measure hours saved yet. The point, for me, is that the repeat work has an owner, the risky actions still come through me, and I only get interrupted when something actually needs me.

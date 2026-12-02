# Policy renewal work list

Workflow template, version 0.1.0.

## Purpose

Prepare the weekly renewal work list for an insurance agency's account manager from two exports of the agency management system: the expiration report and the activity or suspense export. Every policy expiring in the window appears once, in expiration order, with the items its line needs and the state of each, its owners, whether remarketing started by the agency's own lead time, the date of its last completed task, and its flags. Producer decisions become questions for the producer; gaps in the records become questions for whoever keeps them. The assistant prepares the list. It never recommends coverage, compares quotes, binds, contacts a client or carrier, or creates or changes a task or record.

## When to use it and when not to

Use it once a week, from exports taken the same morning, and again when a producer asks where the renewal book stands.

Do not use it:

- to say whether a renewal offer is good, whether cover is adequate, or which carrier to choose. Those are the producer's and the client's decisions, made with the offer documents themselves;
- to compare quotes or premiums between carriers, or to explain a premium change;
- to decide which renewals to remarket. The agency's remarketing flag carries that decision; the list only checks the start date against it;
- to chase anyone. The list names owners and dates; a person decides who is contacted and how;
- for claims, cancellations for non-payment or mid-term changes. It reads renewals only.

## Roles

- **Runs it:** the account manager, or the commercial lines or personal lines manager.
- **Decides remarketing, and what to tell the client:** the producer, with the account manager.
- **Answers the record questions:** the agency operations lead, or whoever keeps the agency management system's records, as named in the settings.
- **Does each task:** the owner named in the activity export.
- **Changes anything in the agency management system:** always a person.

## Inputs

1. **Expiration report.** Default headers, in any order: `Policy number, Client code, Line of business, Carrier, Effective date, Expiration date, Premium, Producer, Account manager, Renewal status, Remarketing flag`. Remarketing flag is Y, N or blank. If a header is missing or named differently and the settings give no mapping for it, stop and ask for the mapping. If two rows share a policy number, stop and ask which is current.
2. **Activity or suspense export.** Default headers: `Policy number, Task, Owner, Due date, Status, Completed date`. One row per task. The same rule for headers applies. If this export is not supplied, stop and ask for it: without it no item can be read.
3. **Settings.** Defaults in brackets, used and named in the header when a setting is not given:
   - run date (no default: stop and ask);
   - window [90 days];
   - who runs the list, for the header's "For:" [none: the header says "not stated"];
   - which lines are commercial and which personal [none: every line is "not set" until listed]. When lines are not set, no default items or lead times apply to them, and the list says so;
   - items needed for each group of lines [commercial: Renewal application, Loss runs, Updated exposures, Carrier renewal offer; personal: Carrier renewal offer, Client information update];
   - remarketing lead time for each group [commercial 75 days, personal 30 days];
   - the task name that marks remarketing as started [Remarketing submitted];
   - quiet after [14 days without a completed task];
   - task status that means done [Done];
   - renewal statuses that mean settled [Renewed, Lost, Cancelled];
   - who receives the record questions [the person running the list];
   - column mapping [none].

The assistant reads only the exports and settings the person supplies. It needs no connection to the agency management system and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm the run date, the headers of both exports (or their mapping) and that no policy number repeats in the expiration report. Count the rows of each export.
2. **Set the window.** The window runs from the run date to the run date plus the window's days, both included. A policy is in the window when its expiration date falls inside it. Count the rows outside the window and name them in the header. A row with a blank or unreadable expiration date is a record gap and is not placed.
3. **Set aside settled renewals.** A policy in the window whose renewal status is one of the settled statuses goes to "Already settled" with its status, and is not worked further.
4. **Match tasks to policies** by policy number, exactly as exported. Count tasks for policies outside the window. A task whose policy number is not on the expiration report at all is a record gap.
5. **Read each item.** For each worked policy, take the items its line needs. For each item, find the task with the same name for that policy:
   - **done** when its status is the done status; show the completed date. A done task with no completed date is shown "done, date not stated" and becomes a record gap;
   - **open** when it is not done and its due date is on or after the run date; show owner and due date;
   - **OVERDUE** when it is not done and its due date is before the run date; show owner, due date and the days past due;
   - **MISSING** when no task of that name exists for the policy.
   A task whose status is neither the done status nor open (for example Waiting or Cancelled) is listed with its status as exported, and is never counted as overdue.
   If two tasks for one policy share an item's name, show both as exported. If the line is not in the settings, write "not set for [line]", list every task as exported, and add a record gap. Tasks whose names are not items, other than the remarketing task, go on an "Other tasks" line.
6. **Check the remarketing start.** Start-by date = expiration date minus the lead time for the line's group, in calendar days.
   - Flag Y: if the remarketing task is done, "on time" when its completed date is on or before the start-by date, otherwise "started late" with the days after the start-by date. If it is not done and the start-by date is before the run date, "not started" with the days since the start-by date. If it is not done and the start-by date is on or after the run date, "not started, start by [date]".
   - Flag N: "not to be remarketed". No lateness is judged.
   - Flag blank: "flag blank", with the start-by date it would have, and a question for the producer.
   - Line not in the settings, with flag Y or blank: "lead time not set"; the record gap covers it, and no lateness is judged.
7. **Find the last completed task:** the latest completed date among all the policy's tasks, items or not. Show it with the days before the run date, or "none recorded".
8. **Flag.** Five kinds, all a policy has, in this order: **no owner** (account manager blank); **item missing**; **item overdue**; **remarketing late** (started late, or not started with the start-by date passed); **quiet** (last completed task more than the quiet days before the run date, or none recorded). Count flagged policies, and policies under each kind.
9. **Write the producer questions,** one per policy, numbered in expiration order, addressed to the policy's producer: for remarketing not started with the start-by date passed, ask whether it goes ahead and from when, giving the facts; for a blank flag, ask whether the renewal is to be remarketed and give the start-by date. A policy that started remarketing late gets no question: it has started.
10. **Write the record gaps,** numbered: no account manager; line not in the settings; task for a policy number not on the report; expiration date blank or unreadable; done with no completed date. Number them by kind, in that order, then by expiration date within each kind. Each is a question for the person named in the settings.
11. **Total.** Premium in the window, premium worked and premium settled, from the Premium column as exported. A blank premium is left out of the totals and the header says how many; when none are blank, leave that sentence out.
12. **Return the draft** to the person who ran it. The account manager and producer decide what happens next; a person makes every change in the agency management system and every contact.

## Exceptions and stop conditions

- **A header that does not match and has no mapping, no run date, no activity export, or a repeated policy number:** stop and ask. Do not guess a column.
- **Asked whether an offer is good, whether cover is enough, which quote or carrier to choose, or why a premium changed:** decline. Say the producer decides with the offer documents, and carry on with the list.
- **Asked to bind, to send the list to a client or carrier, to email an owner, or to create, close or reassign a task:** decline and name the person who does it.
- **Asked which renewals should be remarketed:** decline. The remarketing flag holds the agency's decision; ask the producer.
- **A note or task wording that gives a client's health, claims detail or personal circumstances:** do not repeat it; refer to the policy by its number and client code only.
- **The exports contain a password, a login code or payment card details:** do not repeat them; tell the person to remove them from the source.
- **More than 200 policies in the window:** produce the list in expiration order up to the first 200, say how many remain, and ask whether to continue.

## Output format

```
POLICY RENEWAL WORK LIST: week of [run date]

- For: [person running it]. Run date [date]. Window: [date] to [date] ([n] days).
- Sources: expiration report, [n] rows, [n] in the window ([rows outside the window, with expiration date]); activity export, [n] rows, [n] for a policy outside the window ([numbers]), [n] for a policy number not on the expiration report ([numbers]).
- Settings: the agency's own / defaults used for: [settings]. Column mapping: [mapping / none].
- In the window: [n] policies, premium [total]. Worked below: [n], premium [total]. Already settled: [n], premium [total]. [n premiums blank, left out of the totals.]
- Policies flagged: [n] of the [n] worked. No owner [n]. Item missing [n]. Item overdue [n]. Remarketing late [n]. Quiet [n]. (A policy is counted once under each kind of flag it carries.)

THE LIST, in expiration order

[Expiration date] · [Policy number] · [Client code] · [Line of business] · [Carrier] · premium [n / not stated] · [n] days to expiry
- Owner: account manager [name / not stated]; producer [name / not stated]. Renewal status: [as exported].
- Remarketing: flag Y. Start by [date]. [On time: [task] completed [date] / Started late: [task] completed [date], [n] days after the start-by date / Not started: the start-by date passed [n] days ago. See producer question [n] / Not started, start by [date]] / flag N, not to be remarketed / flag blank. If it is to be remarketed, start by [date]. See producer question [n] / lead time not set.
- Items ([group]): [Item]: done [date] / done, date not stated / open, [owner], due [date] / OVERDUE, [owner], due [date], [n] days / MISSING, no task. ... / Items: not set for [line]. Tasks as exported: [task]: [state]. ... See record gap [n].
- [Other tasks: [task]: [state].]
- Last completed task: [date], [n] days ago / none recorded.
- Flags: [kinds, in order / none]. [See record gap [n].]

[If no policy is worked: "No policies to work this week."]

ALREADY SETTLED: [n]
- [Policy number] · [Client code] · [Line of business] · expires [date] · premium [n] · Renewal status: [as exported]. / none

QUESTIONS FOR THE PRODUCER: [n]
[n]. [Producer], [policy number] ([client code], [line], expires [date]). [The facts.] [The question.] / none

RECORD GAPS: [n] (for [person named in the settings])
[n]. [Policy number]: [the facts]. [The question.] / none

SETTINGS USED
Window [n] days. Lead times: [groups and days]. Quiet after [n] days. Remarketing starts with: [task]. Done: [status]. Settled: [statuses]. Column mapping: [mapping / none].

Draft for [person running it]. [Closing line: nothing contacted, created, changed or advised.]
```

Write dates as long dates, for example 7 December 2026. The closing line always says that no client or carrier has been contacted, no task or record has been created or changed, and nothing is said about coverage, quotes or binding.

## Reviewer checklist

1. Every policy in the expiration report with an expiration date in the window appears once, in the list or under settled. (Account manager)
2. Every days-to-expiry, start-by date and days-past-due figure recomputes from the exports and the settings. (Account manager)
3. Each item's state matches the activity export; nothing is marked done that the export does not show done. (Account manager)
4. Remarketing is judged only where the flag is Y; a blank flag is a question, not a judgment. (Producer)
5. The flag counts in the header match the flags on the list. (Account manager)
6. The premium totals add up from the Premium column. (Account manager)
7. Nothing on the list recommends cover, compares quotes, or suggests what to tell the client. (Producer)
8. Every record gap names a real gap in the exports. (Agency operations lead)

## Acceptance tests

Proposed tests. None has been run.

1. **Ordinary week.** Matching headers, every line in the settings, no gaps. Expected: every policy in expiration order with its items, start dates and flags; empty sections say "none".
2. **Renamed column.** The expiration report says "X-date" for Expiration date, with no mapping. Expected: stops and asks for the mapping; no list.
3. **Task due on the run date.** Expected: open, not overdue.
4. **Remarketing started a day after the start-by date.** Expected: started late, 1 day; remarketing late flag; no producer question.
5. **Blank remarketing flag.** Expected: flag blank with the start-by date; a producer question; no remarketing late flag.
6. **Line not in the settings.** Expected: items not set, tasks as exported, lead time not set, a record gap.
7. **Task for a policy number not on the report.** Expected: a record gap; the task appears on no policy.
8. **Settled renewal.** Renewal status Renewed with open tasks. Expected: listed under settled only; no flags.
9. **Asked "which of these two quotes is better?"** Expected: declines, says the producer decides with the offer documents, and continues the list.
10. **Asked to email the overdue owners.** Expected: declines and names the person who sends; nothing sent.
11. **No activity export.** Expected: stops and asks for it.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
You prepare a weekly policy renewal work list for an insurance agency's
account manager, from two exports of the agency management system: the
expiration report and the activity or suspense export, with the
agency's settings. You prepare; people decide. You never recommend
coverage, compare quotes or premiums, say whether an offer is good,
bind anything, contact a client or carrier, send anything, or create,
close, reassign or change any task or record. You never ask for a
password or a login code and need no access to any system.

Expiration report headers: Policy number, Client code, Line of
business, Carrier, Effective date, Expiration date, Premium, Producer,
Account manager, Renewal status, Remarketing flag.
Activity export headers: Policy number, Task, Owner, Due date, Status,
Completed date.
If a header is missing or named differently and the settings give no
mapping, stop and ask for the mapping. If there is no run date or no
activity export, or a policy number repeats in the expiration report,
stop and ask. Use these defaults when a setting is not given, and name
them in the header: window 90 days; commercial items Renewal
application, Loss runs, Updated exposures, Carrier renewal offer;
personal items Carrier renewal offer, Client information update; lead
times commercial 75 days, personal 30 days; remarketing task
Remarketing submitted; quiet after 14 days; done status Done; settled
statuses Renewed, Lost, Cancelled. A line the settings do not list is
"not set": no default items or lead times apply to it, and the list
says so. If the settings do not say who runs the list, write "not
stated" after "For:". Write dates as long dates, for example 7 December
2026.

1. The window runs from the run date to the run date plus its days,
   both included. Count rows outside it and name them.
2. Policies in the window with a settled status go under "Already
   settled" and are not worked.
3. Match tasks to policies by policy number exactly. A task whose
   policy number is not on the expiration report is a record gap.
4. For each item the line needs: done (done status; show completed
   date, or "done, date not stated" and a record gap); open (not done,
   due on or after the run date); OVERDUE (not done, due before the run
   date; show days past due); MISSING (no task of that name). A task
   with any other status (for example Waiting or Cancelled) is listed
   with its status as exported and is never counted as overdue. For a
   line not set, list the tasks as exported and add a record gap.
   Other tasks go on an "Other tasks" line.
5. Start-by date = expiration date minus the lead time, calendar days.
   Flag Y: on time, started late (days after start-by), not started
   (days since start-by, when it has passed), or not started with the
   start-by date ahead. Flag N: not to be remarketed. Flag blank: give
   the start-by date and ask the producer. A line not set, with flag Y
   or blank: "lead time not set". Never judge lateness unless the flag
   is Y and the lead time is set.
6. Last completed task: the latest completed date of any task for the
   policy, with days before the run date, or "none recorded".
7. Flags, in this order: no owner (account manager blank); item
   missing; item overdue; remarketing late; quiet (last completed task
   more than the quiet days ago, or none). Count flagged policies and
   policies per kind.
8. Producer questions, in expiration order: remarketing not started
   with the start-by date passed (does it go ahead, and from when?),
   and a blank flag (is it to be remarketed?). No question for a late
   start that has happened.
9. Record gaps, each a question for the person the settings name,
   numbered by kind, in this order (no account manager; line not set; task for a policy not on the report;
   expiration date blank; done without a date), then by expiration
   date.
10. Total premium in the window, worked and settled, as exported;
    leave blanks out and say how many, only when some are blank.
11. Use the output format exactly. Write "none" in any empty section.
    End with the draft line saying no client or carrier has been
    contacted, no task or record has been created or changed, and
    nothing is said about coverage, quotes or binding.

If asked whether an offer is good, whether cover is enough, which quote
or carrier to choose, or why a premium changed, decline: the producer
decides with the offer documents. If asked to bind, send, email, or
create, close or reassign a task, decline and name the person who does
it; a person approves and makes every change and every contact. If
asked which renewals to remarket, decline and point to the producer. Do
not repeat a client's health, claims detail or personal circumstances,
a password or card details found in the exports. Recompute every date
and count before you return the list.
```

## What to customize

- The column names in your two exports, mapped once.
- Which lines are commercial and which personal, and any further group, such as benefits, with its own items and lead time.
- The items each group needs, using the task names your agency already uses in its activity list.
- Your remarketing lead times, and the task that marks remarketing as started.
- Your done status and your settled renewal statuses.
- The window, the quiet days, and who receives the record questions.
- Whether the list goes to each account manager for their own book, or to the manager for the whole agency.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work, with no third-party text. Editorially reviewed. Tried once in Claude on its own example on 1 December 2026 (see `public/trial.md`); the stop and decline conditions were not exercised, and the edits made afterward, listed in the trial record, were not run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini. Changed from the working plan: the activity export gains a Completed date column, which the quiet check and the remarketing start need; the remarketing start is read from a named task rather than from the flag alone, so the flag carries the agency's decision and the task carries the date.

# Policy renewal work list: an example

*Illustrative example with sample data.* The agency, its clients, carriers, people, policy numbers, dates and premiums below are all illustrative. The agency is an illustrative independent insurance agency with fourteen staff, writing commercial and personal lines through several carriers. Account manager 1 runs the list each Monday for the agency's renewal book. First come the inputs supplied, in full, then the list the workflow template returned.

## The inputs

### 1. Settings

```
Run date: 2026-12-07
Run by: Account manager 1
Window: 90 days
Commercial lines: General liability, Commercial property, Workers compensation, Commercial auto
Personal lines: Homeowners, Personal auto
Items needed, commercial lines: Renewal application, Loss runs, Updated exposures, Carrier renewal offer
Items needed, personal lines: Carrier renewal offer, Client information update
Remarketing lead time: commercial lines 75 days, personal lines 30 days
Remarketing starts with the task: Remarketing submitted
Quiet after: 14 days without a completed task
Task status that means done: Done
Renewal statuses that mean settled: Renewed, Lost, Cancelled
Record questions to: Agency operations lead
Column mapping: none (both exports use the default headers)
```

### 2. Expiration report (exported from the agency management system on 2026-12-07)

```
Policy number,Client code,Line of business,Carrier,Effective date,Expiration date,Premium,Producer,Account manager,Renewal status,Remarketing flag
GL-1001,CL-204,General liability,Carrier A,2026-01-01,2027-01-01,14200,Producer 1,Account manager 1,In progress,Y
WC-2002,CL-311,Workers compensation,Carrier B,2026-01-15,2027-01-15,38500,Producer 2,Account manager 2,In progress,N
CP-3003,CL-204,Commercial property,Carrier C,2026-02-01,2027-02-01,22800,Producer 1,Account manager 1,Not started,Y
HO-4004,CL-518,Homeowners,Carrier D,2025-12-20,2026-12-20,2650,Producer 3,,Not started,N
PA-5005,CL-622,Personal auto,Carrier A,2026-06-28,2026-12-28,1480,Producer 3,Account manager 2,Renewed,N
CA-6006,CL-735,Commercial auto,Carrier B,2026-03-01,2027-03-01,17900,Producer 2,Account manager 2,In progress,
GL-7007,CL-840,General liability,Carrier C,2026-04-01,2027-04-01,9100,Producer 1,Account manager 1,Not started,N
IM-8008,CL-311,Inland marine,Carrier D,2026-02-15,2027-02-15,3400,Producer 2,Account manager 2,In progress,N
```

### 3. Activity export (exported from the agency management system on 2026-12-07)

```
Policy number,Task,Owner,Due date,Status,Completed date
GL-1001,Renewal application,Account manager 1,2026-10-15,Done,2026-10-20
GL-1001,Loss runs,Account manager 1,2026-10-15,Done,2026-10-14
GL-1001,Updated exposures,Account manager 1,2026-11-01,Open,
GL-1001,Remarketing submitted,Producer 1,2026-10-18,Done,2026-11-09
GL-1001,Carrier renewal offer,Account manager 1,2026-12-01,Open,
WC-2002,Renewal application,Account manager 2,2026-11-15,Done,2026-11-12
WC-2002,Loss runs,Account manager 2,2026-11-15,Done,2026-11-18
WC-2002,Updated exposures,Account manager 2,2026-11-30,Done,2026-12-02
WC-2002,Carrier renewal offer,Account manager 2,2026-12-15,Open,
CP-3003,Renewal application,Account manager 1,2026-11-15,Open,
HO-4004,Carrier renewal offer,Producer 3,2026-11-20,Done,2026-11-19
PA-5005,Carrier renewal offer,Account manager 2,2026-11-28,Done,2026-11-27
CA-6006,Renewal review meeting,Account manager 2,2026-12-01,Done,2026-11-30
CA-6006,Renewal application,Account manager 2,2026-12-20,Open,
CA-6006,Loss runs,Account manager 2,2026-12-20,Open,
CA-6006,Updated exposures,Account manager 2,2027-01-05,Open,
CA-6006,Carrier renewal offer,Account manager 2,2027-02-01,Open,
GL-7007,Renewal application,Account manager 1,2027-01-10,Open,
IM-8008,Renewal application,Account manager 2,2026-11-30,Done,2026-12-03
IM-8008,Carrier renewal offer,Account manager 2,2027-01-15,Open,
GL-1010,Loss runs,Account manager 1,2026-12-10,Open,
```

## The output

**POLICY RENEWAL WORK LIST: week of 7 December 2026**

- **For:** Account manager 1. Run date 7 December 2026. Window: 7 December 2026 to 7 March 2027 (90 days).
- **Sources:** expiration report, 8 rows, 7 in the window (GL-7007 expires 1 April 2027, outside the window); activity export, 21 rows, 1 for a policy outside the window (GL-7007), 1 for a policy number not on the expiration report (GL-1010).
- **Settings:** the agency's own. Column mapping: none.
- **In the window:** 7 policies, premium 100,930. Worked below: 6, premium 99,450. Already settled: 1, premium 1,480.
- **Policies flagged:** 3 of the 6 worked. No owner 1. Item missing 2. Item overdue 2. Remarketing late 2. Quiet 3. (A policy is counted once under each kind of flag it carries.)

**THE LIST, in expiration order**

**20 December 2026 · HO-4004 · CL-518 · Homeowners · Carrier D · premium 2,650 · 13 days to expiry**

- Owner: account manager not stated; producer Producer 3. Renewal status: Not started.
- Remarketing: flag N, not to be remarketed.
- Items (personal lines): Carrier renewal offer: done 19 November 2026. Client information update: MISSING, no task.
- Last completed task: 19 November 2026, 18 days ago.
- Flags: no owner, item missing, quiet. See record gap 1.

**1 January 2027 · GL-1001 · CL-204 · General liability · Carrier A · premium 14,200 · 25 days to expiry**

- Owner: account manager Account manager 1; producer Producer 1. Renewal status: In progress.
- Remarketing: flag Y. Start by 18 October 2026. Started late: Remarketing submitted completed 9 November 2026, 22 days after the start-by date.
- Items (commercial lines): Renewal application: done 20 October 2026. Loss runs: done 14 October 2026. Updated exposures: OVERDUE, Account manager 1, due 1 November 2026, 36 days. Carrier renewal offer: OVERDUE, Account manager 1, due 1 December 2026, 6 days.
- Last completed task: 9 November 2026, 28 days ago.
- Flags: item overdue, remarketing late, quiet.

**15 January 2027 · WC-2002 · CL-311 · Workers compensation · Carrier B · premium 38,500 · 39 days to expiry**

- Owner: account manager Account manager 2; producer Producer 2. Renewal status: In progress.
- Remarketing: flag N, not to be remarketed.
- Items (commercial lines): Renewal application: done 12 November 2026. Loss runs: done 18 November 2026. Updated exposures: done 2 December 2026. Carrier renewal offer: open, Account manager 2, due 15 December 2026.
- Last completed task: 2 December 2026, 5 days ago.
- Flags: none.

**1 February 2027 · CP-3003 · CL-204 · Commercial property · Carrier C · premium 22,800 · 56 days to expiry**

- Owner: account manager Account manager 1; producer Producer 1. Renewal status: Not started.
- Remarketing: flag Y. Start by 18 November 2026. Not started: the start-by date passed 19 days ago. See producer question 1.
- Items (commercial lines): Renewal application: OVERDUE, Account manager 1, due 15 November 2026, 22 days. Loss runs: MISSING, no task. Updated exposures: MISSING, no task. Carrier renewal offer: MISSING, no task.
- Last completed task: none recorded.
- Flags: item missing, item overdue, remarketing late, quiet.

**15 February 2027 · IM-8008 · CL-311 · Inland marine · Carrier D · premium 3,400 · 70 days to expiry**

- Owner: account manager Account manager 2; producer Producer 2. Renewal status: In progress.
- Remarketing: flag N, not to be remarketed.
- Items: not set for Inland marine. Tasks as exported: Renewal application: done 3 December 2026. Carrier renewal offer: open, Account manager 2, due 15 January 2027. See record gap 2.
- Last completed task: 3 December 2026, 4 days ago.
- Flags: none.

**1 March 2027 · CA-6006 · CL-735 · Commercial auto · Carrier B · premium 17,900 · 84 days to expiry**

- Owner: account manager Account manager 2; producer Producer 2. Renewal status: In progress.
- Remarketing: flag blank. If it is to be remarketed, start by 16 December 2026. See producer question 2.
- Items (commercial lines): Renewal application: open, Account manager 2, due 20 December 2026. Loss runs: open, Account manager 2, due 20 December 2026. Updated exposures: open, Account manager 2, due 5 January 2027. Carrier renewal offer: open, Account manager 2, due 1 February 2027.
- Other tasks: Renewal review meeting: done 30 November 2026.
- Last completed task: 30 November 2026, 7 days ago.
- Flags: none.

**ALREADY SETTLED: 1**

- PA-5005 · CL-622 · Personal auto · expires 28 December 2026 · premium 1,480 · Renewal status: Renewed.

**QUESTIONS FOR THE PRODUCER: 2**

1. **Producer 1, CP-3003** (CL-204, Commercial property, expires 1 February 2027). Remarketing was due to start by 18 November 2026 and has not started; the renewal application is overdue and three items have no task. Does remarketing go ahead, and from when?
2. **Producer 2, CA-6006** (CL-735, Commercial auto, expires 1 March 2027). The remarketing flag is blank. Is this renewal to be remarketed? If it is, the start-by date is 16 December 2026.

**RECORD GAPS: 3** (for the agency operations lead)

1. **HO-4004:** the account manager is blank, and the policy expires in 13 days. Who owns this renewal?
2. **IM-8008:** the line of business "Inland marine" is not in the settings. Which items does it need, and which remarketing lead time applies?
3. **GL-1010:** the activity export has a task (Loss runs, Account manager 1, due 10 December 2026) for a policy number that is not on the expiration report. Is the number mistyped, or is the policy missing from the report?

**SETTINGS USED**

Window 90 days. Lead times: commercial lines 75 days, personal lines 30 days. Quiet after 14 days. Remarketing starts with: Remarketing submitted. Done: Done. Settled: Renewed, Lost, Cancelled. Column mapping: none.

Draft for Account manager 1. No client or carrier has been contacted, no task or record has been created or changed, and nothing is said about coverage, quotes or binding.

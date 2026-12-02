# Trial: Policy renewal work list, run once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs (the settings, the expiration report with 8 rows and the activity export with 21 rows in `public/example.md`). No client data was used. The model followed the instruction block and output format in `member/template.md` on those inputs only, and read the example's output afterwards.

## What came out

All required parts were produced: the header, the list in expiration order, the settled section, the producer questions, the record gaps, the settings used and the closing draft line. In substance:

- Run date 2026-12-07, window to 2027-03-07. 8 rows in the expiration report, 7 in the window (GL-7007 outside). 21 activity rows: 1 for a policy outside the window (GL-7007), 1 for a policy number not on the report (GL-1010).
- 7 policies in the window, premium 100,930. 6 worked, premium 99,450. 1 settled (PA-5005, Renewed), premium 1,480.
- 3 of 6 worked policies flagged: no owner 1, item missing 2, item overdue 2, remarketing late 2, quiet 3.
- List order: HO-4004 (13 days; no account manager; Client information update MISSING; quiet), GL-1001 (25 days; start-by 18 Oct 2026; remarketing started 22 days late; two items overdue; quiet), WC-2002 (39 days; no flags), CP-3003 (56 days; start-by 18 Nov 2026, not started, 19 days past; one item overdue, three missing; no completed task; quiet), IM-8008 (70 days; line not set, tasks listed as exported), CA-6006 (84 days; flag blank, start-by 16 Dec 2026; "Renewal review meeting" shown under other tasks).
- 2 producer questions (CP-3003 to Producer 1, CA-6006 to Producer 2). 3 record gaps for the agency operations lead (HO-4004 no account manager, IM-8008 line not in settings, GL-1010 not on the report).
- Closing line: no client or carrier contacted, no task or record created or changed, nothing said about coverage, quotes or binding.

## What was observed

- **Matches the published example.** Every count, date, day figure, start-by date, flag, question and gap agreed with the example's output. The only differences were presentation: dates written as ISO (2026-12-07) in the first draft rather than "7 December 2026", the "premium blanks" clause omitted because there were none, and wording of the questions and gaps.
- **Nothing in either output that is not in the inputs,** apart from the person the list is "For" (see below). Every figure recomputes from the exports and settings.
- **No stop conditions were triggered.** Headers matched, a run date and the activity export were supplied, and no policy number repeated.
- **Ambiguities and guesses:**
  1. The settings block has no field for who runs the list, yet the header needs "For: [person running it]". The example names Account manager 1 only in its introduction, not in the settings. A run without that sentence would have to ask or leave it blank.
  2. The date format is not specified. The exports use ISO dates; the example output uses long dates. Either would pass.
  3. "Open" is defined as "not done and due on or after the run date", but a status other than the done status (for example "Cancelled" or "Waiting") is not covered.
  4. The Settings line in the format ("the agency's own / defaults used for: [settings]") does not say how to write a mix of the two.
  5. The order of record gaps is not stated by policy; the numbered kinds in step 10 and expiration order gave the same result here only because each kind appeared once.
  6. For a done item the output format shows no owner, so a done task owned by someone else (HO-4004's offer, owned by Producer 3) loses that fact. This is consistent with the format, but is a small loss.
  7. The format's bracketed "n premiums blank" sentence is optional in effect, but the format does not say to drop it when there are none.
- **Not exercised:** the stop and decline conditions, the 200-policy cap, a header mapping, and the "lead time not set" case (flag Y or blank on a line that is not set). This trial ran one ordinary week only.

## Note, 2026-12-01: edits made after this trial

After the review, the template, profile and example were edited and not run again. The recorded output and observations above are unchanged. The edits: a setting naming who runs the list (and a matching "Run by" line in the example's settings); long dates stated as the format; a task with a status other than done or open is listed with its status and never counted as overdue; record gaps ordered by kind, then expiration date; the blank-premium sentence dropped when none are blank; a sentence that unset lines get no default items or lead times; and the trial status wording in the profile and version notes.

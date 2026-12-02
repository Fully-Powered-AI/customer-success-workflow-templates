# Policy renewal work list

Every policy expiring in the window from your agency's exports: items still needed, owners, late remarketing and quiet files. The producer decides.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Policy renewal work list on our website](https://fullypowered.ai/workflows/policy-renewal-work-list/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Customer success and account management · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/policy-renewal-work-list/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list)*

## The outcome

Every renewal in the window sits on one list, in expiration order, so the policy expiring soonest is the one read first. For each policy the list shows the items it still needs for your agency's way of working, such as the renewal application, loss runs, updated exposures and the carrier's renewal offer, each marked done, open, overdue or missing.

Each policy shows its account manager and producer, and a renewal with no owner is flagged instead of left for someone to notice. Where the agency has decided to remarket, the list works out the date remarketing should have started from your own lead time for that line, and says whether it started on time, started late or has not started. A file where nothing has been completed for too long is marked quiet.

The decisions that are the producer's are written as questions for the producer, and the gaps in the records as questions for whoever keeps them. The list reads dates, owners and task statuses. It recommends no coverage, compares no quotes, binds nothing and contacts no client or carrier. The account manager and producer decide remarketing and what to tell the client.

## Who starts the work, and when

The account manager, or the commercial lines or personal lines manager, runs it once a week, usually on Monday, from that morning's two exports. The producer reads the questions addressed to them. The agency operations lead, or whoever keeps the agency management system's records, answers the record questions.

## What they supply

- **The expiration report from your agency management system:** one row per policy expiring soon, with its policy number, client code, line of business, carrier, effective and expiration dates, premium, producer, account manager, renewal status and remarketing flag.
- **The activity or suspense export from the same system:** one row per renewal task, with its policy number, task, owner, due date, status and completed date.
- **The settings:** the run date, how many days ahead to look (90 by default), the remarketing lead time for each line, how many days without a completed task make a file quiet (14 by default), which items each line needs, and the name of the task that marks remarketing as started.

It works from the exports a person takes from the system. It needs no connection to your agency management system and never asks for a password or a login code. If the column headers in an export do not match the ones it expects, it stops and asks you to match them once.

## What comes out

One list in a fixed order:

1. **The header:** the window, the sources, how many policies expire in it and their total premium, and how many policies carry each kind of flag.
2. **The list, in expiration order:** each policy with its days to expiry, its owners, its renewal status, its remarketing start, each item it needs, its last completed task and its flags.
3. **Already settled:** policies in the window whose renewal status your agency treats as finished.
4. **Questions for the producer:** a remarketing start that has passed with nothing started, and a remarketing flag left blank.
5. **Record gaps:** a policy with no account manager, a line with no items set, and a task whose policy number is not on the expiration report, each written as a question.
6. **The settings used,** so next week's list can be compared with this one.

A good list can be checked line by line against the two exports, with nothing on it that the exports and settings do not say.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Customer success and account management](https://fullypowered.ai/functions/customer-success-and-account-management/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), where account managers carry the renewal book and keep each client's policies in force.
- [Sales](https://fullypowered.ai/functions/sales/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), where producers own the client relationship and decide when a renewal goes back to market.
- [Insurance](https://fullypowered.ai/industries/insurance/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), where an agency or broker renews hundreds of policies a year and a late start on a commercial account cannot be made up in the last week.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), where the renewal book has run on each account manager's own suspense list.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), when the book grows faster than the account managers can watch it by memory.

It is not [Renewal risk review](https://fullypowered.ai/workflows/renewal-risk-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list), which rates churn risk on a company's own customer agreements against warning signs and proposes a next step for each account at risk. This list tracks the work of preparing each insurance policy's renewal before it expires, from the agency's own system. It is not [Business insurance renewal review](https://fullypowered.ai/workflows/business-insurance-renewal-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list) either: that is the policyholder's side of the same renewal, a pack the insured business takes to its broker. This is the agency's side.

## What has to change for your company

- **Your column names,** matched once to the ones the list expects, for both exports.
- **Your lines and their items:** which lines count as commercial and which as personal, and which items each needs before it renews.
- **Your remarketing lead times** by line, and the task name your agency uses when remarketing starts.
- **Your status words:** which task status means done, and which renewal statuses mean the renewal is settled.
- **How many days ahead to look,** and how many days without a completed task make a file quiet.
- **Who runs the list,** who receives the record questions, and which day the list is run.
- **Your AI product.** It runs in ChatGPT, Claude, Copilot or Gemini from the exports you supply.

## What has been checked

FullyPowered AI wrote this workflow template in its own words from its own account of the work. It was editorially reviewed on 1 December 2026. It was tried once in Claude on its own example on 1 December 2026; the record of that run is published with it, and lists the small edits made afterward that have not been run again. That run covered one ordinary week and did not reach the stop or decline conditions. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on a past week your account managers remember, with hard cases written in advance: a renamed column, a task due on the run date, a remarketing flag left blank, a line of business not in the settings, a task for a policy that is not on the expiration report, and a request to say which quote is better. The account manager checks every date and status against the exports before anyone relies on the list. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 1 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 1 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Renewal risk review](../renewal-risk-review/)
- [Business insurance renewal review](https://fullypowered.ai/workflows/business-insurance-renewal-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list)
- [Contract renewal and notice register](https://fullypowered.ai/workflows/contract-renewal-notice-register/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=customer-success-policy-renewal-work-list&from=gh-policy-renewal-work-list).

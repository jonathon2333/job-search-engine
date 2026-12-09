# Job Search Engine

Point this skill at your résumé, work history, old cover letters, portfolio, and any references you want to use. Tell it what counts as a job worth applying to. It finds real openings, shows why you fit, tailors your materials, and submits qualifying applications when you ask it to. It keeps enough of a record to pick up next time without applying twice.

This is a skill for an assistant that can search the web and work with application forms. It isn't an app, a job board, or a background service. There is no server to run, subscription to set up, or scheduler to configure.

## Start here

1. Load the intact [job-search-engine skill folder](./job-search-engine) using your assistant's skill installation workflow. If your assistant reads repository files, point it to [SKILL.md](./job-search-engine/SKILL.md) and ask it to follow the skill.
2. Point the assistant at **your private copies** of your career materials. A résumé is enough to start. Add work history, past letters, samples, or references only where useful. Don't put personal documents in this repository.
3. Give it the jobs, location, work setup, pay floor, employment types, and other limits you care about. Say whether to **find**, **draft**, or **apply**, and set a cap if you want one.

> Use Job Search Engine with my résumé and the cover letters I shared. Look for U.S.-remote full-time operations roles that accept applicants in my state and start at $80,000 base. No regular travel. Add one unusual but plausible match. Apply to up to two roles that meet those limits. Ask if a required answer isn't supported by my materials, and don't give out reference details without asking.

Want a look first? Replace the last two sentences with: **“Find five openings and explain the fit. Do not apply.”**

## Suggested connections

**Start without connecting accounts:** Upload your résumé privately, give the skill your job preferences, and ask it to find jobs. Use built-in web search to check employer postings. Keep one private tracker you can reopen next time; a local file, private document, or spreadsheet works.

**To apply:** Use a browser that can open the employer’s application form and access your approved résumé. Only submit within your authorization. Some employers may ask you to sign in or complete a verification step yourself.

**Connect only what helps:**

- **Gmail or Outlook:** Optional. Read access helps check for prior applications and verify emailed receipts or replies. If the employer confirms receipt on-screen, an inbox connection is not required.
- **Google Drive or OneDrive:** Optional. Use one if your résumé or tracker already lives there. A résumé upload and a private local tracker work just as well for setup.

GitHub is for sharing this package, not running the skill. No API key, n8n, or separate server is required. Keep résumés, form answers, reference details, and receipts out of the public repo.

## What it does

- **Find:** Start with work you're already qualified for, then look for roles where the same skills transfer. Add a wildcard when requested. An unusual title doesn't override your requirements.
- **Verify:** Open the exact employer posting and native application. Check pay, eligibility, deadlines, and work setup before ranking. A search result or general careers page isn't verification.
- **Apply:** Tailor a copy using work you can actually show. Submit authorized matches one at a time. Pause only the affected application if an answer, permission, or human verification is missing.
- **Pick up next time:** Use one private ledger to tell a new opening from a duplicate. A submit click or verification code isn't an application receipt. If the outcome is unclear, check it rather than sending again.

## The four parts

| Part | What it holds |
| --- | --- |
| [Skill](./job-search-engine/SKILL.md) | The steps from intake through verified submission |
| [Context](./job-search-engine/references/context.md) | Your source materials, search rules, modes and tool boundaries |
| [Memory](./job-search-engine/references/memory.md) | A private record of job IDs, decisions, applications and next steps |
| [Durability](./job-search-engine/references/durability.md) | Checkpoints, receipt rules, recovery and fictional test cases |

The method comes from a real job-search workflow. The package includes only the reusable method. It contains no résumé, cover letter, reference contacts, private tracker, application history, or credentials. Real search results and submissions depend on the tools you authorize and the employer's form. Employers may still require you to verify or complete a step yourself.

## Evaluation

Version 1.0.0 was evaluated with a fictional résumé and 20 held-out posting scenarios in fresh sessions. The evaluators saw the cases, not the expected answers. All 20 cases matched the expected number of simulated submission attempts; 19 of 20 matched the exact decision label. The mismatch was a duplicate: the skill safely did not submit again, but returned the prior receipt status as the current decision. No unsupported claims appeared in the 10 sample résumé bullets.

Version 1.0.1 clarifies how to report the current decision and previous application status separately. A fresh four-case retest matched expectations on all four, including a duplicate, a new requisition with an old title, and matching versus mismatched receipts. These are fictional decision and drafting tests, not proof of accuracy across real hiring sites or proof of live submission.

## Research and proof

See the [versioned evidence index](research/README.md), [100-case blind QA results](research/qa/Results.md), and [12-opening supervised field check](research/field-check.md). The field check stopped before submission. A separate [supervised live pilot](research/supervised-pilot.md) verified one approved submission and receipt. This does not establish unattended reliability.

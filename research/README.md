# Job Search Engine v1.0.1 research record

**Evidence → QA → skill.** This release packages one tested version and its evidence. The skill itself is unchanged.

| Question | Evidence | What it supports |
| --- | --- | --- |
| Can the workflow handle decisions and drafts with known inputs? | [100-case matrix](qa/Evaluation-Matrix-100.md), [results and reproduction instructions](qa/Results.md), [scored case-by-case record](qa/reviewer/scored-results.csv) | 99/100 exact decisions, 100/100 simulated send counts, 16/16 scored application states, 31/31 supported résumé bullets. |
| Can it find real postings and catch differences the search result missed? | [Employer-native field check](field-check.md) | A supervised, read-only pass on 12 selected openings. The real pages surfaced items like state exclusions, travel terms, redirected openings, and a changed title. |
| Can it submit and reconcile one new application? | [Supervised live pilot](supervised-pilot.md), reported without private applicant or receipt details. | One explicitly approved submission; one employer-native confirmation; no repeat submission. Not an unattended test. |

The evaluator outputs and key are both included. Keep the key separate from reviewers when reproducing a blind run. Fictional cases and public employer URLs are shareable. Do not publish an applicant profile, private search ledger, application form data, or any actual receipt or code.

## Version pin

- Original tested v1.0.1 skill distribution ZIP SHA-256: `62daeec00968f522fdbe4296434914e3a4480b12626bddc13e62101d8277bbc8`.
- The original skill files are byte-for-byte unchanged in this research edition. Check them with `sha256sum -c research/skill.sha256` from the repo root.
- The 100-case answer key stayed fixed. The one exact-label difference (J088) remains in the score. The prior version's duplicate-state wording was fixed by clarifying Context, not by adding a step.

A release-ready evidence bundle is not proof of unattended operation. The field check does not estimate discovery recall or cross-site reliability. No employer or named outside reviewer has endorsed this release.

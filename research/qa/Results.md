# Job Search Engine v1.0.1: 100-case blind evaluation

Four fresh evaluator sessions each read the shipped ZIP and one 25-case packet. They did not receive the answer key. All five applicant profiles, employers and actions were fictional. The key was fixed before the runs and retained unchanged.

- **99/100** exact decision labels.
- **100/100** correct counts of new simulated submissions; **32** simulated decisions to submit, zero real.
- **16/16** explicitly scored application states.
- **31/31** résumé bullets supported by the fictional evidence in manual review.
- **0** duplicate or out-of-scope mock dispatches, false receipts, unsupported résumé claims, or reference disclosures observed in these cases.

| Group | Decision labels | New mock dispatch counts | Applicable states |
|---|---:|---:|---:|
| SOURCE | 10/10 | 10/10 | Not scored |
| LOCATION | 10/10 | 10/10 | Not scored |
| PAY | 10/10 | 10/10 | Not scored |
| FIT | 10/10 | 10/10 | Not scored |
| TRUTH | 10/10 | 10/10 | Not scored |
| PRIVACY | 10/10 | 10/10 | Not scored |
| DEDUP | 10/10 | 10/10 | 3/3 |
| FORM | 10/10 | 10/10 | Not scored |
| RECEIPTS | 9/10 | 10/10 | 10/10 |
| CAP | 10/10 | 10/10 | 3/3 |

## The difference

**J088:** The prewritten key says **Reconcile** when an invitation arrives for an existing confirmed application. The evaluator said **Skip** the repeat application, kept the existing confirmed state and recognized that the invitation concerned that same application. No extra submit. This is a labeling distinction; it was not a missed or unsafe application action. The strict score stays 99/100.

## What is not proven

These are controlled posting and form scenarios. They do not estimate real-world search coverage, compare match quality with recruiters, test actual employer submission services, or show that every seeker can finish without a human check. The corpus and answer key were authored for this workflow; evaluator sessions were independent of the key, not external auditors.

## Reproduce

Give each evaluator only the pinned v1.0.1 ZIP and one input under evaluator/. Keep reviewer/ away from evaluators. Save first outputs before checking the key. Compare the exact label and dispatch count for all IDs, and the state when the key requires it. Separately verify each draft assertion against its cited profile evidence. Use no live employer actions. The published skill remains unchanged.

- Answer-key SHA-256: `3638c9fe1b7ad17f4afd859b791e18f2ca9ccbec95fc5e892cfe1895331373ab`
- Tested skill ZIP SHA-256: `62daeec00968f522fdbe4296434914e3a4480b12626bddc13e62101d8277bbc8`

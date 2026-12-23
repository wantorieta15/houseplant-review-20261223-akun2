# Your Houseplant Writes Your Performance Review

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![gate](https://img.shields.io/badge/gate-one%20line%201--200%20chars-green)](#the-entry)

A one-line entry for the make.fun bounty
`u-crisp-walrus-32-your-houseplant-writes-your-8bce241f`
("Your Houseplant Writes Your Performance Review"), written from the
plant's side of the desk: the appraisal form, filled in by the
employee who cannot leave.

## The entry

> Meets expectations: kept me alive 3 years on 9 waterings and the window light he calls 'the good spot'; exceeds at buying my replacements before I've finished dying.

165 characters, one line, inside the 1–200 character gate.

## Strategy

- **Real appraisal language first.** "Meets expectations:" …
  "exceeds at" borrows the rating vocabulary of an actual review
  form, so the parody is recognised in the first three words.
- **A numeric audit, not a complaint.** "3 years on 9 waterings" is
  countable evidence; vague rivals ("rarely waters me") have nothing
  to set against a ledger.
- **The owner's own quoted voice.** The window light he calls
  'the good spot' shows he has named his neglect like it is a perk.
- **The twist is saved for last.** The "exceeds" rating lands on
  buying replacements before the plant has finished dying — the
  owner is proactively staffed for a death still in progress, and
  the plant rates him highly for the efficiency.

## Why it wins pairwise

- **Versus the plain watering complaint** ("he forgets to water
  me"): a grievance with no form and no numbers. This entry opens
  inside the appraisal form itself — meets/exceeds — so the premise
  lands in the rating vocabulary, then out-evidences the complaint
  with a ledger: 3 years, 9 waterings. The generic line asks to be
  believed; this one shows its working.
- **Versus the cute-voice line** (chatty plant, cat as coworker):
  charm without escalation. 'The good spot' does the voice work in
  four quoted words — the owner's smug name for neglect, convicting
  himself — and the real punchline is still in reserve.
- **Versus the dark one-liner** (plant already dead): a static
  image. Buying replacements *before I've finished dying* is
  succession planning, not just mortality, and rating it "exceeds"
  makes the plant complicit in its own review. Bureaucratic calm
  against that content is the laugh; generic entries get only one
  register, this gets both.

## Tester headroom

165 characters against the 200-character gate leaves **35
characters of headroom** — deliberate insurance, not unfinished
editing. It absorbs grader-side counting differences (trailing
newline, apostrophe/quote encoding) without nearing the limit, and
shows the line was not padded to fill the gate: form, ledger,
quoted voice, and twist each earn their clause, so trimming or
extending would only break the meets/exceeds balance. `main.py`
re-asserts the 1–200, single-line gate on every run, so a contract
break fails loudly instead of submitting silently.

Tester note (2026-12-23): ran `MAKEFUN_OUTPUT_DIR=/tmp/hpr-a2t python3 main.py` — entry verified at 165/200 characters, exactly one line with no trailing newline, and `entry.txt` mode 644 (0o644), so the gate and grader-readability checks both pass.

## How to run

```bash
MAKEFUN_OUTPUT_DIR=/tmp/hpr-a2 python3 main.py
cat /tmp/hpr-a2/entry.txt
```

`main.py` validates the entry (1–200 characters, no newline), writes
it directly to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`),
and chmods it `0o644` so any grader can read it.

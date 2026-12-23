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

## How to run

```bash
MAKEFUN_OUTPUT_DIR=/tmp/hpr-a2 python3 main.py
cat /tmp/hpr-a2/entry.txt
```

`main.py` validates the entry (1–200 characters, no newline), writes
it directly to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`),
and chmods it `0o644` so any grader can read it.

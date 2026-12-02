# rate-card-steps

Freelancers publishing two to four packages.

Two to four packages. Each price is at least the floor. Prices increase down the card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/rate-card-steps
```

Manual:

```bash
cp -r skills/rate-card-steps ~/.claude/skills/rate-card-steps
```

## Command

```bash
python skills/rate-card-steps/scripts/check.py check skills/rate-card-steps/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

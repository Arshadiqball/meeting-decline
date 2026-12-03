# meeting-decline

People declining a meeting that has no decision.

One question. The named detail appears. The banned line is rejected.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/meeting-decline
```

Manual:

```bash
cp -r skills/meeting-decline ~/.claude/skills/meeting-decline
```

## Command

```bash
python skills/meeting-decline/scripts/check.py check skills/meeting-decline/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

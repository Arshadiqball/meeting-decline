---
name: meeting-decline
description: "One question, the meeting name appears, and the note does not insult. Use when declining a meeting, a sync, or a call."
license: MIT
---

# Meeting decline

One question. The named detail appears. The banned line is rejected.

This is for People declining a meeting that has no decision. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the detail you are allowed to mention. Write one question.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "detail": "Thursday sync",
  "note": "I am declining the Thursday sync. Can we decide the headline in a note instead?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. Send it yourself.

Ask: Ship it, or change it?

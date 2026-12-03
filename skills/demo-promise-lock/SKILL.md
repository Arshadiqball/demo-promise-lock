---
name: demo-promise-lock
description: "Copies promises from the demo notes. Use when writing a demo recap, a promise list, or a follow-up after a showing."
license: MIT
---

# Demo promise lock

Every promise is a line copied from the demo notes.

This is for People writing the follow-up after a demo. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the demo notes. Copy only promises that were said.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "We will send the sample file on Monday. We will not start build yet.",
  "lines": [
    "We will send the sample file on Monday",
    "We will not start build yet"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the promises.

Ask: Ship it, or change it?

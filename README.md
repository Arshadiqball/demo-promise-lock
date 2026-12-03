# demo-promise-lock

People writing the follow-up after a demo.

Every promise is a line copied from the demo notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/demo-promise-lock
```

Manual:

```bash
cp -r skills/demo-promise-lock ~/.claude/skills/demo-promise-lock
```

## Command

```bash
python skills/demo-promise-lock/scripts/check.py check skills/demo-promise-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

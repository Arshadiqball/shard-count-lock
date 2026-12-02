# shard-count-lock

People stating a shard count from the design note.

The shard count is the number in the design note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/shard-count-lock
```

Manual:

```bash
cp -r skills/shard-count-lock ~/.claude/skills/shard-count-lock
```

## Command

```bash
python skills/shard-count-lock/scripts/check.py check skills/shard-count-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

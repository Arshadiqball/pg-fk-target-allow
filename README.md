# pg-fk-target-allow

People pointing a foreign key at a table that exists.

Every target table is in the schema.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-fk-target-allow
```

Manual:

```bash
cp -r skills/pg-fk-target-allow ~/.claude/skills/pg-fk-target-allow
```

## Command

```bash
python skills/pg-fk-target-allow/scripts/check.py check skills/pg-fk-target-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

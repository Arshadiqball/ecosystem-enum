# ecosystem-enum

People naming the package ecosystem a manifest uses.

The ecosystem is npm, pip, or gomod.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ecosystem-enum
```

Manual:

```bash
cp -r skills/ecosystem-enum ~/.claude/skills/ecosystem-enum
```

## Command

```bash
python skills/ecosystem-enum/scripts/check.py check skills/ecosystem-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

# webhook-sign

People naming the signature header the provider documents.

The header name is copied from the provider doc.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/webhook-sign
```

Manual:

```bash
cp -r skills/webhook-sign ~/.claude/skills/webhook-sign
```

## Command

```bash
python skills/webhook-sign/scripts/check.py check skills/webhook-sign/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?

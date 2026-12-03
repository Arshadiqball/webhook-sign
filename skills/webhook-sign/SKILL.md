---
name: webhook-sign
description: "Checks that the signature header is copied from the provider doc. Use when reviewing a webhook handler."
license: MIT
---

# Webhook signature

The header name is copied from the provider doc.

This is for People naming the signature header the provider documents. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Verify the signature header X-Hub-Signature-256.",
  "line": "X-Hub-Signature-256",
  "anchor": "signature",
  "draft": "Verify the signature header X-Hub-Signature-256."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?

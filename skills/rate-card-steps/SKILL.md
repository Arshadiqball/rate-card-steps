---
name: rate-card-steps
description: "Requires two to four packages whose prices rise in order and sit at or above the floor. Use when building a rate card, a services menu, or packaged offers."
license: MIT
---

# Rate card steps

Two to four packages. Each price is at least the floor. Prices increase down the card.

This is for Freelancers publishing two to four packages. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the packages, the prices, and your floor.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "floor": 400,
  "packages": [
    {
      "name": "Review",
      "price": 400,
      "deliverable": "one written review"
    },
    {
      "name": "Build",
      "price": 1200,
      "deliverable": "one landing page"
    }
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

Show the card in price order.

Ask: Ship it, or change it?

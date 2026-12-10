# Sellbird for DecisionTree Analytics

This repo is a copy of the open-source [Sellbird](https://github.com/ethanplusai/sellbird)
outreach platform (AGPL-3.0, upstream commit `6b118c6`), set up for DecisionTree Analytics.

## Setting it up on your machine

```bash
python3.13 -m venv .venv && source .venv/bin/activate && pip install -e .
claude login                                 # Claude Pro/Max plan
sellbird train https://www.decision-tree.com # writes sellbird.local.yaml + skills/*
cp .env.example .env                         # then add a mailbox + an email verifier
```

The trained files (`sellbird.local.yaml`, `skills/product_knowledge.md`,
`skills/competitive_intel.md`) are gitignored on purpose: this repo is public and
they hold DecisionTree's sales playbook. Keep them on your machine.

## Still to decide

1. **Sender identity**: `persona.name` / `persona.email` (training guessed "Alex").
   Use a mailbox on a separate sending domain, not decision-tree.com.
2. **Offer**: the free thing every first email ends with. Training suggested a data
   maturity snapshot, a churn-risk scorecard, a SKU duplication audit for distributors,
   or an AskNeo demo on sample data.
3. **Booking link**: `product.offer.booking_url` and `meeting_owner`.
4. **Postal address**: `compliance.postal_address` (CAN-SPAM).
5. **Signals**: `sellbird signals --confirm free`, then `sellbird discover`.

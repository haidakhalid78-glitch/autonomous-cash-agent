# Autonomous Cash Agent

A GitHub Actions + Gemini experiment that drafts a zero-budget business opportunity report and organic marketing content.

## What it actually does

The Python orchestrator makes five sequential Gemini API requests to:
1. propose a customer problem;
2. critique hidden costs;
3. design a zero-budget solution;
4. outline organic monetization;
5. draft TikTok/Shorts and Reddit content.

It writes a Markdown report under `reports/`.

## Important limitations

- This is an **AI-generated research and content assistant**, not an autonomous cash-generating system.
- It does not validate demand, contact customers, publish posts, create payment products, or collect revenue.
- The prompts do not themselves browse the live web; outputs can be stale or incorrect and must be fact-checked.
- A valid `GEMINI_API_KEY` secret is required.
- Each run makes five model requests. API access and quotas can change; do not enable recurring runs unless the account's current free quota is confirmed. A configured billing account may incur charges.

## Run safely

1. Confirm the Gemini API account and its current pricing/quota.
2. Add `GEMINI_API_KEY` under Settings → Secrets and variables → Actions.
3. Open Actions → Daily Autonomous Cash Agent → Run workflow.
4. Review the report manually; verify demand and external claims before publishing or selling anything.

The workflow is manual-only by default to prevent unexpected recurring API use. It has repository write permission only to save generated reports.

## Local run

```bash
python -m pip install -r requirements.txt
GEMINI_API_KEY=your_key_here python agent_orchestrator.py
```

Never commit API keys, payment credentials, or personal account data.

## Monetization reality

Possible paths are a paid research/report service, a niche opportunity newsletter, or productized organic content packages. These require customer validation, a real offer, a payment provider, and human review. This repository does not currently provide checkout or prove any sales.

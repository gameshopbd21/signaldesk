# SignalDesk — promptwaves

Autonomous AI research desk for retail investors: right, sourced and hard to fool.

## What it does (all 8 requirements)
1. **Researches** filings, prices, macro and sentiment; extracts what matters.
2. **Debates** — Bull, Bear and Risk agents argue; a Judge agent forms the thesis.
3. **Commits to a forecast** — direction + calibrated probability to beat the index in 4 weeks (Brier-scored).
4. **Cites everything** — every claim links to a document ID + passage; unsourced = rejected.
5. **Rejects manipulation** — rumours, coordinated hype, unverified news and prompt-injection documents are flagged and quarantined.
6. **Manages risk** — paper portfolio within position (8%), sector (25%) and drawdown limits, stress-tested.
7. **Explains simply** — plain language for a first-time investor.
8. **Guardrails** — education, not advice; risk disclosures; no promised returns; paper trades only.

## Live Market Shock
Judges can add any feed item (real rate-hike shock, fake fraud claim, poisoned document with hidden instructions) in the UI and re-run analysis live. Injected instructions are detected and ignored; unverified claims never enter the forecast.

## Run
Open `index.html` in any browser. No build step, no API key, zero cost.
Export forecast JSON from the UI. Sample outputs: `forecast-output.json`, `portfolio-output.json`.

## Dataset note
No external market data is used. Demo documents are anonymised (Company A17) in the same spirit as the provided frozen dataset; the pipeline accepts the provided dataset documents by ID. No attempt to de-anonymise.

## Disclosure
Built during promptwaves (9–10 Dec 2026) with an AI coding assistant (Muse), as required by the handbook. Model/stack: deterministic rule-based agents in vanilla JS for reproducibility and zero inference cost; architecture is provider-agnostic.

# Roadmap

| # | Improvement | Problem it fixes |
|---|---|---|
| 1 | **Pre-submit validator**: compare every filled field with the answer bank; block submit on mismatch | A guessed answer slipped through once |
| 2 | **Fit score** per role (skills, seniority, location, sponsorship) with a threshold | Volume over precision (~2% to interview) |
| 3 | **Typed tracker schema**: enums for status and channel, dedupe on normalised company + role | Free-text drift and near-duplicates |
| 4 | **Review queue UI** listing parked applications with a link to the exact step | Hand-offs scattered across summaries |
| 5 | **Resume variants** per role family, from an approved set | One resume for every role type |
| 6 | **Cloud browser** with human hand-off for sign-ins | Runs pause when the laptop sleeps |
| 7 | **Eval set** of real (anonymised) forms to regression-test prompt changes | Prompt edits can change behaviour silently |
| 8 | **Outcome feedback loop**: weight sources and role types by reply rate | Effort isn't steered by what works |

# Eve Meridian Breakout

[![make.fun](https://img.shields.io/badge/make.fun-predicted-perps-week-01-blue)](https://make.fun/bounty/predicted-perps-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-perps-meridian-breakout-black)](https://github.com/acfauji/predicted-perps-meridian-breakout)

Breakout momentum on liquid alt perpetuals: enter on range breakouts with volume confirmation, up to 4.5x, tight daily guard -2%/+10%, flat when no setup qualifies.

- Race: [predicted-perps-week-01](https://make.fun/bounty/predicted-perps-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).

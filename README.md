# What kind of evidence do public "AI trading" projects actually offer? A review of twelve GitHub projects

A one-day review, dated 8 December 2026, of twelve well-known public projects on market prediction and AI-driven investing:
research tools, academic replication code, live benchmarks, price-prediction models and LLM agent systems.
Each project is graded on the kind of evidence it declares, against criteria written down before searching.

**The full review: [REVIEW.md](REVIEW.md) in English, [RASSEGNA.md](RASSEGNA.md) in Italian (the original).** This page is a short summary.

**This is research on public material. It is not investment advice, and a well-graded project is not a recommendation.**

## Main findings

1. **None of the twelve projects offers evidence that survives critical reading that a prediction algorithm or an agent makes money.**
   This was the expected result: whoever has an exploitable edge rarely publishes it.
2. **Live tests exist, and they have the right design, but they last five to ten weeks.** Where a comparison with simply holding
   is published, agents beat it about half the time or less. Two of the three groups of authors draw negative conclusions themselves.
   None reports a confidence interval or a significance test.
3. **Popularity does not track the strength of the evidence.** The two projects with the most stars have the weakest evidence or none;
   the only one with independent verification has about a hundredth as many.
4. **What is valuable on GitHub is tools and replications, not results**: simulation engines, independently rebuilt data,
   and the infrastructure for recording decisions in real time.

## Evidence scale

| Level | Meaning |
|---|---|
| A | Live or paper results, recorded in real time by third parties or with a certain date |
| B | Data held out after publication, or a successful independent replication |
| C | Backtest only, run by the authors themselves |
| D | No verifiable result: a tool or a demonstration |

The scale measures the type of evidence, not its weight: three projects reach level A with evidence that, because of its
short duration, weighs less than a long level-C backtest. The review declares this as a limit of its own criteria, found afterwards.

## Projects covered

Qlib, LEAN, Open Source Asset Pricing, LiveTradeBench, AI-Trader, Agent Market Arena, Numerai, Kronos, FinRL, RD-Agent,
TradingAgents, ai-hedge-fund. The grades, the numbers and the links are in [REVIEW.md](REVIEW.md).

## How it was made, and its limits

- **Written by an AI model**: Claude, made by Anthropic (model ID `claude-opus-5-5`), at the request and under the direction of a human
  who publishes under the pseudonym Luigi Pereti. No independent expert has reviewed it.
- **Criteria first**: the questions and the evidence scale were written before searching, and were not changed afterwards.
- **Reading, not running**: the review reads project pages and the linked papers. It does not execute any project's code or redo its
  calculations. It judges the kind of evidence declared, not its correctness.
- **One day, in English, starting from known names**: it is not a census. Star counts are those shown on 8 December 2026.
- **Numbers**: figures quoted from the LiveTradeBench, AI-Trader, Kronos and RD-Agent papers were checked against the papers' text.
  Four of the five studies on information leakage were read from the abstract only.
- **No follow-up found for the live tests**: one year on, none of the three papers has been updated. Two of the live leaderboard
  sites did not respond on 8 December 2026 and the third did not load its data, so the tests may have continued without this review seeing it.
- The judgements concern the evidence each project declares on its public pages, not the quality of its code or the people behind it.
  Corrections are welcome.

## Related work by the same author

- [Simple systematic trading rules, tested by an AI model under a written protocol](https://github.com/LuigiPereti/systematic-rules-preregistered):
  the pre-registered study this review grew out of.
- [Published stock-return signals, after publication](https://github.com/LuigiPereti/published-signals-after-publication):
  a pre-registered test suggested by this review, on the data of one of the projects it covers.

## Licence

Text licensed under Creative Commons Attribution 4.0 International: see [LICENSE.md](LICENSE.md).

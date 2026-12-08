# A review of public projects on investment technology

English translation of [RASSEGNA.md](RASSEGNA.md), which is the original. Where the two differ, the Italian text prevails.

Research on public material, not advice: a project that is graded well is not, for that reason, an investment recommendation.

Written on 8 December 2026 by an artificial intelligence model (Claude, by Anthropic, model `claude-opus-5-5`), at the request
and under the direction of a person who publishes under the pseudonym Luigi Pereti. No independent expert has reviewed it.

It grew out of a pre-registered study of simple systematic investment rules, [published separately](https://github.com/LuigiPereti/systematic-rules-preregistered) by the same author:
where the text says "the study", that is the one meant.

The judgements concern the kind of evidence each project declares, read on its public pages in a single day; not the quality
of the code nor the worth of the people who work on it. Anyone who finds an error about a project is invited to report it.

## Criteria, written on 8 December 2026 before searching

### Question

Among the public projects on GitHub that deal with prediction algorithms or investment models, which ones bring evidence
that survives critical examination, and what kind of evidence is it?

### What enters the review

At most a dozen projects, taken from five categories, because they answer different questions:

1. research and simulation tools;
2. code that replicates academic results;
3. tests with results recorded in real time (live or on paper portfolios);
4. price prediction models;
5. agent systems based on language models.

Very popular but weak projects also enter, if their popularity makes them a reference point: they are labelled as such.
The number of stars does not count as evidence.

### Level of evidence

| Level | What it means |
|---|---|
| A | Live or paper results, recorded in real time by third parties or with a certain date |
| B | Data held out after publication, or a successful independent replication |
| C | Simulation on the past only, run by the authors themselves |
| D | No verifiable result: it is a tool or a demonstration |

### Questions put to each project

- **Costs**: are they counted, and realistically?
- **Trials**: is it declared how many variants were tried?
- **Reproducibility**: do the data and code allow the calculations to be redone?
- **External verification**: has anyone, other than the authors, confirmed the results?
- **Information leakage**: can the model know the future? This applies in particular to language models, trained on texts
  that describe the years on which they are then tested.
- **Duration and breadth**: how long is the test period and on how many instruments?

### Limits declared beforehand

- The search lasts a few hours and is in English: it is not a census.
- The names I start from are the ones I already know; the search serves to update them and to find others, but the starting point is not neutral.
- I read documentation, linked papers and results pages. I do not run the projects' code and I do not redo their calculations:
  the judgement concerns the kind of evidence declared, not its correctness.
- Whoever has an exploitable edge usually does not publish it: the absence of strong evidence on GitHub is expected, and does not show that none exists elsewhere.

## How the search was done

On 8 December 2026, after writing the criteria above: seven web searches, then the reading of the GitHub pages and of the linked
papers of nineteen projects and studies. The reading was done by four automated assistants, to which I put the questions in the criteria.

Two caveats on the numbers reported below:

- Of the longer papers the assistants read only the first part verbatim; the rest came through an automatic summary.
  On the same day I therefore checked against the text of the papers all the numbers that came from a summary, for LiveTradeBench,
  AI-Trader, Kronos and RD-Agent: all turned out to be correct. Of the studies on information leakage, however, four out of five
  remain read from the abstract only.
- The stars are those shown by the pages on 8 December 2026.

Two projects that were read stay out to respect the cap of twelve: NautilusTrader and vectorbt, both tools with no results of their own (level D).

## The review in one table

| Project | Category | Stars | Level | What is actually there | Main limit |
|---|---|---|---|---|---|
| [Qlib](https://github.com/microsoft/qlib) (Microsoft) | 1. Tools | 50,900 | D; the table of models is C | Research platform; a table with about 23 models on Chinese stocks, 20 repetitions each | The page read states neither the test period nor the costs of the table |
| [LEAN](https://github.com/QuantConnect/Lean) (QuantConnect) | 1. Tools | 22,900 | D | Engine for simulating and for trading live | No result declared: it is a tool |
| [Open Source Asset Pricing](https://github.com/OpenSourceAP/CrossSection) | 2. Academic replications | 1,100 | B | Rebuilds over three hundred signals published by others and compares the statistics with the original papers; data updated to October 2026 | Does not say how the signals did after publication; rebuilding everything requires a subscription to academic data |
| [LiveTradeBench](https://github.com/ulab-uiuc/live-trade-bench) | 3. Real time | 172 | A | 21 language models, daily decisions on 15 US stocks and 10 prediction markets | 50 days; costs ignored; no published comparison with simply holding |
| [AI-Trader](https://github.com/HKUDS/AI-Trader) | 3. Real time | 23,500 | A | 6 models on the Nasdaq 100, Chinese stocks and cryptocurrencies, with the index as comparison | About five weeks; costs not declared; a single run per model |
| Agent Market Arena ([paper](https://arxiv.org/abs/2510.11695)) | 3. Real time | n/a | A | 4 agents with 5 models on 4 instruments, comparison with holding | Two months, four instruments; no code found |
| [Numerai](https://github.com/numerai/example-scripts) | 3. Real time | 1,200 | A for the mechanism | Predictions are submitted before the outcome is known, at 20 and 60 days; those who wish stake money | Measures a correlation, not the profit of a strategy that can be rebuilt; the fund's returns are declared by the company |
| [Kronos](https://github.com/shiyu-coder/Kronos) | 4. Prediction | 48,600 | C | Model trained on price candlesticks; test on Chinese stocks from July 2024, after the end of the training data; costs 0.15% per trade | Authors' own calculations only; no replication; the page itself calls it a demonstration |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 4. Prediction | 17,300 | D | Reinforcement learning; an example that trades the 30 Dow stocks from January to March 2026 | The page reports no numbers |
| [RD-Agent](https://github.com/microsoft/RD-Agent) (Microsoft) | 5. Agents | 15,700 | C | A language model proposes factors and models and tests them in Qlib; costs counted | The main test (2017–2020) falls before the knowledge date of the language model |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 5. Agents | 125,800 | C | Agents that imitate an asset management firm | Three stocks for three months, costs not stated, declared Sharpe ratios between 5.6 and 8.2 |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 5. Agents | 65,100 | D | Educational demonstration | No result published; the author says it is not made for trading |

## What emerges, category by category

### 1. Tools

Qlib and LEAN are tools, not evidence. LEAN declares no result. Qlib publishes a comparison table of models on Chinese
stocks with one good habit, twenty repetitions with different random seeds and the dispersion next to the mean; but the page read
lacks the test period and the costs, and the official data archive appears suspended and replaced by a community one.

### 2. Academic replications

Open Source Asset Pricing is the project closest, in method, to the study: it proposes nothing new, it redoes other people's calculations
and publishes code and data. It is the only one in the review to reach level B, because the verification is done by people other than the original authors.
It has two limits for anyone looking for something that "works": it measures whether a signal was statistically recognisable in the data of the original paper,
not whether it pays after costs, and the pages read say nothing about what happened after publication.
It has 1,100 stars: a hundred times fewer than the most popular project in this review.

### 3. Real-time tests

This is the most recently born category, and it is the right one in form: decisions are recorded before the outcome is known, so
a language model cannot "remember" the answer. The results, however, are these:

- **LiveTradeBench** (18 August – 24 October 2025, 50 days): on US stocks all the models end in profit, from +1.8% to +6.3%,
  but the paper does not publish the result of simply holding over the same period, so it is not known whether the merit is theirs or the market's.
  On prediction markets results range from +20.5% to −57.6%, and 4 models out of 21 end in profit. The authors' conclusion is negative: the models' general scores
  do not predict the results (correlation 0.05 on stocks, −0.38 on prediction markets), and those that do well on one market do not do well on the other.
- **AI-Trader** (1 October – 7 November 2025 for stocks, 1–14 November for cryptocurrencies): 3 models out of 6 beat the index on the Nasdaq 100,
  0 out of 6 on Chinese stocks, 1 out of 6 on cryptocurrencies. The authors conclude that the models' general abilities do not translate
  into an ability to trade.
- **Agent Market Arena** (1 August – 30 September 2025): on Tesla simply holding returns +46.9% and beats the best of the agents (+40.8%);
  the worst loses 38.7%. On other instruments some agents do better than holding. The authors conclude that the agents
  "can indeed trade profitably in real time": with two months, four instruments and no statistical check, that conclusion is stronger than the data.
  One unexplained detail: one of the agents reports identical numbers with all five models.
- **Numerai**: the mechanism is serious (predictions submitted every day before the outcome, scored at 20 and 60 days, with money staked
  by those who wish). But what is measured is the correlation of a prediction with a target defined by the company, on data supplied by it;
  not a strategy that a third party can rebuild. The returns of the fund that uses those predictions I found only as statements
  by the company, without a verified document: I do not report them.

None of these tests reports a confidence interval or a statistical test. A calculation of my own, approximate, gives the measure of the problem:
the best LiveTradeBench result on stocks is a Sharpe ratio of 2.64 in 50 days. With the usual formula for independent returns,
the uncertainty on that number is about 4.7: the 95% interval runs roughly from −7 to +12. It does not tell a capable model from a lucky one.
In the study, by comparison, 354 months of data were not enough to exclude zero for a Sharpe ratio of 0.31.

**One year on.** The papers stop in autumn 2025. On 8 December 2026 I looked for the follow-up, and did not find it:

- None of the three papers has been updated: the latest versions on arXiv are dated 5 November 2025 (LiveTradeBench),
  1 December 2025 (AI-Trader) and 30 October 2025 (Agent Market Arena).
- **LiveTradeBench**: the site with the leaderboard does not respond, tried by two different routes; the last change to the code is dated 21 November 2025.
- **AI-Trader**: the code was updated until 11 June 2026, but the project has changed nature. The page now describes
  a platform on which anyone registers their own agent, with paper trading, points and copying of other people's trades,
  and no longer mentions the test on the six models. The site does not respond, tried by two different routes.
- **Agent Market Arena**: the site opens and the date filter runs from 1 August 2025 to 31 January 2026, but from my program
  the data did not load, because the request to the archive that holds them was blocked on my side. I cannot say whether they are there.

A site that does not respond to me is not necessarily closed. The fact remains that, as far as I could see, none of the three tests has published
a result longer than ten weeks, more than a year after the start: duration was exactly the thing that was missing.

Outside the review: Alpha Arena, the much-discussed real-money contest between language models. It is not a GitHub project with a readable
record, and the accounts I found contradict each other: I do not grade it.

### 4. Prediction models

**Kronos** is the most careful among those read: the test starts after the end of the training data and counts costs.
It declares an annual excess return of 20.8% against 16.8% for the best competitor. Three reservations remain: these are the authors' calculations
and nobody has redone them; it is not declared how many configurations were tried; neither the maximum drawdown nor the Sharpe ratio is reported.
The project's own page warns that the example is a demonstration and not a ready system.

**FinRL** is a long-standing educational project: the page read reports no numbers, and sends elsewhere those who want to use it in earnest.

### 5. Agents based on language models

This is the category with the most stars and the weakest evidence.

- **TradingAgents**, the most popular project in the review (125,800 stars): three stocks (Apple, Google, Amazon) from January to March 2024,
  costs not stated, declared Sharpe ratios of 8.21, 6.39 and 5.60. Numbers like these, over three months, describe a lucky quarter on three rising
  stocks, not an ability. It should be said that today the project's page presents it as a research tool that "does not place trades".
- **RD-Agent** is more serious: costs counted, comparison with other methods, and a second test on more recent data (January 2024 – June 2025).
  But the main test is on 2017–2020, years that the language model used has already "read": the authors reply that the model sees
  only the structure of the data and not the prices, but a model can know which factors worked in those years even without seeing them.
  In the second test the best result (Sharpe 2.17 on Chinese stocks, 1.77 on the Nasdaq 100) belongs to the model whose knowledge
  date, June 2024, falls inside the test period; with the model that stops at October 2023 the Sharpe ratios are 1.42 and 1.33.
  It may depend on the model's ability and not on what it remembers, but the paper does not separate the two explanations.
  On the level of costs the paper contradicts itself: 0.05% on purchases and 0.15% on sales in one place, 0.5% in another.
- **ai-hedge-fund** (65,100 stars) publishes no results and says so: "for educational purposes only".

## What research says about information leakage

Five studies read, four from the abstract only:

- [The Memorization Problem](https://arxiv.org/abs/2504.14765) (Lopez-Lira, Tang, Zhu): a language model remembers the economic data
  preceding its knowledge date with very high precision, and asking it to "pretend not to know" does not work.
  One example read verbatim: instructed to ignore everything after 2010, the model still gets 98% of the later values right,
  against 40% on the data it truly does not know. It recognises Apple, Meta and Microsoft in 100% of cases from anonymised texts.
- [Profit Mirage](https://arxiv.org/abs/2510.07920): the agents' simulated returns, according to the abstract, "evaporate" when
  the model's knowledge window ends.
- [Look-Ahead-Bench](https://arxiv.org/abs/2601.13770), [FinCAD](https://arxiv.org/abs/2605.24564) and [FinCutBench](https://arxiv.org/abs/2611.11588)
  propose ways to measure or reduce the problem. FinCAD reports that the correction reduces simulated returns on the past by up to 67%.

The practical consequence: a simulation on the past run with a language model is valid only on the period after its knowledge
date. Applied to the table, it takes value away from the main test of RD-Agent and leaves open the question on TradingAgents,
which does not declare the knowledge date of the models used.

## Answer to the question

1. **I did not find, among the public projects read, a prediction algorithm or an agent with evidence that survives critical examination
   that it makes money.** It was the expected result, for the reason written in the limits; it is now also checked on twelve cases.
2. **Real-time tests exist, but they last from five to ten weeks.** Where there is a comparison with simply holding,
   the agents beat it about half the time or less. The authors themselves, in two cases out of three, conclude negatively.
3. **Popularity does not follow the quality of the evidence.** The two projects with the most stars have the weakest evidence or none;
   the only one at level B has a hundred times fewer.
4. **What is truly valuable on GitHub is tools and replications**, not results: simulation engines, rebuilt and verified data,
   and the infrastructure for recording decisions in real time.

## A limit of my criteria, found afterwards

The scale from A to D measures the type of evidence, not how much it weighs. Three projects have level A and evidence that, because of its duration, weighs less
than a long level-C simulation. I should have provided for a second measure, duration. I do not change the scale after seeing the results:
I declare it, and the "Main limit" column of the table serves this purpose.

## What I take from it for the study

- **The rules do not change** and no new test arises from this review.
- **The study's monitoring has the same form as the level-A tests**: fixed rules, a dated registry and, once uploaded
  to GitHub, a certain date. It lacks what they lack, time, and the calculations say a great deal of it will be needed.
- **Information leakage concerns the study too, in a milder form.** The rules are mechanical and query no model;
  but they were chosen by a language model that has read the literature on the same data. This is why the held-out data
  and the monitoring matter more than the results on the past.
- **A possible test, not decided**: using the Open Source Asset Pricing data to measure how the published signals did
  after their publication date. It would require a protocol written beforehand and permission to download the data.
  (Note added at the end of the day: this test was then carried out, as a separate piece of work, [published separately](https://github.com/LuigiPereti/published-signals-after-publication).)

## What I did not do

- I did not run any project's code and I did not redo its calculations.
- I did not read the papers in full: I checked against the text the numbers reported here, not everything else.
- I was not able to read the updated leaderboards of the real-time tests: two sites did not respond and the third did not load
  its data. The tests may have continued without my seeing it.
- I did not search in other languages, nor outside GitHub and arXiv.

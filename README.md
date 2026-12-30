# Investing Benchmark: Can an AI Judge a Company?

Most tests of investing AI look backward, where it is easy to look clever. This one looks forward. We publish an AI's company scores **with their date**, leave them unchanged, and compare them with the market later.

**Status:** started December 28, 2026. There are no results yet, and we make no claim that high scores will do better.

> **On iPhone?** Search **Charlie AI** in the App Store, or [open it here](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-investing-benchmark&mt=8). Charlie is our AI app that puts investing first.

## How it works

1. **Score.** Charlie, our investing AI, gives each company 0 to 10 on four tests: the business, the news, what comes next, and the price. All four count the same, and the total is out of 100.
2. **Freeze.** The scores and their date are published in [`scores-2026-12-28.csv`](scores-2026-12-28.csv). We won't edit old files. New scores get a new file.
3. **Wait.** We plan to check around March 28, June 28 and December 28, 2027.
4. **Compare.** We compare returns by score group with the S&P 500, counting stock splits.
5. **Publish it either way,** including if the scores turn out to be useless.

## The first 30 companies

Scored December 28, 2026, at the December 24 closing prices. To pass, a company needs at least 6 on **every** test, and Charlie has to be sure enough of its own answer. Tenable reached 6 on every test but missed on that last point.

| Company | Business | News | Next | Price | Total | Passed? |
|---|---|---|---|---|---|---|
| Vertiv | 8 | 9 | 8 | 8 | **83** | Yes |
| Microsoft | 9 | 8 | 7 | 8 | **80** | Yes |
| Amazon | 9 | 8 | 6 | 7 | **75** | Yes |
| Broadcom | 8 | 6 | 8 | 8 | **75** | Yes |
| Cisco | 8 | 8 | 8 | 6 | **75** | Yes |
| Disney | 8 | 8 | 7 | 7 | **75** | Yes |
| Qualys | 8 | 9 | 7 | 6 | **75** | Yes |
| Alphabet | 8 | 8 | 6 | 7 | **73** | Yes |
| Apple | 9 | 8 | 6 | 6 | **73** | Yes |
| CrowdStrike | 8 | 9 | 8 | 4 | **73** | No |
| Meta | 8 | 7 | 7 | 7 | **73** | Yes |
| Cloudflare | 8 | 8 | 8 | 4 | **70** | No |
| Costco | 9 | 8 | 7 | 4 | **70** | No |
| Gen Digital | 6 | 8 | 6 | 8 | **70** | Yes |
| Fortinet | 8 | 7 | 6 | 6 | **68** | Yes |
| Okta | 7 | 8 | 6 | 6 | **68** | Yes |
| Palantir | 8 | 8 | 8 | 3 | **68** | No |
| Palo Alto Networks | 8 | 8 | 7 | 4 | **68** | No |
| Nvidia | 8 | 5 | 6 | 7 | **65** | No |
| SailPoint | 7 | 8 | 7 | 4 | **65** | No |
| Tenable | 6 | 8 | 6 | 6 | **65** | No |
| AMD | 8 | 7 | 7 | 3 | **63** | No |
| Rubrik | 7 | 8 | 6 | 4 | **63** | No |
| SentinelOne | 6 | 8 | 7 | 4 | **63** | No |
| Nike | 5 | 7 | 4 | 5 | **53** | No |
| SpaceX | 6 | 6 | 5 | 4 | **53** | No |
| Oracle | 6 | 3 | 5 | 6 | **50** | No |
| Zscaler | 7 | 4 | 5 | 4 | **50** | No |
| Anthropic | 5 | 2 | 4 | 4 | **38** | No |
| Tesla | 4 | 4 | 4 | 2 | **35** | No |

The reasons behind them are in our articles on [famous companies](https://www.tradingtransformer.com/blog/ai-that-scores-stocks.html), [AI stocks](https://www.tradingtransformer.com/blog/ai-stocks-2027.html) and [cybersecurity stocks](https://www.tradingtransformer.com/blog/cybersecurity-stocks-2027.html).

## What this can't tell you

- **30 companies is a small group.** One big winner or loser can change the result.
- **We picked them** because they are well known or popular, not at random.
- **We make the AI being tested.** That is why the scores are published before the results.
- **A few months prove little.** Investing results need years.
- **A score is not a forecast** and not advice to buy or sell.

## Test your own AI

You can run the same test on any AI:

1. Pick at least 30 companies by a rule, not by taste.
2. Ask the same question about each one, on the same day.
3. Save the score, the reasons and the closing price. Don't edit them.
4. Decide the check dates **now**.
5. Compare with an index, and publish the result even if it is dull.

Would you like your AI listed here? Open an issue with your dated scores.

**Read next:** [What a stock score really tells you](https://www.tradingtransformer.com/blog/ai-that-scores-stocks.html) · [Trading benchmarks compared](https://github.com/tradingtransformer/trading-benchmark)

## Try Charlie on your iPhone

Search for **Charlie AI** in the App Store, or open it here:

**[Get Charlie AI on the App Store](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-investing-benchmark&mt=8)**

Then ask about a company you already know. You'll see how it makes money, what could go wrong, and whether the price makes sense. No sign-in needed.

## Who wrote this

We are TradingTransformer Technologies. It began with an idea in New York City in 2019, and we started by scaling transformers on trading. Now we are scaling RSI (recursive self-improvement, AI that helps improve itself) on trading and investing. To us, they are two sides of the same coin: trading is about the price, investing is about the business, and good decisions need both.

We make [Charlie](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-investing-benchmark&mt=8), an iPhone AI app that puts investing first. You ask about a company, and Charlie gives you the case for it, the case against it, and a score out of 100 with the reasons. So we have a side, and we have tried to be fair to everyone else on this page. Nobody paid to be here.

Found a mistake, or a project we should add? Please open an issue.

*For education, not financial advice. Investing involves risk, and AI can make mistakes.*

**More from us:** [Vibe trading](https://github.com/tradingtransformer/vibe-trading-guide) · [Trading agents](https://github.com/tradingtransformer/trading-agents-guide) · [Value investing agents](https://github.com/tradingtransformer/value-investing-agents) · [Trading benchmark](https://github.com/tradingtransformer/trading-benchmark) · [AI stocks 2027](https://github.com/tradingtransformer/ai-stocks-2027) · [Cybersecurity stocks 2027](https://github.com/tradingtransformer/cybersecurity-stocks-2027) · [Our blog](https://www.tradingtransformer.com/blog/)

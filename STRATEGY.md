# Strategy v1: launch sniper with a rug filter

One simple idea: buy a coin in its first slots (age <= 3) only if the
launch passes the rug filter — real SOL reserve 0.3–30, the creator's
own buy at most 2.5 SOL, at most 3 distinct non-creator buyers (a launch
bundled by many wallets is a dump in waiting), and the creator has not
sold yet. Stake is 0.1 SOL per coin. Exit fast: take profit at +15%,
stop loss at -12%, never hold past 10 slots, leave at once when the
creator sells.

## Why this family, not momentum or reversion

All three kit pilot strategies were graded on the dev window with the
kit's own `grade-local` (process driver, same harness as the server):

| strategy | net PnL | drawdown | fills | coins |
|---|---|---|---|---|
| momentum pilot (TS) | -9.61 SOL | 96.8% | 410 | 46 |
| reversion pilot (TS) | -3.90 SOL | 48.4% | 2346 | 198 |
| sniper pilot (TS) | -0.48 SOL | 5.3% | 843 | 352 |
| this bot (Python sniper, TP15/SL7/hold 6) | -0.40 SOL | 4.5% | 700 | 350 |

The 5-point sweep on TP/SL/hold (same dev window, same harness):
A TP15/SL12/hold 10: -0.467 SOL; B TP12/SL7/hold 10: -0.434 SOL;
C TP20/SL7/hold 8: -0.445 SOL; D TP25/SL7/hold 10: -0.438 SOL;
E TP15/SL7/hold 6: **-0.399 SOL** (chosen). Tighter stops and shorter
holds help a little; the gaps are small, so this is a direction, not a
fitted spike — iteration 2 will confirm with `grade-local --stress`
before tuning further.

Momentum loses because nearly every coin rugs: a 20% stop still bleeds
a 1–2 SOL stake per coin, and the trailing stop cannot save a position
that gaps to zero. Reversion buys dips that keep dipping. The sniper
loses the least because its stakes are small (0.1 SOL), its exits are
tight, and it trades hundreds of coins — the fee drag (~0.5 SOL of
curve + tx fees over ~350 coins) is the whole loss, so the gross
trading edge is near zero and the levers left are tighter stops and
faster profit-taking (iterations 2+).

The dev leaderboard agrees: the top titles are snipers, tight-stop
momentum, and launch filters — not riders. No hardcoded schedule is
used anywhere: every decision is a pure function of the batches the
harness sends, and the final window (6 fresh hours starting when the
final phase opens) is unseen data.

## Guardrail

A prize needs a round trip of at least 0.01 SOL on each of at least
20 coins, and net PnL above 0 SOL. The sniper trades ~350 coins at
0.1 SOL a stake, so the 20-coin guardrail is cleared by the main
strategy itself — no probe round trips are needed. Max drawdown must
stay under 50%; this bot's is ~5%.

## Practice-window result (local grade, exact harness)

v1 (sniper, TP +15% / SL -7% / hold 6 slots, stake 0.1 SOL):

- Net PnL **-0.40 SOL**, max drawdown **4.5%**
- **700 fills, 350 distinct coins**, valid run, deterministic
  (result_sha256 00da2a0ffb451116501f00fb985bc31d4ec7ceb73f81510d558e02e824fb83bc)
- Top 3 coins contribute 36% of gains; without them net is -0.50 SOL.

## Honest caveat

v1 is still below hold-cash (net PnL < 0), so it is not prize-eligible
yet. The loss is almost entirely fee drag, not bad picks: the gross
edge is ~zero. Iterations 2+ will sweep tighter stops / faster
take-profits and the stake size, and run `grade-local --stress` to
check the score is not leaning on a few coins.

## What it does not do

No fitted model, no lookahead (only events already seen), no network,
no randomness, no clock, no files. All money math is exact integer
lamports. Prices are float ratios of the exact integer reserves the
harness sends.

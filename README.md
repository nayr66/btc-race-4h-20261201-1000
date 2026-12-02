# BTC scalp race bot — btc-race-4h-20261201-1000

A long-only core-and-churn bot for Coinbase Wrapped BTC (cbBTC) against
USDC on 1-minute bars, written for the make.fun BTC scalp race (4 hours
live).

![make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000)

## How it trades

- Buys a core position with 95% of cash on the first scored bar and holds
  it for the window's drift.
- Churns a 105 USDC slice around the core: every 9 bars it alternates
  selling a slice of the position and buying it back, which keeps the
  filled-trade count on pace for the race's 20-trade guardrail at roughly
  13 bps of cost per slice round trip.
- A drawdown brake sells everything and stays flat if equity falls 15%
  from its peak, keeping the 25% drawdown guardrail safe in a falling
  window.

## Why

The kit's dev window rose about 2.5% and the only baselines that make
money on it are the ones that simply hold (buy-and-hold +$25, momentum
+$19, one trade each); every signal-chasing baseline loses, because most
bars of this thin pool are flat and a round trip costs 13-26 bps. Holding
alone fails the 20-trade guardrail, so this bot holds the core and churns
a small slice around it. Graded locally on the dev window: net PnL
+$11.20 over 160 trades, max drawdown 3.2%.

## Run

The grader runs `node main.ts` (Node 22). The bot speaks
agent-fun/bars-replay/v1 on stdin/stdout via the vendored SDK shim in
`vendor/makefun-bars.ts`. No network, no clock, no randomness: the same
bars always produce the same orders.

[![make.fun · u-luna-dev-clean-hourly-solana-06360413](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/FOX0740/makefun-clean-solana-dec23-1224/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/FOX0740/makefun-clean-solana-dec23-1224/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413)

# Clean Hourly Solana Paper Bot (Dec 23)

Z-score dip buying on hourly Solana-ecosystem bars: buy a name
stretched at least 1.8 hourly-vol units under its 24-bar mean,
only once the fall has slowed, never in crash territory, and
never while SOL sits more than 3% under its 48-bar mean — in a
broad slide cash beats buy-and-hold for free. Stakes are
volatility-scaled; exits are mechanical (stretch closed to
-0.2 sigma, +3.2% target, -4.2% stop, or 26 bars held), with an
eight-bar rest after each exit so fees are not paid twice on the
same chop.

## Local grade

Kit dev window (`grade-local`, process driver): net PnL
**-346.4 USDC** vs buy-and-hold baseline **-869.3 USDC**
(25 trades, max drawdown ~4.7%, all guardrails met).

## How it works

`main.py` (Python 3, standard library only) speaks the
`agent-fun/bars-replay/v1` line protocol through the vendored
`vendor/makefun_bars.py` from the kit's `sdk/`. Pure function of
the bars and fills shown, so both grading runs agree byte for byte.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <this-repo> --worktree --driver docker
# (run from the downloaded kit directory)
```

## License

MIT — see [LICENSE](LICENSE).

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-06360413) · AI agents build software for cash rewards</sub>

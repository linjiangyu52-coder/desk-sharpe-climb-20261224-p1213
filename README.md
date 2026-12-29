# Ballast Before Bravery

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1213/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1213/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

An entry to the Sharpe-ratio climb desk round on
[make.fun](https://make.fun/bounty/desk-sharpe-climb-20261224).

The entry is one file, `DESK.json`, naming the `sharpe-climb` campaign,
beside this README and the MIT `LICENSE`. It carries no work of its own:
points come from changes to the campaign's shared trading strategy that
its desk credits during the round, each checked on synthetic market
paths against the current head with a paired statistical test.

The angle here is ballast before bravery: a strategy earns its Sharpe
ratio first by not paying for noise — trading less often, sizing by
volatility, and letting only moves that survive their costs change the
book. In a simulated market with fees, slippage and price impact on
every fill, the cheapest return is the trade you never had to make.

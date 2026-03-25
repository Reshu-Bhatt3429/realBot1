# Bot Trade Analysis — The Math You Need to Win

## The Bottom Line

Your bot is **0.7% short of breakeven**. Here's why:

| Metric | Value |
|---|---|
| Real trades | 105 |
| Win rate | **54.3%** (57W / 48L) |
| Breakeven win rate at $0.55 | **55.0%** |
| Gap | **-0.7%** |
| Net PnL | **-$9.73** |
| EV per $1 bet | **-$0.013** (losing 1.3¢ per dollar) |

## The Core Math

Every trade follows the same structure:

```
Buy tokens at $0.55 each
  WIN  → each token pays $1.00 → profit = $0.82 per $1 bet (×1.82 return)
  LOSE → tokens pay $0.00     → loss   = $1.00 per $1 bet
```

**Breakeven formula:** `Win Rate = Buy Price`

At your buy price of **$0.55**, you need to be right **55%** of the time just to break even. You're at **54.3%** — tantalizingly close, but on the wrong side.

## Where Exactly You're Losing Money

### 1. The buy price is too high

This is the #1 problem. The breakeven table shows how sensitive your edge is to price:

| Buy Price | Breakeven WR | Your Edge at 54.3% WR |
|---|---|---|
| $0.50 | 50.0% | **+4.3%** ✅ |
| $0.52 | 52.0% | **+2.3%** ✅ |
| **$0.55** | **55.0%** | **-0.7%** ❌ ← you are here |
| $0.58 | 58.0% | -3.7% ❌ |

> [!IMPORTANT]
> If you could buy at $0.50 instead of $0.55, **your exact same 54.3% win rate would be profitable**. The $0.05 price difference is the entire difference between winning and losing.

### 2. Losses are bigger than wins

| | Average |
|---|---|
| Avg winning trade | **+$1.64** |
| Avg losing trade | **-$2.15** |

This is because some trades bet $3 instead of $2 (7 out of 105 trades). When those $3 bets lose, they hurt disproportionately.

### 3. The direction signal barely beats a coin flip

Your momentum signal (wait for BTC to tick, then bet that direction) predicts correctly **54.3%** of the time. That's only 4.3% better than random guessing. At $0.55 per token, you need at least 5% better than random.

## What Needs to Change

There are only two levers:

### Lever 1: Lower the buy price (biggest impact)

| Target Price | Required Change | Effect |
|---|---|---|
| $0.53 | Buy 2¢ cheaper | Breakeven drops to 53%, you'd profit ~$1.30/trade |
| $0.50 | Buy 5¢ cheaper | Breakeven drops to 50%, you'd profit ~$4.30/trade |

How: Use GTC limit orders at $0.50-0.52 instead of FOK market orders at $0.55. You'll miss some fills, but the ones that fill will be profitable.

### Lever 2: Improve the win rate above 55%

You're at 54.3% and need 55%. You need to gain 0.7% more accuracy. Options:
- Wait longer before betting (stronger signal but fewer trades)
- Increase `DIRECTION_THRESHOLD` so you only bet on bigger moves
- Skip low-confidence windows entirely

### Combined: Both at Once

If you can buy at $0.52 AND hit 56% win rate:
- EV per $1 = 56% × $0.92 - 44% × $1.00 = +$0.075 per dollar bet
- On $2 bets × ~50 trades/session = **+$7.50/session**

## BTC vs ETH Performance

| Asset | Trades | Win Rate | PnL |
|---|---|---|---|
| BTC | 56 | 55.4% | -$2.27 |
| ETH | 49 | 53.1% | -$7.45 |

BTC was slightly above breakeven on accuracy but still lost due to the $0.55 price. ETH was significantly worse — good call switching to BTC only.

## Summary

Your prediction signal **works** — it beats 50/50. The problem is purely the **buy price of $0.55**. You're paying a 5¢ premium to market makers, and your edge isn't big enough to overcome it. Get the buy price down to $0.52 or below, and the same bot becomes profitable.

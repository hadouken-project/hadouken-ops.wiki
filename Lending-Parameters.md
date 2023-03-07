**Liquidation Parameters / [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log)**

| Asset | Collateral | Supply Cap (Tokens) | Supply Cap (USD) approx | Borrow Cap (Tokens) | Borrow Cap (USD) | LTV | LT | LB | RF | Last modified |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| CKB | Y |4,000,000 | $10M | 4,000,000 | $1M | 49% | 59% | 10% | 10% | Jan '23 |
| ETH | Y |4166 | $5M | 2500 | $3M | 40% | 50% | 10% | 10% | Jan '23 |
| USDC\|eth | Y | 5M | $5M | 5M | $5M | 56% | 66% | 10% | 10% | Jan '23 |
| USDT\|eth | Y | 5M | $5M | 5M | $5M | 52% | 62% | 10% | 10% | Jan '23 |
| WBTC | Y | 92 | $2M | 46 | $1M | 42% | 52% | 10% | 10% | Feb 15, 2023 |
| BNB | Y | 16,666 | $5M | 16,666 | $5M | 49% | 59% | 10% | 10% | Jan '23 |

**Variable Rate Parameters**

| Asset | U | Base | Slope 1 | Slope 2 |
| -- | -- | -- | -- | -- |
| CKB | 45% | 0% | 7% | 300% |
| ETH | 65% | 0% | 8% | 100% |
| WBTC | 65% | 0% | 7% | 100% | 
| BNB | 45% | 0% | 10% | 300% |
| USDC | 90% | 0% | 4% | 60% |
| USDT | 90% | 0% | 4% | 60% |

**Stable Rate Parameters (future, proposed)**

|Asset | U | Base | Slope 1 | Slope 2 |
| -- | -- | -- | -- | -- |
| CKB | 45% | 3% | 10% | 300% |
| ETH | 65% | 3% | 10% | 100%| 
| WBTC | 65% | 3% | 10% | 60%| 
| BNB | 45% | 3% | 10% | 300%| 
| USDC | 90% | 4% | 2% | 60%| 
| USDT | 90% | 3.5% | 2% | 60%|
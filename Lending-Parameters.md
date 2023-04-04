**Liquidation Parameters / [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log)**

| Asset | Coll | Decimals | SC | SC$ | BC | BC$ | borrowingEnable | isActive | isFrozen | stableRateBorrowEnable | reserved | LTV | LT | LB | RF | Last modified |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| CKB | Y | 18 | 2,000,000,000 | $10M | 400,000,000 | $2M | true | true | false | false | 0 | 49% | 59% | 10% | 10% | [April 4, 2023](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log---Apr-4,-2023) |
| ETH | Y | 18 |  4166 | $5M | 2500 | $3M | true | true | false | false | 0 | 40% | 50% | 10% | 10% | Jan '23 |
| USDC\|eth | Y | 6 |  5M | $5M | 5M | $5M | true | true | false | false | 0 | 56% | 66% | 10% | 10% | Jan '23 |
| USDT\|eth | Y |  6 | 5M | $5M | 5M | $5M | true | true | false | false | 0 | 52% | 62% | 10% | 10% | Jan '23 |
| WBTC | Y |  8 | 92 | $2M | 1 | $0.025M | true | true | false | false | 0 | 42% | 52% | 10% | 10% | Feb 15, 2023 |
| BNB | Y |  18 | 1 | 0 | 1 | 0 | false | false | false | false | 0 | 49% | 59% | 10% | 10% | March 14, 2023 |

**Key** :
Coll = Collateral status (Y/N) ;
SC = Supply cap (tokens) ;
SC$ = Supply cap (USD) approximate ;
BC = Borrow cap (tokens) ;
BC$ = Borrow cap (USD) approximate ;
LTV = loan-to-value ;
LT = liquidation threshold ;
LB = liquidation bonus ;
RF = reservedFactory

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
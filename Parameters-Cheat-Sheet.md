| Asset | Supply Cap (Tokens) | Supply Cap (USD) | Borrow Cap (Tokens) | Borrow Cap (USD) | LTV | LT | LB |
| -- | -- | -- | -- | -- | -- | -- | -- |
| CKB | 4,000,000 | $10M | 4,000,000 | $1M | 49% | 59% | 10% |
| ETH | 4166 | $5M | 2500 | $3M | 38% | 48% | 10% |
| USDC\|eth | 5M | $5M | 5M | $5M | 58% | 68% | 10% |
| USDT\|eth | 5M | $5M | 1 | $1 | 80% | 90% | 10% |
| WBTC | 300 | $5M | 175 | $3M | 43% | 53% | 10% |
| BNB | 16,666 | $5M | 16,666 | $5M | 47% | 57% | 10% |

Weighted Pools 
| pool name | bpt token symbol | tokens | weights | swap fee percentage | admin | Visible on UI |
| -- | -- | -- | -- | -- | -- | -- |
CKB/WBTC/ETH Weighted Pool | HDK-CKB-WBTC-ETH | WBTC/ETH/CKB | 33/33/34 | 0.30% |   | TRUE |
CKB/ETH/USDC Weighted Pool | HDK-CKB-ETH-USDC | CKB/ETH/USDC | 33/33/34 | 0.30% |   | TRUE |
ETH/USDC Weighted Pool | HDK-ETH-USDC | ETH/USDC | 50/50 | 0.30% |   | TRUE |  
BNB/USDC Weighted Pool | HDK-BNB-USDC | BNB/USDC | 50/50 | 0.30% |   | TRUE |
WBTC/USDC Weighted Pool | HDK-WBTC-USDC | WBTC/USDC | 50/50 | 0.30% |   | TRUE | 
CKB/USDC Weighted Pool | HDK-CKB-USDC | CKB/USDC | 50/50 | 0.30% |   | TRUE | 
CKB/ETH Weighted Pool | HDK-CKB-ETH | CKB/ETH | 50/50 | 0.30% |   | TRUE |
CKB/WBTC Weighted Pool | HDK-CKB-WBTC | CKB/WBTC | 50/50 | 0.30% |   | TRUE |  
Boosted TriCrypto Weighted Pool | Boosted-CKB-ETH-USD | HDK-LNR-CKB / HDK-LNR-ETH / HDK-Boosted-USD | 33/33/34 | 0.30% |   | TRUE |


Composable Pools  
| pool name | bpt token symbol | tokens | weights | swap fee percentage | admin | Visible on UI | rate provider | price rate cache duration | amplification coefficient | exempt from yield protocol fee flags |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Hadouken Boosted USD | HDK-Boosted-USD | HDK-LNR-USDC / HDK-LNR-USDT | 50/50 | 0.01% |   | TRUE | NA | 0 | 300 | FALSE |
| Hadouken Boosted USD / BUSD\|BSC Stable Pool | HDK-Boosted-USD-BUSD-BSC | HDK-b-2pool / BUSD\|BSC | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / BUSD Stable Pool | HDK-Boosted-USD-BUSD | HDK-b-2pool / BUSD\|ETH | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / USDC\|BSC Stable Pool | HDK-Boosted-USD-USDC-BSC | HDK-b-2pool / USDC\|BSC | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / USDT\|BSC Stable Pool | HDK-Boosted-USD-USDT-BSC | HDK-b-2pool / USDT\|BSC | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / Celer USDC Stable Pool | HDK-Boosted-USD-CUSDC | HDK-b-2pool / cUSDC | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / Celer USDT Stable Pool | HDK-Boosted-USD-CUSDT | HDK-b-2pool / cUSDT | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| Hadouken Boosted USD / Celer BUSD Stable Pool | HDK-Boosted-USD-CBUSD | HDK-b-2pool / cBUSD | 50/50 | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE |
| cETH/ETH Composable Pool | CETH-ETH | cETH/ETH | 50/50 | 0.01% |   | TRUE | NA | 0 | 300 | FALSE |
| cBTC/WBTC Composable Pool | CBTC-WBTC | cBTC/WBTC | 50/50 | 0.01% |   | TRUE | NA | 0 | 300 | FALSE |

Linear Pools

| pool name | bpt token symbol | main token | wrapped token | tokens | weights | swap fee percentage | admin | Visible on UI | upper target | lower target |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Linear USDC | HDK-LNR-USDC | USDC | hUSDC | hUSDC / USDC | 50/50 | 0 |   | FALSE | 70 | 60 |
| Linear USDT | HDK-LNR-USDT | USDT | hUSDT | hUSDT / USDT | 50/50 | 0 |   | FALSE | 70 | 60 |
| Linear CKB | HDK-LNR-CKB | CKB | hCKB | hCKB / CKB | 50/50 | 0 |   | FALSE | 70 | 60 |
| Linear ETH | HDK-LNR-ETH | ETH | hETH | hETH / ETH | 50/50 | 0 |   | FALSE | 70 | 60 |
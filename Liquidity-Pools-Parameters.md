**Weighted Pools / [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log)**


| pool name | token display names | bpt token symbol | tokens | weights | swap fee percentage | admin | Visible on UI | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
CKB/WBTC/ETH Weighted Pool | CKB // WBTC // ETH | HDK-CKB-WBTC-ETH | WBTC/ETH/CKB | 33/33/34 | 0.30% | Gnosis Multi-sig | TRUE | N/A |
CKB/ETH/USDC Weighted Pool | CKB // ETH // USDC | HDK-CKB-ETH-USDC | CKB/ETH/USDC | 33/33/34 | 0.30% | Gnosis Multi-sig | TRUE | N/A |
ETH/USDC Weighted Pool | ETH // USDC | HDK-ETH-USDC | ETH/USDC | 50/50 | 0.30% | Gnosis Multi-sig | TRUE |  N/A |
WBTC/USDC Weighted Pool | WBTC // USDC | HDK-WBTC-USDC | WBTC/USDC | 50/50 | 0.30% | Gnosis Multi-sig | TRUE |  N/A |
CKB/USDC Weighted Pool | CKB // USDC | HDK-CKB-USDC | CKB/USDC | 50/50 | 0.30% | Gnosis Multi-sig | TRUE |  N/A |
CKB/ETH Weighted Pool | CKB // ETH | HDK-CKB-ETH | CKB/ETH | 50/50 | 0.30% | Gnosis Multi-sig | TRUE | N/A |
CKB/WBTC Weighted Pool | CKB // WBTC | HDK-CKB-WBTC | CKB/WBTC | 50/50 | 0.30% | Gnosis Multi-sig | TRUE |  N/A |
Boosted TriCrypto Weighted Pool | Boosted USD // Boosted ETH // Boosted CKB | Boosted-CKB-ETH-USD | HDK-LNR-CKB / HDK-LNR-ETH / HDK-Boosted-USD | 33/33/34 | 0.30% | Gnosis Multi-sig | TRUE | N/A |

Key : N/A

**Composable Pools**

| pool name | token display names | bpt token symbol | tokens | swap fee percentage | admin | Visible on UI | rate provider | price rate cache duration | amplification coefficient | exempt from yield protocol fee flags | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Hadouken Boosted USD | Boosted USD | HDK-Boosted-USD | HDK-LNR-USDC / HDK-LNR-USDT | 0.01% | Gnosis Multi-sig | TRUE | NA | 0 | 300 | FALSE | N/A |
| Hadouken Boosted USD / BUSD Stable Pool | Boosted USD // BUSD | HDK-Boosted-USD-BUSD | HDK-b-2pool / BUSD\|ETH | 0.01% | Gnosis Multi-sig | TRUE | HDK-b-2pool | 0 | 300 | FALSE | N/A |
| Celer USD Stable Pool | Boosted USD // ceUSDC // ceUSDT | HDK-Boosted-USD-ceUSDC-ceUSDT | HDK-b-2pool / ceUSDC / ceUSDT | 0.10% | Gnosis Multi-sig | TRUE | HDK-b-2pool | 0 | 50 | FALSE | [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log---March-14,-2023) |
| Celer ETH Stable Pool | Boosted ETH // ceETH | HDK-BOOSTED-ETH-ceETH | HDK-LNR-ETH // ceETH | 0.10% | Gnosis Multi-sig | TRUE | NA | 0 | 50 | FALSE | [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log---March-14,-2023) |
| Celer BTC Stable Pool | Boosted WBTC // ceWBTC | HDK-BOOSTED-WBTC-ceWBTC | HDK-LNR-WBTC // ceWBTC | 0.10% | Gnosis Multi-sig | TRUE | NA | 0 | 50 | FALSE | [Change Log](https://github.com/tvl-labs/hadouken-ops/wiki/Parameter-Change-Log---March-14,-2023) |

**Linear Pools**

| pool name | bpt token symbol | main token | wrapped token | tokens | swap fee percentage | admin | Visible on UI | upper target | lower target | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Linear USDC | HDK-LNR-USDC | USDC | hUSDC | hUSDC / USDC | 0 | Gnosis Multi-sig | FALSE | 200000 | 100000 | N/A |
| Linear USDT | HDK-LNR-USDT | USDT | hUSDT | hUSDT / USDT | 0 | Gnosis Multi-sig | FALSE | 200000 | 100000 | N/A |
| Linear CKB | HDK-LNR-CKB | CKB | hCKB | hCKB / CKB | 0 | Gnosis Multi-sig | FALSE | 66666666 | 0 | N/A |
| Linear ETH | HDK-LNR-ETH | ETH | hETH | hETH / ETH | 0 | Gnosis Multi-sig | FALSE | 125 | 0 | N/A |
| Linear WBTC | HDK-LNR-WBTC | WBTC | hWBTC | hWBTC / WBTC | 0 | Gnosis Multi-sig | FALSE | 9 | 0 | N/A |

### Lending Pool Admin

Lending Pool Admin currently is: 0x7b761E6f5C129544a6663Bcb8741940604A65AF3

Lending Pool Admin address is provided by Lending Pool Addresses Provider smart contract which can be found [here](https://gw-mainnet-explorer.nervosdao.community/address/0x7Cf4311f11b3cA5EFd53A85df03A442Da9A9A57d/read-contract).

![image](https://user-images.githubusercontent.com/4950658/212688508-628553d2-4f16-4d21-8fb3-aa810d6c5bb9.png)

All Lending Pools when they are created receive the address of Lending Pool Addresses Provider in their "initialize" functions:
``` Solidity
  /**
   * @dev Function is invoked by the proxy contract when the LendingPool contract is added to the
   * LendingPoolAddressesProvider of the market.
   * - Caching the address of the LendingPoolAddressesProvider in order to reduce gas consumption
   *   on subsequent operations
   * @param provider The address of the LendingPoolAddressesProvider
   **/
  function initialize(ILendingPoolAddressesProvider provider) public initializer {
    _addressesProvider = provider;
    _maxStableRateBorrowSizePercent = 2500;
    _flashLoanPremiumTotal = 9;
    _maxNumberOfReserves = 128;
  }
```

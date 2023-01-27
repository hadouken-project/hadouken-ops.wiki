**Weighted Pools **

| pool name | bpt token symbol | tokens | weights | swap fee percentage | admin | Visible on UI | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- |
CKB/WBTC/ETH Weighted Pool | HDK-CKB-WBTC-ETH | WBTC/ETH/CKB | 33/33/34 | 0.30% |   | TRUE | ? |
CKB/ETH/USDC Weighted Pool | HDK-CKB-ETH-USDC | CKB/ETH/USDC | 33/33/34 | 0.30% |   | TRUE | ? |
ETH/USDC Weighted Pool | HDK-ETH-USDC | ETH/USDC | 50/50 | 0.30% |   | TRUE |   ? |
BNB/USDC Weighted Pool | HDK-BNB-USDC | BNB/USDC | 50/50 | 0.30% |   | TRUE | ? |
WBTC/USDC Weighted Pool | HDK-WBTC-USDC | WBTC/USDC | 50/50 | 0.30% |   | TRUE |  ? |
CKB/USDC Weighted Pool | HDK-CKB-USDC | CKB/USDC | 50/50 | 0.30% |   | TRUE |  ? |
CKB/ETH Weighted Pool | HDK-CKB-ETH | CKB/ETH | 50/50 | 0.30% |   | TRUE | ? |
CKB/WBTC Weighted Pool | HDK-CKB-WBTC | CKB/WBTC | 50/50 | 0.30% |   | TRUE |   ? |
Boosted TriCrypto Weighted Pool | Boosted-CKB-ETH-USD | HDK-LNR-CKB / HDK-LNR-ETH / HDK-Boosted-USD | 33/33/34 | 0.30% |   | TRUE | ? |


**Composable Pools  **

| pool name | bpt token symbol | tokens | swap fee percentage | admin | Visible on UI | rate provider | price rate cache duration | amplification coefficient | exempt from yield protocol fee flags | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Hadouken Boosted USD | HDK-Boosted-USD | HDK-LNR-USDC / HDK-LNR-USDT | 0.01% |   | TRUE | NA | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / BUSD\|BSC Stable Pool | HDK-Boosted-USD-BUSD-BSC | HDK-b-2pool / BUSD\|BSC | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / BUSD Stable Pool | HDK-Boosted-USD-BUSD | HDK-b-2pool / BUSD\|ETH | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / USDC\|BSC Stable Pool | HDK-Boosted-USD-USDC-BSC | HDK-b-2pool / USDC\|BSC | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / USDT\|BSC Stable Pool | HDK-Boosted-USD-USDT-BSC | HDK-b-2pool / USDT\|BSC | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / Celer USDC Stable Pool | HDK-Boosted-USD-CUSDC | HDK-b-2pool / cUSDC | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / Celer USDT Stable Pool | HDK-Boosted-USD-CUSDT | HDK-b-2pool / cUSDT | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| Hadouken Boosted USD / Celer BUSD Stable Pool | HDK-Boosted-USD-CBUSD | HDK-b-2pool / cBUSD | 0.01% |   | TRUE | HDK-b-2pool | 0 | 300 | FALSE | ? |
| cETH/ETH Composable Pool | CETH-ETH | cETH/ETH | 0.01% |   | TRUE | NA | 0 | 300 | FALSE | ? |
| cBTC/WBTC Composable Pool | CBTC-WBTC | cBTC/WBTC | 0.01% |   | TRUE | NA | 0 | 300 | FALSE | ? |

**Linear Pools**

| pool name | bpt token symbol | main token | wrapped token | tokens | swap fee percentage | admin | Visible on UI | upper target | lower target | Last updated |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Linear USDC | HDK-LNR-USDC | USDC | hUSDC | hUSDC / USDC | 0 |   | FALSE | 70 | 60 | ? |
| Linear USDT | HDK-LNR-USDT | USDT | hUSDT | hUSDT / USDT | 0 |   | FALSE | 70 | 60 | ? |
| Linear CKB | HDK-LNR-CKB | CKB | hCKB | hCKB / CKB | 0 |   | FALSE | 70 | 60 | ? |
| Linear ETH | HDK-LNR-ETH | ETH | hETH | hETH / ETH | 0 |   | FALSE | 70 | 60 | ? |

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

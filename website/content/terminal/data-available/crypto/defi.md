---
title: Decentralized Finance (DeFi)
description: This doc provides comprehensive information on how to access and interpret
  Uniswap statistics, dApps' data and Luna from the Cryptocurrency Decentralized Finance
  (DeFi) menu. This includes accessing details about tokens, stats, and pairs for
  Uniswap. It also guides on how to get data for dApps and the terra blockchain.
keywords:
- Cryptocurrency
- Decentralized Finance
- DeFi
- Uniswap statistics
- dApps information
- terra blockchain
- luna
- tokens
- stats
- pairs
- gdapps
- stvl
- sreturn
- lcsc
- crypto menu
---

import HeadTitle from '@site/src/components/General/HeadTitle.tsx';

<HeadTitle title="Decentralized Finance (DeFi) - Crypto - Data Available | OpenBB Terminal Docs" />

The Cryptocurrency Decentralized Finance (DeFi) menu gives the user the ability to delve deeper into Uniswap statistics (<a href="/terminal/reference/crypto/defi/tokens" target="_blank" rel="noreferrer noopener">tokens</a>, <a href="/terminal/reference/crypto/defi/stats" target="_blank" rel="noreferrer noopener">stats</a> and <a href="/terminal/reference/crypto/defi/pairs" target="_blank" rel="noreferrer noopener">pairs</a>), information about dApps (<a href="/terminal/reference/crypto/defi/gdapps" target="_blank" rel="noreferrer noopener">gdapps</a> and <a href="/terminal/reference/crypto/defi/stvl" target="_blank" rel="noreferrer noopener">stvl</a>) as well as information about terra blockchain (<a href="/terminal/reference/crypto/defi/sreturn" target="_blank" rel="noreferrer noopener">sreturn</a>) and luna (<a href="/terminal/reference/crypto/defi/lcsc" target="_blank" rel="noreferrer noopener">lcsc</a>).

### How to use

The Cryptocurrency Decentralized Finance (DeFi) menu is called upon by typing `defi`, while inside the `crypto` menu, which opens the following menu:

<img width="1512" alt="image" src="https://user-images.githubusercontent.com/46355364/218993889-59027f95-5819-4adc-bd4e-f829408a07a3.png"></img>

Alternatively, you can also type `/crypto/defi`. Within the Cryptocurrency Decentralized Finance (DeFi) menu you can find features that delve deeper in the world of decentralized finance.

### Examples

Delving deeper in Uniswap, we can start by looking at the tokens trade-able with `tokens`:

```txt
(🦋) /crypto/defi/ $ tokens

                             UniSwarp DEX Trade-able Tokens
┏━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━┓
┃ index ┃ symbol       ┃ name                       ┃ tradeVolumeUSD ┃ totalLiquidity ┃ txCount ┃
┡━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━┩
│ 0     │ BID          │ TopBidder                  │ 23.5M          │ 1.9M           │ 2736    │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 1     │ CHI          │ Chi Gastoken by 1inch      │ 19.4M          │ 19.9K          │ 76000   │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 2     │ XDEX         │ XDEFI Governance Token     │ 18.7M          │ 7.7M           │ 4449    │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 3     │ TUSD         │ TrueUSD                    │ 176.2M         │ 42K            │ 47439   │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 4     │ LON          │ Tokenlon                   │ 522.3M         │ 2M             │ 59116   │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 5     │ dDai         │ Dharma Dai                 │ 0              │ 4              │ 1       │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 6     │ STRIP        │ StripInu2                  │ 0              │ 0              │ 614     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 7     │ GST2         │ Gastoken.io                │ 2.1M           │ 127            │ 10912   │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 8     │ XGME         │ GameStonk.online           │ 0              │ 35.7K          │ 65      │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 9     │ SHKOOBYSHNAX │ SHKOOBY INU SHNAX          │ 0              │ 0              │ 47      │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 10    │ PORN         │ Porn DAO                   │ 2.3M           │ 1.9K           │ 321     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 11    │ TGBP         │ TrueGBP                    │ 24.1K          │ 4K             │ 791     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 12    │ $STEALTH     │ Stealth Standard           │ 9.2M           │ 193.4M         │ 1623    │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 13    │ ADIDAS       │ Adidas Originals Metaverse │ 4.5M           │ 0              │ 488     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 14    │ Nike         │ Nike RTFKT Studio          │ 75.8K          │ 0              │ 15      │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 15    │ DLTA         │ delta.theta                │ 3.1M           │ 4.2M           │ 3015    │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 16    │ Nike         │ Nike Metaverse             │ 4.5M           │ 0              │ 669     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 17    │ Nike         │ Nike RTFKT Studio          │ 131.6K         │ 0              │ 35      │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 18    │ PRADA        │ Prada Metaverse            │ 894.8K         │ 0              │ 196     │
├───────┼──────────────┼────────────────────────────┼────────────────┼────────────────┼─────────┤
│ 19    │ TCAD         │ TrueCAD                    │ 6.5K           │ 650            │ 142     │
└───────┴──────────────┴────────────────────────────┴────────────────┴────────────────┴─────────┘
```

Furthermore, we can also look at the recently added pairs with `pairs`:

```txt
(🦋) /crypto/defi/ $ pairs

                            Latest Added Pairs on Uniswap DEX
┏━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━━━━━━━┓
┃ created             ┃ pair         ┃ token0        ┃ token1         ┃ volumeUSD ┃ txCount ┃ totalSupply ┃
┡━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━━━━━━━┩
│ 2022-07-18 18:53:14 │ SFMOON/USDC  │ SuperFullMoon │ USD//C         │ 2M        │ 740     │ 5.7K        │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-17 06:53:05 │ WETH/FTP     │ Wrapped Ether │ For The People │ 609.4K    │ 222     │ 1.2M        │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-15 13:29:40 │ WETH/MJOLNIR │ Wrapped Ether │ Bull Machine   │ 365.3K    │ 1091    │ 128.5K      │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-15 01:02:28 │ GOOSE/WETH   │ Goose Coin    │ Wrapped Ether  │ 4.3M      │ 2267    │ 656.1K      │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-12 12:16:52 │ icc/USDT     │ ICC           │ Tether USD     │ 59.4K     │ 783     │ 0           │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-11 21:21:08 │ MEME/WETH    │ MEME COIN     │ Wrapped Ether  │ 218.1K    │ 2935    │ 20.3K       │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-11 13:16:51 │ BOI/WETH     │ Yellow Boi    │ Wrapped Ether  │ 233.1K    │ 2397    │ 0           │
├─────────────────────┼──────────────┼───────────────┼────────────────┼───────────┼─────────┼─────────────┤
│ 2022-07-10 20:09:26 │ WOW/WETH     │ LongDoge      │ Wrapped Ether  │ 350.2K    │ 1928    │ 316         │
└─────────────────────┴──────────────┴───────────────┴────────────────┴───────────┴─────────┴─────────────┘
```

When interested in dApps, it is possible to find the top DeFI dApps grouped by chain with `gdapps`:

![top DeFI dApps grouped by chain](https://user-images.githubusercontent.com/46355364/178734582-c9b96ce5-e0d5-4913-9e7d-ced35e4118d7.png)

Including a list of recent dApps with `ldapps`:

```txt
(🦋) /crypto/defi/ $ ldapps

┏━━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━━┓
┃ Name         ┃ Symbol ┃ Category     ┃ Chains        ┃ Change 1H    ┃ Change 1D (%) ┃ Change 7D    ┃ TVL ($) ┃
┃              ┃        ┃              ┃               ┃ (%)          ┃               ┃ (%)          ┃         ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━━┩
│ MakerDAO     │ MKR    │ CDP          │ Ethereum      │ 0.19         │ 2.21          │ 15.17        │ 8.538 B │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ Polygon      │ MATIC  │ Chain        │ Polygon       │ 0.29         │ 2.51          │ 28.58        │ 7.445 B │
│ Bridge &     │        │              │               │              │               │              │         │
│ Staking      │        │              │               │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ Lido         │ LDO    │ Liquid       │ Ethereum,     │ -0.16        │ 5.06          │ 45.24        │ 6.750 B │
│              │        │ Staking      │ Solana,       │              │               │              │         │
│              │        │              │ Moonriver,    │              │               │              │         │
│              │        │              │ Terra         │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ Uniswap      │ UNI    │ Dexes        │ Ethereum,     │ -0.34        │ 1.64          │ 21.93        │ 5.905 B │
│              │        │              │ Polygon,      │              │               │              │         │
│              │        │              │ Arbitrum,     │              │               │              │         │
│              │        │              │ Optimism,     │              │               │              │         │
│              │        │              │ Celo          │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ Curve        │ CRV    │ Dexes        │ Ethereum,     │ 0.03         │ 1.87          │ 15.60        │ 5.852 B │
│              │        │              │ Polygon,      │              │               │              │         │
│              │        │              │ Avalanche,    │              │               │              │         │
│              │        │              │ Fantom,       │              │               │              │         │
│              │        │              │ Arbitrum,     │              │               │              │         │
│              │        │              │ xDai,         │              │               │              │         │
│              │        │              │ Moonbeam,     │              │               │              │         │
│              │        │              │ Optimism,     │              │               │              │         │
│              │        │              │ Harmony,      │              │               │              │         │
│              │        │              │ Aurora        │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ WBTC         │ WBTC   │ Bridge       │ Ethereum      │ 1.54         │ 1.52          │ 7.59         │ 5.339 B │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ AAVE V2      │ AAVE   │ Lending      │ Ethereum,     │ 0.62         │ 2.22          │ 15.62        │ 4.993 B │
│              │        │              │ Polygon,      │              │               │              │         │
│              │        │              │ Avalanche     │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ Convex       │ CVX    │ Yield        │ Ethereum      │ -0.08        │ 4.28          │ 17.98        │ 3.909 B │
│ Finance      │        │              │               │              │               │              │         │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ JustLend     │ JST    │ Lending      │ Tron          │ -0.44        │ -0.18         │ 3.43         │ 3.311 B │
├──────────────┼────────┼──────────────┼───────────────┼──────────────┼───────────────┼──────────────┼─────────┤
│ PancakeSwap  │ CAKE   │ Dexes        │ Binance       │ 0.02         │ 0.90          │ 5.93         │ 2.996 B │
└──────────────┴────────┴──────────────┴───────────────┴──────────────┴───────────────┴──────────────┴─────────┘
```


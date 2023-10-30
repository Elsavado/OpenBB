---
title: Discovery
description: The Cryptocurrency Discovery section provides comprehensive details about
  various trending cryptocurrencies, NFTs, and decentralized apps. Users can look
  into the top coins, gain insights into the top NFTs and decentralized apps sorted
  by various categories, and go deeper into a specific country's currency trends.
keywords:
- Cryptocurrency Discovery
- crypto
- NFTs
- decentralized apps
- Bored Ape Yacht Club
- CryptoPunks
- Moonbirds
- Mutant Ape Yacht Club
- Doodles V4
- CLONE X - X TAKASHI MURAKAMI
- Azuki
- Bored Ape Kennel Club
- Space Doodles
- VeeFriends
- Meebits
- Otherdeed for Otherside
- Fluf World
- Cyber Kongz
- SandVegasCasinoClub Official
- Splinterlands
- PancakeSwap
- Alien Worlds
- Farmers World
- AtomicAssets
---

import HeadTitle from '@site/src/components/General/HeadTitle.tsx';

<HeadTitle title="Discovery - Crypto - Data Available | OpenBB Terminal Docs" />

The Cryptocurrency Discovery menu provides the option to look into a wide selection of trending coins (<a href="/terminal/reference/crypto/disc/trending" target="_blank" rel="noreferrer noopener">trending</a>), gainers and losers (<a href="/terminal/reference/crypto/disc/gainers" target="_blank" rel="noreferrer noopener">gainers</a> and <a href="/terminal/reference/crypto/disc/losers" target="_blank" rel="noreferrer noopener">losers</a>) as well as NFTs (<a href="/terminal/reference/crypto/disc/nft" target="_blank" rel="noreferrer noopener">nft</a>) and decentralized apps (<a href="/terminal/reference/crypto/disc/dex" target="_blank" rel="noreferrer noopener">dex</a>).

### How to use

The Cryptocurrency Discovery menu is called upon by typing `disc`, while inside the `crypto` menu, which opens the following menu:

<img width="800" alt="image" src="https://user-images.githubusercontent.com/46355364/218994037-0dc20c77-b7dc-4095-9c12-f12e11d4da68.png"></img>

Alternatively, you can also type `/crypto/disc`. Within the Cryptocurrency Discovery menu you have a variety of options to find that information about a coin, a NFT, a specific blockchain game, decentralized app or exchange. E.g. we can look into the top coins by typing `top` which returns the following table:

```
(🦋) /crypto/disc/ $ top

┏━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┓
┃ Symbol ┃ Name        ┃ Volume [$] ┃ Market Cap ┃ Market Cap Rank ┃ 7D Change [%] ┃ 24H Change [%] ┃
┡━━━━━━━━╇━━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━┩
│ btc    │ Bitcoin     │ 21.1B      │ 377.6B     │ 1               │ -2.38         │ -3.83          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ eth    │ Ethereum    │ 11.4B      │ 127.7B     │ 2               │ -7.47         │ -6.85          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdt   │ Tether      │ 46.4B      │ 66B        │ 3               │ 0.02          │ -0.03          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdc   │ USD Coin    │ 4.5B       │ 55.5B      │ 4               │ -0.06         │ -0.08          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ bnb    │ BNB         │ 633.4M     │ 36.5B      │ 5               │ -3.59         │ -3.30          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ busd   │ Binance USD │ 4.9B       │ 18B        │ 6               │ -0.20         │ -0.12          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ xrp    │ XRP         │ 895.6M     │ 15.1B      │ 7               │ -4.81         │ -3.58          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ ada    │ Cardano     │ 672.3M     │ 14.6B      │ 8               │ -7.89         │ -5.16          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ sol    │ Solana      │ 786.6M     │ 11.6B      │ 9               │ -8.54         │ -4.66          │
├────────┼─────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ doge   │ Dogecoin    │ 271.8M     │ 8.2B       │ 10              │ -11.58        │ -5.68          │
└────────┴─────────────┴────────────┴────────────┴─────────────────┴───────────────┴────────────────┘
```

### Examples

It is possible to delve deeper into a specific country by defining this for `top`. For example, you can look at stable coins by typing `top stablecoins` which returns the following:

```
(🦋) /crypto/disc/ $ top stablecoins

┏━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┓
┃ Symbol ┃ Name            ┃ Volume [$] ┃ Market Cap ┃ Market Cap Rank ┃ 7D Change [%] ┃ 24H Change [%] ┃
┡━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━┩
│ usdt   │ Tether          │ 46.5B      │ 66B        │ 3.00            │ 0.10          │ 0.04           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdc   │ USD Coin        │ 4.5B       │ 55.6B      │ 4.00            │ 0.00          │ 0.08           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ busd   │ Binance USD     │ 4.9B       │ 18B        │ 6.00            │ -0.14         │ 0.00           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ dai    │ Dai             │ 198.5M     │ 6.5B       │ 12.00           │ 0.20          │ 0.07           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ frax   │ Frax            │ 4.6M       │ 1.4B       │ 40.00           │ 0.13          │ -0.04          │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ tusd   │ TrueUSD         │ 71M        │ 1.2B       │ 44.00           │ 0.16          │ 0.18           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdp   │ Pax Dollar      │ 6.9M       │ 848.7M     │ 56.00           │ 0.15          │ 0.32           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdn   │ Neutrino USD    │ 2.7M       │ 750.3M     │ 60.00           │ 0.14          │ 0.10           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ usdd   │ USDD            │ 79.2M      │ 722.1M     │ 63.00           │ 0.42          │ 0.16           │
├────────┼─────────────────┼────────────┼────────────┼─────────────────┼───────────────┼────────────────┤
│ ustc   │ TerraClassicUSD │ 52.8M      │ 434.6M     │ 91.00           │ -30.88        │ -11.03         │
└────────┴─────────────────┴────────────┴────────────┴─────────────────┴───────────────┴────────────────┘
```

Furthermore, we can also look into NFTs by calling `nft` where we can apply sorting by using the `--sort` flag and selecting one of the options (using the arrow keys). For example:

```
(🦋) /crypto/disc/ $ nft --sort Avg Price [$]

                                            Top NFT collections
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Name                         ┃ Protocols ┃ Floor Price [$] ┃ Avg Price [$] ┃ Market Cap [$] ┃ Volume [$] ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━┩
│ Bored Ape Yacht Club         │ ethereum  │ 106.7K          │ 123.9K        │ 1.1B           │ 1.1M       │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ CryptoPunks                  │ ethereum  │ 80K             │ 111K          │ 800.1M         │ 1.2M       │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Moonbirds                    │ ethereum  │ 28.8K           │ 33.5K         │ 288M           │ 200.8K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Mutant Ape Yacht Club        │ ethereum  │ 20.7K           │ 23.6K         │ 402M           │ 920.1K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Doodles V4                   │ ethereum  │ 14.9K           │ 16.7K         │ 149.4M         │ 384.3K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ CLONE X - X TAKASHI MURAKAMI │ ethereum  │ 12K             │ 14.8K         │ 232.1M         │ 326.7K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Azuki                        │ ethereum  │ 13.3K           │ 14.7K         │ 133.3M         │ 205.7K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Bored Ape Kennel Club        │ ethereum  │ 8.6K            │ 10.8K         │ 83M            │ 118.8K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Space Doodles                │ ethereum  │ 16K             │ 10K           │ 89M            │ 10K        │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ VeeFriends                   │ ethereum  │ 9.2K            │ 8.8K          │ 94.1M          │ 35.4K      │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Meebits                      │ ethereum  │ 6.4K            │ 8.7K          │ 128M           │ 1.1M       │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Otherdeed for Otherside      │ ethereum  │ 3.1K            │ 5.9K          │ 306.1M         │ 562.6K     │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Fluf World                   │ ethereum  │ 11.3K           │ 5K            │ 113.2M         │ 25.2K      │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ Cyber Kongz                  │ ethereum  │ 22.9K           │ 3.1K          │ 114.7M         │ 3.1K       │
├──────────────────────────────┼───────────┼─────────────────┼───────────────┼────────────────┼────────────┤
│ SandVegasCasinoClub Official │ ethereum  │ -1              │ 336           │ 49.9M          │ 3.7K       │
└──────────────────────────────┴───────────┴─────────────────┴───────────────┴────────────────┴────────────┘
```

Lastly, we can obtain the top 5 decentralized applications, sorted by daily user by using `dapps` which returns the following:

```
(🦋) /crypto/disc/ $ dapps -l 5

                            Top Decentralized Applications
┏━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━┓
┃ Name          ┃ Category ┃ Protocols               ┃ Daily Users ┃ Daily Volume [$] ┃
┡━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━┩
│ Splinterlands │ games    │ hive,wax                │ 305.1K      │ 8K               │
├───────────────┼──────────┼─────────────────────────┼─────────────┼──────────────────┤
│ PancakeSwap   │ defi     │ binance-smart-chain     │ 289.3K      │ 223.7M           │
├───────────────┼──────────┼─────────────────────────┼─────────────┼──────────────────┤
│ Alien Worlds  │ games    │ wax,binance-smart-chain │ 235.6K      │ 759.2K           │
├───────────────┼──────────┼─────────────────────────┼─────────────┼──────────────────┤
│ Farmers World │ games    │ wax                     │ 111.7K      │ 2.3K             │
├───────────────┼──────────┼─────────────────────────┼─────────────┼──────────────────┤
│ AtomicAssets  │ other    │ wax,eos                 │ 108.9K      │ 226.3K           │
└───────────────┴──────────┴─────────────────────────┴─────────────┴──────────────────┘
```


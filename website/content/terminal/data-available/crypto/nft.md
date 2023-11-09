---
title: Non Fungible Token (NFT)
description: This page provides a guide on how to use the Non Fungible Token (NFT)
  menu for exploring statistics of specific NFTs, exemplified with the 'mutant-ape-yacht-club'
  NFT. The page also explains navigation within the crypto menu.
keywords:
- Non Fungible Token
- NFT
- /crypto/nft
- NFT statistics
- crypto menu
- nft menu
- specific NFT
- mutant-ape-yacht-club
---

import HeadTitle from '@site/src/components/General/HeadTitle.tsx';

<HeadTitle title="Non Fungible Token (NFT) - Crypto - Data Available | OpenBB Terminal Docs" />

The Non Fungible Token (NFT) menu gives the user the ability to dive into certain NFTs (<a href="/terminal/reference/crypto/nft/stats/" target="_blank" rel="noreferrer noopener">stats</a>).

## How to use

The Non Fungible Token (NFT) menu is called upon by typing `nft`, while inside the `crypto` menu, which opens the following menu:

<img width="800" alt="image" src="https://user-images.githubusercontent.com/46355364/218995031-6bfc4622-4c23-4ddc-93ad-c3b57ed11e3b.png"></img>

Alternatively, you can also type `/crypto/nft`. Within the Non Fungible Token (NFT) menu you can explore the statistics of specific NFTs you are interested in.

We can look into the statistics of a specific NFT once you know the slug (e.g. <a href="https://opensea.io/collection/mutant-ape-yacht-club" target="_blank" rel="noreferrer noopener">mutant-ape-yacht-club</a>) with `stats` as follows:

```
2022 Jul 13, 08:10 (🦋) /crypto/nft/ $ stats mutant-ape-yacht-club

                     Collection Stats
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Metric                         ┃ Value                 ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━┩
│ Name                           │ Mutant Ape Yacht Club │
├────────────────────────────────┼───────────────────────┤
│ Floor Price (ETH)              │ 19.70                 │
├────────────────────────────────┼───────────────────────┤
│ Number of Owners               │ 13029.00              │
├────────────────────────────────┼───────────────────────┤
│ Market Cap (ETH)               │ 404479.49             │
├────────────────────────────────┼───────────────────────┤
│ Average Price ETH              │ 12.91                 │
├────────────────────────────────┼───────────────────────┤
│ One day volume (ETH)           │ 300.75                │
├────────────────────────────────┼───────────────────────┤
│ One day change (%)             │ -36.10                │
├────────────────────────────────┼───────────────────────┤
│ One day sales (ETH)            │ 14.00                 │
├────────────────────────────────┼───────────────────────┤
│ One day average price (ETH)    │ 21.48                 │
├────────────────────────────────┼───────────────────────┤
│ Thirty day volume (ETH)        │ 18341.20              │
├────────────────────────────────┼───────────────────────┤
│ Thirty day change (%)          │ 18.40                 │
├────────────────────────────────┼───────────────────────┤
│ Thirty day sales (ETH)         │ 959.00                │
├────────────────────────────────┼───────────────────────┤
│ Thirty day average price (ETH) │ 19.13                 │
├────────────────────────────────┼───────────────────────┤
│ Total Supply (ETH)             │ 19424.00              │
├────────────────────────────────┼───────────────────────┤
│ Total Sales (ETH)              │ 33412.00              │
├────────────────────────────────┼───────────────────────┤
│ Total Volume (ETH)             │ 431381.31             │
├────────────────────────────────┼───────────────────────┤
│ Creation Date                  │ Aug 29, 2021          │
├────────────────────────────────┼───────────────────────┤
│ URL                            │ -                     │
└────────────────────────────────┴───────────────────────┘
```


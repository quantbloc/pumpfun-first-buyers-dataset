# pump.fun first buyers dataset: 50 Solana tokens

For 50 tokens born on pump.fun: the first 10 buyers and the 10 largest realized wallet gains, with what each wallet invested, sold for and gained. Three CSV files, built from on-chain trades, read on 29 December 2026 between 20:26 and 20:34 UTC. The files are a frozen copy; the token pages on QuantBloc keep moving.

Published by [QuantBloc](https://quantbloc.com), an analytics site for Solana wallets that trade pump.fun tokens.

## Read this first: these 50 tokens are not a random sample

They were picked by hand among tokens created in the previous 30 days, with an all-time high above $100,000, more than 500 wallets, and trades in the last three days. We left out offensive names, brands and fake "official" tokens, and 11 tokens where a single wallet bought about 79% of the supply in the first block. In this file, 1,988 of the 2,500 first buyers counted (50 per token) sold for more than they invested. **Do not read that as the odds of a first buyer on pump.fun.** It only describes these 50 selected tokens.

## Files

| File | Rows | One row is |
|---|---|---|
| `data/tokens.csv` | 50 | a token: creation date, creator wallet, time to PumpSwap, all-time high, and what its first 50 buyers did (counts only) |
| `data/first_buyers.csv` | 500 | one of the first 10 buyers of a token |
| `data/top_gains.csv` | 500 | one of the 10 largest realized gains on a token |

## Columns

- `mint`: token address. `url`: the token page on QuantBloc, with the chart, the trades and the full wallet addresses.
- `wallet`, `creator_wallet`: shortened address (first 4 and last 4 characters). No two wallets in these files share the same short form, so you can still follow a wallet from one token to another.
- `rank`: in `first_buyers.csv`, the order of the first buy on the chain (block, then position in the block). In `top_gains.csv`, the order of the gain in SOL, so the dollar column is not always strictly decreasing.
- `seconds_to_pumpswap`: from creation to the move to PumpSwap. `seconds_to_ath`: from creation to the all-time high.
- `ath_usd`: highest market cap (not a token price), in dollars: highest price x 1 billion tokens.
- `is_creator`: `true` when the wallet created the token. On 41 of the 50 tokens, the first buyer is the creator.
- `invested_usd`, `sold_for_usd`, `gain_usd`: totals of all the buys and sells of the wallet on that token. Rounded to the cent, so a one-cent difference can appear.
- `gain_pct`: gain in SOL divided by SOL invested, x 100. The SOL price moves between a buy and a sell, so it can differ from the ratio of the two dollar columns.
- `status`: `sold_all`, `transferred` (tokens sent to another wallet), `holding`, `partial` (sold a part), `no_buy`.

## Method and limits

- Gain = amount sold for minus amount invested, with the PumpSwap fee on buys counted. pump.fun curve fees, network fees and bot fees are not deducted.
- If a wallet sold more tokens than it bought (tokens received from another wallet), only the bought part counts.
- Unsold tokens do not count as a gain. When `status` is `transferred`, the tokens left the wallet without a sale: the negative number is not always a real loss.
- Dollar values use the SOL price of the minute of each trade.
- Trades on pump.fun, PumpSwap and part of Meteora. A trade made elsewhere is missing.
- One wallet is not always one person: the same person can use several wallets.
- Past statistics, not investment advice. A wallet listed here is not a recommendation.

## Questions this file can answer

- Which wallets were among the first buyers of several of these tokens?
- How much did the first buyers invest, and did they sell everything?
- How long did these tokens take to reach PumpSwap, then their peak?

## Go further

- Other tokens: [the token list](https://quantbloc.com/token-list)
- One wallet: [how to check a Solana wallet](https://quantbloc.com/articles/check-solana-wallet)
- How the numbers are made: [methodology](https://quantbloc.com/methodology)

## Cite

> QuantBloc, *pump.fun first buyers dataset: 50 Solana tokens*, data of 29 December 2026, https://github.com/quantbloc/pumpfun-first-buyers-dataset (CC BY 4.0)

## Licence and contact

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to use, including commercially, with credit, a link to the licence, and a note if you changed the data. Please link to https://quantbloc.com.

A mistake, or a line to remove? Open an issue on this repository.

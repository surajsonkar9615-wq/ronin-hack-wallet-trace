# ronin-hack-wallet-trace
# Ronin Bridge Hack: Wallet Trace

On 23 March 2022, about 173,600 ETH and 25.5M USDC were stolen from the Ronin Bridge. This is my first attempt at tracing part of that money using Etherscan.

## Transactions I looked at

| Date (UTC) | Direction | Amount (ETH) | Counterparty | Tx |
|---|---|---|---|---|
| 2022-03-23 | In | 1.0569 ETH | Binance 20 | [view](https://etherscan.io/tx/0xe0669bbaaa12cf5ecc682848ddc373a9b86e1351bccc01092b744099bf52a87d) |
| 2022-03-23 | In | 173,600 ETH | Ronin Bridge | [view](https://etherscan.io/tx/0xc28fad5e8d5e0ce6a2eaf67b6687be5d58113e16be590824d6cfa1a94467d0b7) |
| 2022-03-23 | In | 25,500,000 USDC | Ronin Bridge | [view](https://etherscan.io/tx/0xed2c72ef1a552ddaec6dd1f5cddf0b59a8f37f82bdda5257d9c7c37db7bb9b08) |
| 2022-05-03 | Out | 23,528.8 ETH | 0x3e37627dEAA754090fBFbb8bd226c1CE66D255e9 | [view](https://etherscan.io/tx/0xfd578594dfc23e8ec1403e79ab96cff14c4941b03bbd67674df925faecf32eec) |
| 2022-05-04 | Out | 12,595.3 ETH | 0x08723392Ed15743cc38513C4925f5e6be5c17243 | [view](https://etherscan.io/tx/0xa0427076e8a3ae2aca5e94928c71a54bbc02bd7c56930f4b126336a21baebc2d) |
| 2023-03-17 | In | 100 ETH | Euler Finance Exploiter 2 | [view](https://etherscan.io/tx/0x202a67d3a1d52e4dd5e1eebe49da511164b6e4a1ebe717dcf4674dd83a2bd457) |

## Red flags
- Wallet received about 1 ETH from a Binance address roughly 12 minutes before the theft
- Very large outgoing transfers
- Both receiving addresses are labelled "OFAC Blocked" on Etherscan (label seen today)
- A transfer from another exploiter's wallet

## What I have not traced yet
- What happened to the 25.5M USDC after it reached this wallet
- Outgoing transactions between 23 March and 3 May 2022
- Where the funds went after the two blocked addresses

*Independent learning project using public data. It may contain errors.*

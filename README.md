# ronin-hack-wallet-trace
# Ronin Bridge Hack: Wallet Trace

On 23 March 2022, about 173,600 ETH and 25.5M USDC were stolen from the Ronin Bridge. This is my first attempt at tracing part of that money using Etherscan.

## Transactions I looked at

| Date (UTC) | Direction | Amount  | Counterparty | Tx |
|---|---|---|---|---|
| 2022-03-23 | In | 1.0569 ETH | Binance 20 | [view](https://etherscan.io/tx/0xe0669bbaaa12cf5ecc682848ddc373a9b86e1351bccc01092b744099bf52a87d) |
| 2022-03-23 | In | 173,600 ETH | Ronin Bridge | [view](https://etherscan.io/tx/0xc28fad5e8d5e0ce6a2eaf67b6687be5d58113e16be590824d6cfa1a94467d0b7) |
| 2022-03-23 | In | 25,500,000 USDC | Ronin Bridge | [view](https://etherscan.io/tx/0xed2c72ef1a552ddaec6dd1f5cddf0b59a8f37f82bdda5257d9c7c37db7bb9b08) |
| 2022-05-03 | Out | 23,528.8 ETH | 0x3e37627dEAA754090fBFbb8bd226c1CE66D255e9 | [view](https://etherscan.io/tx/0xfd578594dfc23e8ec1403e79ab96cff14c4941b03bbd67674df925faecf32eec) |
| 2022-05-04 | Out | 12,595.3 ETH | 0x08723392Ed15743cc38513C4925f5e6be5c17243 | [view](https://etherscan.io/tx/0xa0427076e8a3ae2aca5e94928c71a54bbc02bd7c56930f4b126336a21baebc2d) |
| 2023-03-17 | In | 100 ETH | Euler Finance Exploiter 2 | [view](https://etherscan.io/tx/0x202a67d3a1d52e4dd5e1eebe49da511164b6e4a1ebe717dcf4674dd83a2bd457) |

**Wallet traced:** [0x098B716B8Aaf21512996dC57EB0615e2383E2f96](https://etherscan.io/address/0x098B716B8Aaf21512996dC57EB0615e2383E2f96)
## Where the USDC went
All 25.5M USDC left the hacker wallet in 5 transfers to 2 wallets.

| Amount (USDC) | To | Tx |
|---|---|---|
| 1,000,000 | 0xe708f17240732bBfa1BaA8513F66b665Fbc7ce10 | [view](https://etherscan.io/tx/0x55ae6a400fb41abe493f5f70bba0d6aa4386e2b082ad3ffc851bf22a3dfa7e9b) |
| 1,000,000 | 0x665660F65e94454A64b96693a67a41D440155617 | [view](https://etherscan.io/tx/0x685e095d1f79f1f1af83cf2549a63857b25df28d5b316d514780a4a1c0ad4823) |
| 10,000,000 | 0x665660F65e94454A64b96693a67a41D440155617 | [view](https://etherscan.io/tx/0x4e6d5f19c5237caa30b947e2b6137fec1bb0cb89d11d97bbfeb625909b407680) |
| 10,000,000 | 0xe708f17240732bBfa1BaA8513F66b665Fbc7ce10 | [view](https://etherscan.io/tx/0xbb0c1380942c22799dea1df70cca4b4640f1f38760cb9dac9900d0d8099af7c1) |
| 3,500,000 | 0x665660F65e94454A64b96693a67a41D440155617 | [view](https://etherscan.io/tx/0x287dad48bfea44fcd5e180a9109e51e56bda64504d3242879c2575d83265c538) |

**Summary:** 14.5M to 0x6656...5617 and 11M to 0xe708...ce10.

## Red flags
- Wallet received about 1 ETH from a Binance address roughly 12 minutes before the theft
- Very large transfers
- All USDC was moved out soon after the theft, split between two wallets
- Two receiving addresses are labelled "OFAC Blocked" on Etherscan (label seen today)
- A transfer from another exploiter's wallet

## What I have not traced yet
- What the two USDC wallets did next
- Outgoing transactions between 23 March and 3 May 2022
- Where the funds went after the two blocked addresses

*Independent learning project using public data. It may contain errors.*

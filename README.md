# ronin-hack-wallet-trace
# Ronin Bridge Hack: Wallet Trace

On 23 March 2022, about 173,600 ETH and 25.5M USDC were stolen from the Ronin Bridge. This is my first attempt at tracing part of that money using Etherscan.

## Transactions I looked at
| Date (UTC) | Direction | Amount (ETH) | Counterparty | Tx |
|---|---|---|---|---|
| 2022-05-03 | Out | 23,528.8 | 0x3e37627dEAA754090fBFbb8bd226c1CE66D255e9 | [view](https://etherscan.io/tx/0xfd578594dfc23e8ec1403e79ab96cff14c4941b03bbd67674df925faecf32eec) |
| 2022-05-04 | Out | 12,595.3 | 0x08723392Ed15743cc38513C4925f5e6be5c17243 | [view](https://etherscan.io/tx/0xa0427076e8a3ae2aca5e94928c71a54bbc02bd7c56930f4b126336a21baebc2d) |
| 2023-03-17 | In | 100 | Euler Finance Exploiter 2 | [view](https://etherscan.io/tx/0x202a67d3a1d52e4dd5e1eebe49da511164b6e4a1ebe717dcf4674dd83a2bd457) |

## Red flags
- Very large outgoing transfers
- Both receiving addresses are labelled "OFAC Blocked" on Etherscan (label seen today)
- A transfer from another exploiter's wallet

## What I have not traced yet
- Where the funds went after these two addresses

*Independent learning project using public data. It may contain errors.*

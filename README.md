# Decentralised stablecoin

A stablecoin designed to stay close to $1. People can only create coins if they first lock up enough crypto as security.

## What it does

- Accepts wrapped ETH and wrapped BTC as collateral
- Gets live prices from Chainlink price feeds
- Requires at least $200 of collateral for every $100 of coins
- Lets others close an unsafe position and earn a 10% bonus
- Includes unit tests, plus an invariant test that the collateral is worth more than the total supply

## Built with

Solidity, Foundry, OpenZeppelin and Chainlink

## Run it

```bash
git submodule update --init --recursive
forge build
forge test
```

## Note

The main logic is in `src/DSCEngine.sol`. I built this while learning. It is not audited, so do not use it with real money.

## BTC-NFT-Backed Loan

A minimal Clarity smart-contract project that implements dynamic NFTs used as collateral for loans. NFTs have on-chain attributes that change based on loan and repayment state. The repository includes the Clarity contract, sample tests, and a small JS test harness using Clarinet/Vitest.

## Contents

- `contracts/btc-nft-backed-loan.clar` — main contract implementing the dynamic NFT and loan logic.
- `tests/` — example Vitest tests that run against Clarinet simnet.
- `Clarinet.toml` — Clarinet configuration.
- `package.json` — test and dev scripts.

## Features

- Mint dynamic NFTs with on-chain attributes (rarity, power-level, condition).
- List an NFT as collateral for a loan offer.
- Lenders can offer loans for listed NFTs; NFTs transfer to the contract for the loan duration.
- Track loans, repayments, missed payments, and loan status.

## Key contract functions

- `mint-nft(recipient)` — mint a new `dynamic-nft` token to `recipient`. Returns `token-id`.
- `list-nft-for-loan(token-id, requested-amount, min-duration, max-interest)` — owner lists their NFT for loan offers.
- `offer-loan(token-id, amount, interest-rate, duration)` — lender offers a loan matching an existing listing. Transfers STX and the NFT is moved to the contract.
- Read-only getters: `get-token-attributes`, `get-loan-details`, `get-token-loan`, `get-loan-listing`.

Error codes (some examples):

- `ERR_NOT_AUTHORIZED` — caller not owner.
- `ERR_NFT_NOT_FOUND` — NFT owner lookup failed.
- `ERR_ALREADY_LISTED` / `ERR_NOT_LISTED` — listing state errors.
- `ERR_INSUFFICIENT_VALUE` — offer doesn't meet listing requirements.

See the contract source for full behavior and additional helpers.

## Requirements

- Node.js (v18+ recommended)
- npm
- Clarinet (for local Clarity testing/deployment)

Install Clarinet following the official docs: https://docs.hiro.so/clarinet

## Setup

1. Install JS dependencies:

```bash
npm install
```

2. (Optional) Ensure Clarinet is installed and available on PATH for `clarinet check`.

## Running tests

This repo uses Vitest + Clarinet test environment. Run the tests with:

```bash
npm test
```

The `package.json` includes convenience scripts:

- `npm test` — run tests once.
- `npm run test:report` — run tests with coverage and timing.
- `npm run test:watch` — watch contract/test files and re-run tests on change.

You can also run a Clarinet check directly:

```bash
clarinet check
```

## Interacting with the contract

This project is intended to be used via Clarinet or the Clarinet JS SDK. Example patterns:

- To mint an NFT from a script or REPL, call `mint-nft` with the recipient principal.
- To list an NFT for loan, the NFT owner calls `list-nft-for-loan` with desired parameters.
- Lenders call `offer-loan` and must transfer the STX amount included in `amount`.

Example (conceptual, Clarinet SDK):

```js
// simnet.callReadOnlyFn or callPublicFunction via Clarinet SDK
// mint:
simnet.callPublicFunction('btc-nft-backed-loan', 'mint-nft', [principalCV(recipient)], deployer);

// list:
simnet.callPublicFunction('btc-nft-backed-loan', 'list-nft-for-loan', [uintCV(tokenId), uintCV(1000000), uintCV(100), uintCV(500)], owner);

// offer:
simnet.callPublicFunction('btc-nft-backed-loan', 'offer-loan', [uintCV(tokenId), uintCV(amount), uintCV(interestRate), uintCV(duration)], lender);
```

See `tests/` for a working example of how the test harness initializes `simnet` and calls read-only functions.

## Notes & Next steps

- The contract contains helper functions for payment calculation and basic loan lifecycle. Consider adding explicit repayment and default handling functions if needed.
- Add more unit tests that cover happy paths and edge cases (re-entrancy checks, underflow/overflow guards, and permission checks).

## Contributing

Feel free to open issues or PRs. If you're adding functionality, please add tests and update the README with any new usage examples.

## License

This project currently has no license set in `package.json`. Add a LICENSE file if you intend to open-source it.

---

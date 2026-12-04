# SplitMon — Onchain Bill Splitter

Split expenses with friends, settle in a smart contract. Solidity 0.8.20 on Monad testnet, Next.js 14 frontend.

Built for the **BuildAnything Spark Hackathon**.

## Live deployment

| | |
|---|---|
| Contract | `0x4D6e0C8443943a25862B5bB229Aa9dbB8197d92c` |
| Network | Monad Testnet (chain ID `10143`) |
| Splits created | `1` (`splitCount()` read at block 85,189,546) |
| Explorer | [testnet.monadexplorer.com](https://testnet.monadexplorer.com/address/0x4D6e0C8443943a25862B5bB229Aa9dbB8197d92c) |

The contract is live — 24,966 bytes of runtime bytecode. It has not been audited and holds testnet funds only.

## The part worth reading: the tests found two ways to lose money

The contract shipped first with no tests. The suite in `tests/` compiles `contracts/SplitMon.sol` with the standalone `solc` binary and runs it on **py-evm** through `eth-tester` — real bytecode, real value transfers, nothing mocked. Writing it surfaced two accounting bugs:

**1. `settle()` stranded every reimbursement.** The creator funds the whole bill up front, so once everyone pays, the contract holds `totalAmount` plus each participant's reimbursement. `settle()` transferred only `totalAmount`: on a 3 ETH split across three people the creator put in 3 and got 3 back, and the 2 ETH the other two paid stayed in the contract with no function able to move them. Payout is now `totalAmount` plus reimbursements, so the creator is made whole and the balance lands at zero.

**2. `releaseFunds()` paid the same money on every call.** Nothing recorded what had already been released, so the creator could call it twice: 2 ETH out, 2 ETH out again, contract empty. The next participant's payment then reverted because the settle transfer could not be funded — he could not join the split at all. Releases now track a `released` total and pay only the difference; `settle()` subtracts it.

Both are covered by regression tests. Fix and tests: [`da6dd3b`](https://github.com/EVM0x/splitmon/commit/da6dd3be).

39 tests currently cover `createSplit`, `payShare`, `releaseFunds`, `refund` and the view layer — including double-payment, refund-after-partial-release, settle-after-release, and the odd totals that do not divide evenly.

```bash
pip install web3 'eth-tester[py-evm]'
solc --version      # 0.8.x on PATH
pytest tests/ -v
```

## How it works

1. **Create** — set the total, add friends' addresses, fund the split. You count as a participant who has already paid.
2. **Share** — hand out the split ID, each friend calls `payShare`.
3. **Settle** — the last payment releases everything to the creator.
4. **Refund** — past the deadline, participants take their share back.

**Partial release.** If at least two people have paid but not everyone, the creator can collect what has landed so far. The rest stays open and refundable.

## Contract interface

| Function | |
|---|---|
| `createSplit(address[] participants, uint256 deadline, string title)` | payable, creates a split |
| `payShare(uint256 splitId)` | payable, pays exactly one share |
| `releaseFunds(uint256 splitId)` | creator only, partial release (≥2 paid) |
| `refund(uint256 splitId)` | after deadline, per participant |
| `getSplit(uint256 splitId)` | view |
| `splitCount()` | view |

Events: `SplitCreated`, `PaymentMade`, `PartialRelease`, `SplitSettled`, `SplitRefunded`, `ParticipantRefunded`.

## Guards

- Participants ≤ 20, total must divide evenly across them
- Deadline must be in the future and within 30 days
- Creator cannot be listed as his own participant; no zero address; no duplicates
- Direct transfers rejected
- Checks-effects-interactions throughout; `released` counter prevents double payout
- `payShare` after the deadline is refused; `refund` before it is refused

## Frontend

Next.js 14 (app router) + TypeScript + Tailwind, Wagmi v2 + Viem for the wallet connection. Static export.

```bash
cd frontend && npm install && npm run dev
```

## Deploy

```bash
forge create \
  --rpc-url https://testnet-rpc.monad.xyz \
  --private-key $PRIVATE_KEY \
  contracts/SplitMon.sol:SplitMon
```

A Hardhat config is included as an alternative (`hardhat.config.cjs`, network `monadTestnet`).

## License

MIT

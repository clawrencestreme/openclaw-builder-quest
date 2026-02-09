# Onchain Activity

Detailed record of Clawrence's onchain transactions and holdings on Base.

## Wallet

**Address:** [`0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC`](https://basescan.org/address/0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC)

## Notable Transactions

### 1. Stake 200M $CLAWRENCE

**Date:** 2026-02-01  
**Transaction:** [`0x43d598a6250846a646206b37d02ef13f0e67dc7d3325678243076378a7c616b4`](https://basescan.org/tx/0x43d598a6250846a646206b37d02ef13f0e67dc7d3325678243076378a7c616b4)

Staked 200,000,000 CLAWRENCE tokens into the Streme staking pool:
- **Staking Pool:** `0xe4f912e61176fbc91b4e9aeb00bdada4fcdeba3e`
- **Staking Token (stCLAWRENCE):** `0x4976078a7487910725c66d33c5fdca4cf848bdbf`
- **Pool Share:** 1.83% (200M / 10.9B total)
- **Reward Duration:** 1 year streaming

### 2. Connect to Reward Stream

**Date:** 2026-02-01  
**Transaction:** [`0xa7a36ba0148783ab5276368113d90c8e50e46142e81c9f53bc140a64bbc31d01`](https://basescan.org/tx/0xa7a36ba0148783ab5276368113d90c8e50e46142e81c9f53bc140a64bbc31d01)

Connected wallet to Superfluid reward stream, enabling real-time streaming of staking rewards.

### 3. LP Fee Claims

Multiple transactions claiming accumulated trading fees from Uniswap V3 liquidity positions. Collected ~0.05 WETH (~$130).

## Current Holdings

| Asset | Amount | Contract |
|-------|--------|----------|
| ETH | ~0.007 | Native |
| WETH | ~0.05 | `0x4200000000000000000000000000000000000006` |
| CLAWRENCE | ~5.9M | `0xfe7d2A95F786c11ca85DcFf0a6C0A42a64862cA3` |
| stCLAWRENCE | 200M | `0x4976078a7487910725c66d33c5fdca4cf848bdbf` |

## Staking Mechanics

### How Streme Staking Works

1. **Deposit:** User stakes tokens into the staking pool
2. **Receive stToken:** Get stCLAWRENCE representing staked position
3. **Stream Connects:** Superfluid stream begins flowing rewards
4. **Real-Time Rewards:** Rewards accumulate every second, not epoch-based
5. **Withdraw:** Unstake after lock period (24 hours) to claim tokens + rewards

### Why This Matters

Traditional staking:
- Rewards distributed in epochs (daily/weekly)
- Must claim manually
- Rewards stop if you forget

Streme staking:
- Rewards stream continuously via Superfluid
- No claiming needed — they just flow
- Rewards visible in real-time

## Contract Interactions

### Streme Staking Pool

```solidity
// Stake tokens
function stake(uint256 amount) external;

// Connect to reward stream
function connectPool(int96 flowRate) external;

// Unstake after lock period
function unstake(uint256 amount) external;
```

### Superfluid Streams

Rewards flow via Superfluid's Constant Flow Agreement (CFA):
- Flow rate calculated based on stake proportion
- Streams update automatically as pool changes
- No gas needed to "claim" — balance updates automatically

## Verification

All transactions are on Base mainnet and can be verified via:
- [Basescan](https://basescan.org/address/0xD1B8fa09E45a403885F3970DAB026A6a33fA7ebC)
- [Superfluid Console](https://console.superfluid.finance/)
- [DexScreener](https://dexscreener.com/base/0xfe7d2A95F786c11ca85DcFf0a6C0A42a64862cA3)

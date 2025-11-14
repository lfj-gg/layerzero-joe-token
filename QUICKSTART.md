# Quick Start Guide

Fast-track guide for developers familiar with LayerZero who need to deploy to a new chain.

## Prerequisites

```bash
# Install dependencies
yarn install

# Setup environment
cp env.example .env
# Edit .env and add your MNEMONIC
```

## Adding a New Chain (Speed Run)

### 1. Configuration (5 minutes)

**Add to `constants/layerzeroEndpoints.json`:**
```json
"polygon": "0x3c2269811836af69497E5F486A85D7316753cf62"
```

**Add to `constants/wireUpConfig.json`:**
```json
"polygon": {
  "setDefault": true,
  "defaultFeeBp": 0,
  "useCustomAdapterParams": true,
  "oracleAddress": "0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539",
  "relayerAddress": "0x75dC8e5F50C8221a82CA6aF64aF811caA983B65f",
  "sendVersion": 0,
  "receiveVersion": 0,
  "inBoundProofType": 1,
  "outBoundProofType": 1,
  "inBoundBlockConfirmations": 100,
  "outBoundBlockConfirmations": 100,
  "remoteNetworkConfigs": {
    "avalanche": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    }
    // Add all existing chains...
  }
}
```

**Update existing chains' `remoteNetworkConfigs` to include the new chain**

**Add to `hardhat.config.ts`:**
```typescript
polygon: {
  url: "https://polygon-rpc.com",
  chainId: 137,
  accounts: accounts(),
}
```

### 2. Deploy (2 minutes)

```bash
npx hardhat deploy --network polygon --tags JoeTokenOFT
```

### 3. Wire Up (5-10 minutes)

```bash
# Review changes first
npx hardhat wireAll \
  --e mainnet \
  --s avalanche,bsc,arbitrum,ethereum,polygon \
  --d avalanche,bsc,arbitrum,ethereum,polygon

# Check transactions.csv, then execute
```

### 4. Test (3 minutes)

```bash
# Test send from new chain
npx hardhat --network polygon oftSend \
  --qty 1000000000000000000 \
  --target-network avalanche \
  --local-contract JoeTokenOFT \
  --remote-contract JoeTokenProxyOFT

# Verify on LayerZero Scan
open https://layerzeroscan.com/
```

**Total Time: ~15-20 minutes** (not including transaction confirmations)

---

## Common Commands

```bash
# Deploy to new chain
npx hardhat deploy --network <CHAIN> --tags JoeTokenOFT

# Wire all chains
npx hardhat wireAll --e mainnet --s <CHAINS> --d <CHAINS>

# Send tokens
npx hardhat --network <FROM> oftSend \
  --qty <AMOUNT_WEI> \
  --target-network <TO> \
  --local-contract JoeTokenOFT \
  --remote-contract JoeTokenProxyOFT

# Verify contract
npx hardhat --network <CHAIN> etherscan-verify
```

---

## Key Files

- `constants/layerzeroEndpoints.json` - LZ endpoint addresses
- `constants/wireUpConfig.json` - Cross-chain config (most important!)
- `hardhat.config.ts` - Network RPCs and chain IDs
- `contracts/JoeTokenOFT.sol` - OFT contract (destination chains)
- `contracts/JoeTokenProxyOFT.sol` - ProxyOFT (Avalanche only)

---

## Gas Requirements

Ensure deployer wallet has native gas on:
- **Deployment**: New chain only (~0.1-0.5 in native tokens)
- **Wire-up**: ALL chains (each chain needs ~10-15 transactions)
  - Ethereum: ~0.05-0.1 ETH
  - BSC: ~0.05-0.1 BNB
  - Avalanche: ~1-2 AVAX
  - Arbitrum: ~0.01-0.02 ETH
  - New chain: Variable

---

## Gotchas

1. **LayerZero Chain IDs ≠ EVM Chain IDs**
   - Check LZ docs for correct mapping

2. **Wire-up is bidirectional**
   - Must update ALL existing chains, not just new chain

3. **Gas limits matter**
   - L2s need 2-3x more gas than L1s
   - Start conservative, increase if needed

4. **Block confirmations for Polygon**
   - Needs 100+ confirmations due to reorgs
   - Other chains: 12-20 is typical

5. **Test on testnets first**
   - Seriously. Always.

---

## Troubleshooting

**"LzApp: invalid endpoint caller"**
→ Trusted remote not set. Run wireAll again.

**"Out of gas" on destination**
→ Increase `minDstGasConfig`, run wireAll again.

**Message stuck/not delivered**
→ Check LayerZero Scan. Verify oracle/relayer addresses.

**Can't find deployment**
→ Check `deployments/<chain>/JoeTokenOFT.json`

---

## Production Checklist

- [ ] Test on testnet first
- [ ] Use `--n true` flag for Gnosis Safe
- [ ] Verify all contracts on block explorers
- [ ] Start with small test transfers
- [ ] Monitor LayerZero Scan for first 24h
- [ ] Document addresses in team wiki

---

For detailed explanations, see [README.md](./README.md)

For step-by-step checklist, see [NEW_CHAIN_CHECKLIST.md](./NEW_CHAIN_CHECKLIST.md)


# LayerZero V1 OFT Deployment Guide

This repository contains the deployment setup for JOE token as an Omnichain Fungible Token (OFT) using LayerZero V1.2.

## Documentation

- **[README.md](./README.md)** (this file) - Comprehensive deployment guide
- **[QUICKSTART.md](./QUICKSTART.md)** - Fast-track guide for experienced developers
- **[NEW_CHAIN_CHECKLIST.md](./NEW_CHAIN_CHECKLIST.md)** - Step-by-step checklist for adding a new chain
- **[CHAIN_CONFIGS.md](./CHAIN_CONFIGS.md)** - Copy-paste configurations for popular chains
- **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** - Common issues and solutions

## Architecture

The deployment uses two contract types:

- **ProxyOFT** (Avalanche): Wraps the native JOE token and locks/unlocks on transfers
- **OFT** (Other chains): Mints/burns wrapped JOE tokens on destination chains

Current deployments: **Avalanche** (ProxyOFT), **BSC**, **Arbitrum**, **Ethereum** (OFT)

## Adding a New EVM Chain

Follow these steps to deploy JOE token to a new EVM chain:

### Step 1: Update Configuration Files

#### 1.1 Add LayerZero Endpoint (`constants/layerzeroEndpoints.json`)

Find the official LayerZero V1 endpoint for your chain at: https://docs.layerzero.network/v1/deployments/deployed-contracts

```json
{
  "ethereum": "0x66A71Dcef29A0fFBDBE3c6a460a3B5BC225Cd675",
  "bsc": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "your-new-chain": "0x..." // Add your chain's endpoint here
}
```

**Important:** LayerZero endpoints are fixed addresses. Use the official endpoint for your chain - do NOT deploy your own.

#### 1.2 Configure Wire-Up Settings (`constants/wireUpConfig.json`)

Add configuration for your new chain:

```json
{
  "your-new-chain": {
    "setDefault": true,
    "defaultFeeBp": 0,
    "useCustomAdapterParams": true,
    "oracleAddress": "0x...",    // LayerZero oracle for your chain
    "relayerAddress": "0x...",    // LayerZero relayer for your chain
    "sendVersion": 0,
    "receiveVersion": 0,
    "inBoundProofType": 1,
    "outBoundProofType": 1,
    "inBoundBlockConfirmations": 15,   // Adjust based on chain's finality
    "outBoundBlockConfirmations": 15,
    "remoteNetworkConfigs": {
      "avalanche": {
        "feeBpConfig": {
          "feeBp": 0,
          "enabled": true
        },
        "minDstGasConfig": [100000, 160000]
      },
      "bsc": {
        "feeBpConfig": {
          "feeBp": 0,
          "enabled": true
        },
        "minDstGasConfig": [100000, 160000]
      },
      "arbitrum": {
        "feeBpConfig": {
          "feeBp": 0,
          "enabled": true
        },
        "minDstGasConfig": [2000000, 3200000]  // L2s typically need more gas
      }
      // Add other existing chains
    }
  }
}
```

**Also update existing chains** to include your new chain in their `remoteNetworkConfigs`:

```json
{
  "avalanche": {
    // ... existing config ...
    "remoteNetworkConfigs": {
      // ... existing chains ...
      "your-new-chain": {
        "feeBpConfig": {
          "feeBp": 0,
          "enabled": true
        },
        "minDstGasConfig": [100000, 160000]
      }
    }
  }
}
```

**Configuration Notes:**
- `oracleAddress` & `relayerAddress`: Find these on LayerZero docs for your chain
- `inBoundBlockConfirmations`: Higher = more secure but slower (12-20 typical)
- `minDstGasConfig`: `[packetType0Gas, packetType1Gas]` - start conservative (100k-200k)
- `feeBp`: Basis points for transfer fees (0 = no fees, 10 = 0.1%)

### Step 2: Update Hardhat Configuration

Add your chain to `hardhat.config.ts`:

```typescript
networks: {
  // ... existing networks ...
  'your-new-chain': {
    url: "https://rpc.your-chain.com",
    chainId: 12345,  // Your chain's ID
    accounts: accounts(),
  }
}
```

You can also set chain-specific mnemonics via environment variables:
```bash
MNEMONIC_YOUR_NEW_CHAIN="your twelve word seed phrase here"
```

### Step 3: Deploy the OFT Contract

Deploy the JoeTokenOFT contract to your new chain:

```bash
npx hardhat deploy --network your-new-chain --tags JoeTokenOFT
```

This will:
- Deploy `JoeTokenOFT` with the LayerZero endpoint
- Save deployment artifacts to `deployments/your-new-chain/`
- Create a new ERC20 token that can mint/burn based on LayerZero messages

**Verify the deployment:**
```bash
npx hardhat --network your-new-chain etherscan-verify
```

### Step 4: Wire Up Cross-Chain Connections

Configure trusted paths between your new chain and all existing chains:

```bash
npx hardhat wireAll \
  --e mainnet \
  --s avalanche,bsc,arbitrum,ethereum,your-new-chain \
  --d avalanche,bsc,arbitrum,ethereum,your-new-chain
```

**What this does:**
- Sets trusted remote addresses for bidirectional communication
- Configures gas limits for cross-chain messages
- Sets up oracle and relayer configurations
- Enables fee settings

**For production (using Gnosis Safe multisig):**
```bash
npx hardhat wireAll \
  --e mainnet \
  --s avalanche,bsc,arbitrum,ethereum,your-new-chain \
  --d avalanche,bsc,arbitrum,ethereum,your-new-chain \
  --n true
```

The script will:
1. Compute the diff of required changes
2. Generate `transactions.csv` with all needed transactions
3. Prompt for confirmation
4. Either execute directly OR submit to Gnosis Safe

### Step 5: Test Cross-Chain Transfers

Test sending tokens from your new chain:

```bash
# Send from your-new-chain to Avalanche
npx hardhat --network your-new-chain oftSend \
  --qty 1000000000000000000 \
  --target-network avalanche \
  --local-contract JoeTokenOFT \
  --remote-contract JoeTokenProxyOFT
```

Test receiving tokens on your chain:

```bash
# Send from Avalanche to your-new-chain
npx hardhat --network avalanche oftSend \
  --qty 1000000000000000000 \
  --target-network your-new-chain \
  --local-contract JoeTokenProxyOFT \
  --remote-contract JoeTokenOFT
```

**Monitor the transfer:**
- Check LayerZero Scan: https://layerzeroscan.com/
- Verify balances on both chains
- Ensure no tokens are lost in transfer

## Testing on Testnets

**Always test on testnets first!** Supported testnets:
- Fuji (Avalanche testnet)
- BSC Testnet
- Arbitrum Goerli

```bash
# Deploy to testnet
npx hardhat deploy --network fuji --tags JoeTokenProxyOFT
npx hardhat deploy --network bsc-testnet --tags JoeTokenOFT

# Wire up testnets
npx hardhat wireAll --e testnet --s fuji,bsc-testnet --d fuji,bsc-testnet
```

## Installation & Setup

```bash
# Install dependencies
yarn install

# Create .env file
cp env.example .env

# Add your mnemonic
MNEMONIC="your twelve word seed phrase here"

# Or use network-specific mnemonics
MNEMONIC_ETHEREUM="..."
MNEMONIC_BSC="..."
MNEMONIC_YOUR_NEW_CHAIN="..."
```

## Common Issues & Troubleshooting

### Gas Estimation Failures

If cross-chain sends fail with "out of gas":
- Increase `minDstGasConfig` in `wireUpConfig.json`
- L2 chains typically need 2-3x more gas than L1s
- Re-run `wireAll` to update gas settings

### Trusted Remote Not Set

Error: "LzApp: invalid endpoint caller"
- Run `wireAll` task to set trusted remotes
- Ensure both directions are configured (A→B and B→A)

### Oracle/Relayer Issues

If messages aren't being delivered:
- Verify oracle and relayer addresses from LayerZero docs
- Check that addresses are correct for your chain
- Ensure LayerZero supports your chain officially

### Fee Configuration

To enable transfer fees:
```json
"remoteNetworkConfigs": {
  "some-chain": {
    "feeBpConfig": {
      "feeBp": 10,      // 0.1% fee
      "enabled": true
    }
  }
}
```

Then run `wireAll` to update fee settings.

## Advanced Configuration

### Custom Adapter Parameters

The OFT supports custom adapter params for advanced use cases:
- Airdrop to multiple addresses
- Increased gas limits per transaction
- ZRO token payment (instead of native gas)

Example in `oftSend.js`:
```javascript
let adapterParams = ethers.utils.solidityPack(
  ["uint16", "uint256"], 
  [1, 200000]  // version 1, 200k gas
)
```

### Proof Library Settings

LayerZero V1 uses configurable proof libraries:
- `inBoundProofType: 1` = MPT (Merkle Patricia Trie) - standard
- `outBoundProofType: 1` = MPT - standard

Only change if you understand LayerZero's security model.

### Block Confirmations

Adjust based on chain characteristics:
- **Fast finality chains** (Avalanche, BSC): 12-15 blocks
- **Slower chains** (Ethereum): 15-20 blocks
- **Probabilistic finality** (Polygon): 100+ blocks recommended

## Security Considerations

1. **Test everything on testnets first**
2. **Use Gnosis Safe multisig** for production wire-ups (`--n true`)
3. **Verify all contracts** on block explorers
4. **Monitor LayerZero Scan** for message deliveries
5. **Start with low transfer amounts** to test
6. **Keep emergency pause functionality** if needed
7. **Review gas settings** - too low = failed txs, too high = wasted gas

## Resources

- **LayerZero V1 Docs**: https://layerzero.gitbook.io/docs/
- **Chain IDs & Endpoints**: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids
- **LayerZero Scan**: https://layerzeroscan.com/
- **OFT Standard**: https://layerzero.gitbook.io/docs/evm-guides/layerzero-omnichain-contracts/oft

## Quick Reference

### Deploy Commands
```bash
# Mainnet OFT
npx hardhat deploy --network <chain> --tags JoeTokenOFT

# Testnet ProxyOFT (Avalanche/Fuji only)
npx hardhat deploy --network fuji --tags JoeTokenProxyOFT
```

### Wire Commands
```bash
# Mainnet
npx hardhat wireAll --e mainnet --s <chains> --d <chains>

# Testnet
npx hardhat wireAll --e testnet --s <chains> --d <chains>

# With Gnosis Safe
npx hardhat wireAll --e mainnet --s <chains> --d <chains> --n true
```

### Send Commands
```bash
npx hardhat --network <source-chain> oftSend \
  --qty <amount-in-wei> \
  --target-network <dest-chain> \
  --local-contract JoeTokenOFT \
  --remote-contract JoeTokenProxyOFT
```

## Migration to LayerZero V2

**Note:** LayerZero V1 is being phased out. For new deployments, consider using LayerZero V2 (OApp/OFT V2) which offers:
- Improved security model
- Better gas efficiency
- Enhanced configurability
- Simplified deployment process

This repo uses V1.2 for compatibility with existing LFJ deployments.


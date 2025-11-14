# LayerZero OFT Troubleshooting Guide

Common issues and solutions when deploying and operating LayerZero OFT contracts.

## Table of Contents

- [Deployment Issues](#deployment-issues)
- [Wire-Up Issues](#wire-up-issues)
- [Transfer Issues](#transfer-issues)
- [Gas Issues](#gas-issues)
- [Configuration Issues](#configuration-issues)
- [Network Issues](#network-issues)

---

## Deployment Issues

### Error: "Cannot find LayerZero endpoint"

**Symptom:**
```
Error: contract not found at address 0x...
```

**Cause:** Invalid or missing LayerZero endpoint address in `constants/layerzeroEndpoints.json`

**Solution:**
1. Verify the endpoint address from LayerZero docs: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids
2. Ensure your chain is supported by LayerZero V1
3. Check you're using the correct network name (matches `hardhat.config.ts`)

```json
// Correct
"polygon": "0x3c2269811836af69497E5F486A85D7316753cf62"

// Wrong (this is the EVM endpoint, not LayerZero)
"polygon": "0x0000000000000000000000000000000000000000"
```

---

### Error: "Deployer has insufficient funds"

**Symptom:**
```
Error: insufficient funds for gas * price + value
```

**Cause:** Deployment wallet doesn't have enough native tokens

**Solution:**
1. Check deployer balance: `npx hardhat --network <chain> accounts`
2. Send 0.1-0.5 native tokens to deployer address
3. For testnets, use faucets:
   - Fuji: https://faucet.avax.network/
   - BSC Testnet: https://testnet.binance.org/faucet-smart
   - Mumbai: https://faucet.polygon.technology/

---

### Error: "Deployment script not found"

**Symptom:**
```
Error: No deployment script found for tag: JoeTokenOFT
```

**Cause:** Using wrong deployment tag or network restriction

**Solution:**
1. For non-Avalanche chains, use: `--tags JoeTokenOFT`
2. For Avalanche/Fuji only, use: `--tags JoeTokenProxyOFT`
3. Check `deploy/JoeTokenProxyOFT.js` - it restricts to certain networks

---

## Wire-Up Issues

### Error: "LzApp: invalid endpoint caller"

**Symptom:**
```
Error: LzApp: invalid endpoint caller
```

**Cause:** Trusted remote address not set or set incorrectly

**Solution:**
1. Run wireAll to set trusted remotes:
```bash
npx hardhat wireAll --e mainnet --s <all-chains> --d <all-chains>
```

2. Verify trusted remote is set correctly:
```javascript
// Check current value
await contract.trustedRemoteLookup(REMOTE_CHAIN_ID)
// Should return: 0x{remoteAddress}{localAddress}
```

3. Ensure wire-up completed without errors - check all transaction receipts

---

### Error: "Only owner can call this function"

**Symptom:**
```
Error: Ownable: caller is not the owner
```

**Cause:** Deployer wallet is not the owner of the contract

**Solution:**
1. Verify you're using the correct wallet (the one that deployed the contract)
2. Check contract owner: 
```bash
npx hardhat verify-owner --network <chain> --contract JoeTokenOFT
```
3. If ownership was transferred, use the new owner wallet or have them run wireAll

---

### Error: "Transaction reverted without reason"

**Symptom:**
```
Transaction reverted without a reason string
```

**Cause:** Multiple possible causes - usually gas or state issues

**Solution:**
1. Increase gas limit in hardhat config:
```typescript
{
  gas: 8000000,
  gasPrice: 'auto'
}
```

2. Try executing transactions one at a time (remove batch processing)
3. Check if contract is already wired up:
```bash
# Review the diff first
npx hardhat wireAll --e mainnet --s <chains> --d <chains>
# Check transactions.csv - if "needChange" is all false, already configured
```

---

## Transfer Issues

### Error: "OFT: insufficient allowance"

**Symptom:**
```
Error: OFT: insufficient allowance
```

**Cause:** For ProxyOFT (Avalanche), need to approve token spending

**Solution (Avalanche/Fuji only):**
```javascript
// Approve ProxyOFT to spend your JOE tokens
const joeToken = await ethers.getContractAt("ERC20", JOE_TOKEN_ADDRESS)
await joeToken.approve(PROXY_OFT_ADDRESS, amount)

// Then send
await proxyOFT.sendFrom(...)
```

**Note:** This is automatic in the `oftSend` task for Avalanche, but needed for manual sends.

---

### Error: "LayerZero: dstGasForCall too low"

**Symptom:**
```
Error: LayerZero: dstGasForCall too low
```

**Cause:** `minDstGasConfig` is set too high in wireUpConfig.json

**Solution:**
1. Check your adapter params gas setting:
```javascript
// Current
let adapterParams = ethers.utils.solidityPack(
  ["uint16", "uint256"], 
  [1, 200000]  // 200k gas
)

// Must be >= minDstGasConfig from wireUpConfig.json
```

2. Either:
   - **Option A:** Increase gas in adapter params (recommended)
   ```javascript
   let adapterParams = ethers.utils.solidityPack(
     ["uint16", "uint256"], 
     [1, 500000]  // Increase to 500k
   )
   ```
   
   - **Option B:** Decrease minDstGasConfig (not recommended for production)
   ```json
   "minDstGasConfig": [100000, 160000]  // Lower the minimums
   ```

---

### Message Sent But Not Received

**Symptom:**
- Transaction succeeds on source chain
- No corresponding transaction on destination chain
- LayerZero Scan shows message as "pending" or "failed"

**Cause:** Oracle/Relayer issue, gas issue, or configuration issue

**Solution:**

1. **Check LayerZero Scan:**
   - Go to https://layerzeroscan.com/
   - Search for your transaction hash
   - Check message status and error details

2. **Verify Oracle/Relayer addresses:**
```bash
# Check current config
npx hardhat console --network <chain>
> const contract = await ethers.getContract("JoeTokenOFT")
> const config = await contract.getConfig(2, REMOTE_CHAIN_ID, ethers.constants.AddressZero, 6)
> console.log(ethers.utils.defaultAbiCoder.decode(["address"], config))
```

3. **Check if relayer delivered:**
   - If message shows "delivered" but no tokens received, might be gas issue on destination
   - Increase `minDstGasConfig` and retry with new message

4. **Manual retry (advanced):**
   - Some LayerZero versions support manual message retry
   - Check LayerZero Scan for retry options
   - Contact LayerZero support if message is genuinely stuck

---

## Gas Issues

### Transfers Failing with "Out of Gas"

**Symptom:**
- Transfer transaction succeeds
- Destination chain transaction fails with "out of gas"
- Tokens appear stuck (burned/locked on source, not minted/unlocked on destination)

**Cause:** `minDstGasConfig` too low for the actual execution cost

**Solution:**

1. **Identify the required gas:**
   - Check failed transaction on destination chain
   - Note the gas used (even though it failed)
   - Add 50% safety margin

2. **Update wireUpConfig.json:**
```json
"remoteNetworkConfigs": {
  "destination-chain": {
    "minDstGasConfig": [
      300000,   // Increase from 100k
      480000    // Increase from 160k
    ]
  }
}
```

3. **Re-run wireAll:**
```bash
npx hardhat wireAll --e mainnet --s <source-chain> --d <destination-chain>
```

4. **Test with new message:**
```bash
npx hardhat --network source-chain oftSend --qty 1000000000000000000 ...
```

**L2 Specific:**
- Arbitrum: Start with 2M-3M
- Optimism: Start with 2M-3M
- zkSync/Scroll: Start with 3M-5M
- Base: Start with 2M-3M

---

### Gas Price Too High / Transaction Too Expensive

**Symptom:**
- Estimated fee is extremely high
- Transaction costs more than expected

**Cause:** Network congestion or misconfigured adapter params

**Solution:**

1. **Wait for lower gas prices:**
   - Check gas prices: https://etherscan.io/gastracker (for Ethereum)
   - Deploy during off-peak hours

2. **Optimize adapter params:**
```javascript
// Don't over-provision gas
let adapterParams = ethers.utils.solidityPack(
  ["uint16", "uint256"], 
  [1, 200000]  // Use minimum needed, not maximum
)
```

3. **Use gas estimation:**
```javascript
const fees = await oftContract.estimateSendFee(
  remoteChainId,
  toAddressBytes32,
  qty,
  false,
  adapterParams
)
console.log(`Estimated fee: ${ethers.utils.formatEther(fees[0])} ETH`)
```

---

## Configuration Issues

### Wrong LayerZero Chain ID

**Symptom:**
- Transfers fail with "invalid chainId" or similar
- Messages not routing correctly

**Cause:** Using EVM chain ID instead of LayerZero chain ID

**Solution:**

LayerZero uses **different chain IDs** than EVM:

```javascript
// WRONG - using EVM chain ID
const chainId = 137  // Polygon EVM chain ID

// CORRECT - using LayerZero chain ID
const chainId = 109  // Polygon LayerZero chain ID

// Use the SDK
import { CHAIN_ID } from '@layerzerolabs/lz-sdk'
const chainId = CHAIN_ID.polygon  // Automatically correct
```

**Reference:**
- Ethereum: EVM 1, LayerZero 101
- BSC: EVM 56, LayerZero 102
- Avalanche: EVM 43114, LayerZero 106
- Polygon: EVM 137, LayerZero 109
- Arbitrum: EVM 42161, LayerZero 110

Full list: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids

---

### Fee Configuration Not Working

**Symptom:**
- Set `feeBp` but fees not being collected
- OR fees being collected when `feeBp` is 0

**Cause:** Mismatch between default fee and per-chain fee settings

**Solution:**

Understand the two fee settings:

1. **Default Fee** (applies to all chains unless overridden):
```json
"setDefault": true,
"defaultFeeBp": 10  // 0.1% fee on all transfers
```

2. **Per-Chain Fee** (overrides default):
```json
"setDefault": false,  // Must be false to use per-chain fees
"remoteNetworkConfigs": {
  "avalanche": {
    "feeBpConfig": {
      "feeBp": 20,      // 0.2% fee to Avalanche
      "enabled": true
    }
  }
}
```

**Common mistake:**
```json
// This WON'T work - setDefault overrides remoteNetworkConfigs
"setDefault": true,
"defaultFeeBp": 0,
"remoteNetworkConfigs": {
  "avalanche": {
    "feeBpConfig": {
      "feeBp": 10,  // This is IGNORED because setDefault is true
      "enabled": true
    }
  }
}
```

---

## Network Issues

### RPC Connection Failures

**Symptom:**
```
Error: could not detect network
Error: connection refused
```

**Cause:** RPC endpoint down or rate-limited

**Solution:**

1. **Use alternative RPC:**
```typescript
// In hardhat.config.ts
polygon: {
  url: process.env.POLYGON_RPC || "https://polygon-rpc.com",  // Fallback
  chainId: 137,
  accounts: accounts(),
}
```

2. **Get dedicated RPC from providers:**
   - Alchemy: https://www.alchemy.com/
   - Infura: https://infura.io/
   - QuickNode: https://www.quicknode.com/
   - Ankr: https://www.ankr.com/

3. **Set in .env:**
```bash
POLYGON_RPC="https://polygon-mainnet.g.alchemy.com/v2/YOUR-KEY"
```

---

### Nonce Issues

**Symptom:**
```
Error: nonce too low
Error: replacement transaction underpriced
```

**Cause:** Transaction nonce got out of sync

**Solution:**

1. **Reset nonce manually:**
```bash
# In hardhat console
npx hardhat console --network <chain>
> const [signer] = await ethers.getSigners()
> await signer.sendTransaction({to: signer.address, value: 0, nonce: X})
```

2. **Clear pending transactions:**
   - In MetaMask: Settings → Advanced → Reset Account
   - Or wait for pending txs to confirm/fail

3. **Use transaction manager:**
```javascript
const tx = await contract.someFunction({
  nonce: await signer.getTransactionCount('pending')
})
```

---

## Emergency Procedures

### Pausing Transfers

If you need to pause all transfers:

```bash
# If pausable feature is enabled
npx hardhat console --network <chain>
> const contract = await ethers.getContract("JoeTokenOFT")
> await contract.setPause(true)
```

**Note:** The current contracts don't have pausable enabled. To add it, would need to upgrade contracts.

---

### Recovering Stuck Funds

If tokens are stuck (burned/locked but not minted/unlocked):

1. **Check LayerZero Scan first:** https://layerzeroscan.com/
   - Message might still be in transit
   - May just need more time or manual retry

2. **Contact LayerZero support:**
   - Discord: https://discord.gg/layerzero
   - Provide transaction hash and details

3. **Manual intervention (last resort):**
   - If message truly failed and can't be retried
   - May need owner to manually mint on destination (security risk)
   - Only do this with multi-sig approval and clear audit trail

---

## Getting Help

### Self-Diagnosis Checklist

Before asking for help:

- [ ] Check LayerZero Scan for message status
- [ ] Verify all configuration files are correct
- [ ] Confirm gas settings are adequate
- [ ] Test on testnet first
- [ ] Check transaction receipts for specific errors
- [ ] Verify contract ownership
- [ ] Confirm RPC endpoints are working

### Resources

- **LayerZero Docs:** https://layerzero.gitbook.io/docs/
- **LayerZero Scan:** https://layerzeroscan.com/
- **LayerZero Discord:** https://discord.gg/layerzero
- **GitHub Issues:** https://github.com/LayerZero-Labs/LayerZero

### Reporting Issues

When asking for help, include:

1. **Transaction hash** on source chain
2. **Network names** (source and destination)
3. **Error message** (full stack trace)
4. **Contract addresses** (source and destination OFT)
5. **LayerZero Scan link** (if message was sent)
6. **Configuration** (relevant parts of wireUpConfig.json)

---

## Prevention Best Practices

1. **Always test on testnets first**
2. **Start with small amounts** when testing mainnet
3. **Monitor LayerZero Scan** for first 24h after deployment
4. **Use conservative gas settings** (can always increase)
5. **Keep configuration in version control**
6. **Document all changes** and deployments
7. **Use multi-sig for production** wire-ups
8. **Have emergency procedures** documented and tested


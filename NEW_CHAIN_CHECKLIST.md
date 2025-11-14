# New Chain Deployment Checklist

Use this checklist when adding a new EVM chain to the JOE OFT deployment.

## Pre-Deployment Research

- [ ] Confirm LayerZero V1 officially supports the target chain
- [ ] Find official LayerZero endpoint address for the chain
- [ ] Find LayerZero oracle address for the chain
- [ ] Find LayerZero relayer address for the chain
- [ ] Determine appropriate block confirmation count for finality
- [ ] Get RPC endpoint URL for the chain
- [ ] Confirm chain ID

**Resources:**
- LayerZero Endpoints: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids
- Chain List: https://chainlist.org/

## Configuration Updates

### 1. Update `constants/layerzeroEndpoints.json`
- [ ] Add chain name and endpoint address
```json
"your-chain-name": "0x..."
```

### 2. Update `constants/wireUpConfig.json`
- [ ] Add new chain configuration block
- [ ] Set oracle and relayer addresses
- [ ] Configure block confirmations (12-20 typical)
- [ ] Set minDstGasConfig for each remote chain
- [ ] Set fee configuration (typically 0 for no fees)

- [ ] Update ALL existing chains to include the new chain in their `remoteNetworkConfigs`

**Chains to update:**
- [ ] avalanche
- [ ] bsc
- [ ] arbitrum
- [ ] ethereum
- [ ] (any other existing chains)

### 3. Update `hardhat.config.ts`
- [ ] Add network configuration in `networks` object
- [ ] Verify RPC URL is correct
- [ ] Verify chain ID is correct

## Deployment Process

### 4. Deploy Contract
- [ ] Ensure `.env` file has correct mnemonic
- [ ] Ensure deployer wallet has native gas tokens
- [ ] Run deployment command:
```bash
npx hardhat deploy --network <chain-name> --tags JoeTokenOFT
```
- [ ] Verify deployment succeeded
- [ ] Save deployment address
- [ ] Check deployment artifacts created in `deployments/<chain-name>/`

### 5. Verify Contract (Optional but Recommended)
- [ ] Get block explorer API key for the chain
- [ ] Run verification:
```bash
npx hardhat --network <chain-name> etherscan-verify
```
- [ ] Confirm contract is verified on block explorer

## Cross-Chain Configuration

### 6. Wire Up Connections
- [ ] Ensure deployer wallet has gas on ALL chains (for wire-up txs)
- [ ] Generate wire-up diff:
```bash
npx hardhat wireAll --e mainnet --s <all-chains> --d <all-chains>
```
- [ ] Review generated `transactions.csv` file
- [ ] Verify all configurations look correct

- [ ] Execute wire-up (choose one):
  - [ ] Direct execution (for testing/non-critical):
  ```bash
  npx hardhat wireAll --e mainnet --s <all-chains> --d <all-chains>
  ```
  - [ ] Gnosis Safe submission (for production):
  ```bash
  npx hardhat wireAll --e mainnet --s <all-chains> --d <all-chains> --n true
  ```

- [ ] Wait for all transactions to confirm
- [ ] Verify no transactions failed

## Testing

### 7. Test Outbound Transfers (New Chain → Existing Chain)
- [ ] Get test tokens on the new chain (need to bridge some first)
- [ ] Send small amount from new chain to Avalanche:
```bash
npx hardhat --network <new-chain> oftSend \
  --qty 1000000000000000000 \
  --target-network avalanche \
  --local-contract JoeTokenOFT \
  --remote-contract JoeTokenProxyOFT
```
- [ ] Monitor on LayerZero Scan: https://layerzeroscan.com/
- [ ] Verify tokens arrived on Avalanche
- [ ] Verify tokens burned on new chain

### 8. Test Inbound Transfers (Existing Chain → New Chain)
- [ ] Send small amount from Avalanche to new chain:
```bash
npx hardhat --network avalanche oftSend \
  --qty 1000000000000000000 \
  --target-network <new-chain> \
  --local-contract JoeTokenProxyOFT \
  --remote-contract JoeTokenOFT
```
- [ ] Monitor on LayerZero Scan
- [ ] Verify tokens arrived on new chain
- [ ] Verify tokens locked on Avalanche

### 9. Test Cross-Chain Transfers (New Chain ↔ Other OFT Chain)
- [ ] Send from new chain to another OFT chain (e.g., BSC):
```bash
npx hardhat --network <new-chain> oftSend \
  --qty 1000000000000000000 \
  --target-network bsc \
  --contract JoeTokenOFT
```
- [ ] Verify tokens burned on new chain
- [ ] Verify tokens minted on BSC
- [ ] Test reverse direction (BSC → new chain)

### 10. Verify Gas Settings
- [ ] Confirm transactions don't fail with "out of gas"
- [ ] If failures occur, increase `minDstGasConfig` in wireUpConfig.json
- [ ] Re-run wireAll to update gas settings
- [ ] Test again

## Documentation & Communication

### 11. Update Documentation
- [ ] Add new chain to deployment list in README.md
- [ ] Update any internal documentation
- [ ] Note deployment addresses
- [ ] Document any chain-specific considerations

### 12. Communicate Deployment
- [ ] Notify team of new chain availability
- [ ] Share contract address
- [ ] Share block explorer link
- [ ] Provide LayerZero Scan link

## Post-Deployment Monitoring

### 13. Monitor Initial Usage
- [ ] Watch for successful transfers
- [ ] Check for any stuck messages
- [ ] Monitor gas costs vs estimates
- [ ] Watch for unusual failures

### 14. Emergency Preparedness
- [ ] Ensure emergency pause mechanisms are documented
- [ ] Confirm multisig has access if using Gnosis Safe
- [ ] Document rollback procedures if needed

---

## Common Issues & Solutions

**Gas Estimation Failures:**
- Increase `minDstGasConfig` in wireUpConfig.json
- L2s typically need 2-3x more gas than L1s

**Trusted Remote Not Set:**
- Error: "LzApp: invalid endpoint caller"
- Solution: Ensure wireAll completed successfully for both directions

**Message Not Delivered:**
- Check LayerZero Scan for message status
- Verify oracle/relayer addresses are correct
- Ensure sufficient gas was provided

**Wrong Chain ID:**
- LayerZero uses its own chain IDs, different from EVM chain IDs
- Verify using: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids

---

## Testnet Deployment (Recommended First)

Before mainnet deployment, test on testnets:

- [ ] Deploy to testnet equivalent (if available)
- [ ] Wire up with other testnets
- [ ] Perform all transfer tests
- [ ] Validate gas settings
- [ ] Fix any issues before mainnet deployment

**Available Testnets:**
- Fuji (Avalanche testnet)
- BSC Testnet
- Arbitrum Goerli
- (add others as needed)


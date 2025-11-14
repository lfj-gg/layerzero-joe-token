# Chain Configuration Reference

Ready-to-use configurations for popular EVM chains. Copy and paste into your config files.

## LayerZero V1 Endpoint Addresses

All endpoint addresses sourced from: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids

### Mainnet Endpoints (`layerzeroEndpoints.json`)

```json
{
  "ethereum": "0x66A71Dcef29A0fFBDBE3c6a460a3B5BC225Cd675",
  "bsc": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "avalanche": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "polygon": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "arbitrum": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "optimism": "0x3c2269811836af69497E5F486A85D7316753cf62",
  "fantom": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "metis": "0x9740FF91F1985D8d2B71494aE1A2f723bb3Ed9E4",
  "base": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "mantle": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "celo": "0x3A73033C0b1407574C76BdBAc67f126f6b4a9AA9",
  "moonbeam": "0x9740FF91F1985D8d2B71494aE1A2f723bb3Ed9E4",
  "moonriver": "0x7004396C99D5690da76A7C59057C5f3c53e96f43",
  "kava": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "zksync": "0x9b896c0e23220469C7AE69cb4BbAE391eAa4C8da",
  "linea": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "scroll": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7"
}
```

### Testnet Endpoints

```json
{
  "fuji": "0x93f54D755A063cE7bB9e6Ac47Eccc8e33411d706",
  "bsc-testnet": "0x6Fcb97553D41516Cb228ac03FdC8B9a0a9df04A1",
  "arbitrum-goerli": "0x6aB5Ae6822647046626e83ee6dB8187151E1d5ab",
  "mumbai": "0xf69186dfBa60DdB133E91E9A4B5673624293d8F8",
  "optimism-goerli": "0xae92d5aD7583AD66E49A0c67BAd18F6ba52dDDc1",
  "fantom-testnet": "0x7dcAD72640F835B0FA36EFD3D6d3ec902C7E5acf",
  "base-goerli": "0x6aB5Ae6822647046626e83ee6dB8187151E1d5ab"
}
```

## Wire-Up Configurations

### Popular L1 Chains

#### Polygon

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
    },
    "bsc": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    },
    "arbitrum": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [2000000, 3200000]
    },
    "ethereum": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    }
  }
}
```

**Note:** Polygon needs 100+ block confirmations due to frequent reorgs.

#### Fantom

```json
"fantom": {
  "setDefault": true,
  "defaultFeeBp": 0,
  "useCustomAdapterParams": true,
  "oracleAddress": "0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539",
  "relayerAddress": "0xb6319cC6c8c27A8F5dAF0dD3DF91EA35C4720dd7",
  "sendVersion": 0,
  "receiveVersion": 0,
  "inBoundProofType": 1,
  "outBoundProofType": 1,
  "inBoundBlockConfirmations": 15,
  "outBoundBlockConfirmations": 15,
  "remoteNetworkConfigs": {
    "avalanche": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    }
  }
}
```

### L2 Chains

#### Optimism

```json
"optimism": {
  "setDefault": true,
  "defaultFeeBp": 0,
  "useCustomAdapterParams": true,
  "oracleAddress": "0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539",
  "relayerAddress": "0x902F09715B6303d4173037652FA7377e5b98089E",
  "sendVersion": 0,
  "receiveVersion": 0,
  "inBoundProofType": 1,
  "outBoundProofType": 1,
  "inBoundBlockConfirmations": 20,
  "outBoundBlockConfirmations": 20,
  "remoteNetworkConfigs": {
    "avalanche": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    },
    "arbitrum": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [2000000, 3200000]
    },
    "ethereum": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    }
  }
}
```

**Note:** L2s generally need higher gas limits. Start with 2M-3M for `minDstGasConfig`.

#### Base

```json
"base": {
  "setDefault": true,
  "defaultFeeBp": 0,
  "useCustomAdapterParams": true,
  "oracleAddress": "0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539",
  "relayerAddress": "0xA658742d33ebd2ce2F0bdFf73515Aa797Fd161D9",
  "sendVersion": 0,
  "receiveVersion": 0,
  "inBoundProofType": 1,
  "outBoundProofType": 1,
  "inBoundBlockConfirmations": 15,
  "outBoundBlockConfirmations": 15,
  "remoteNetworkConfigs": {
    "avalanche": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    },
    "optimism": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [2000000, 3200000]
    }
  }
}
```

#### Mantle

```json
"mantle": {
  "setDefault": true,
  "defaultFeeBp": 0,
  "useCustomAdapterParams": true,
  "oracleAddress": "0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539",
  "relayerAddress": "0x902F09715B6303d4173037652FA7377e5b98089E",
  "sendVersion": 0,
  "receiveVersion": 0,
  "inBoundProofType": 1,
  "outBoundProofType": 1,
  "inBoundBlockConfirmations": 20,
  "outBoundBlockConfirmations": 20,
  "remoteNetworkConfigs": {
    "avalanche": {
      "feeBpConfig": {"feeBp": 0, "enabled": true},
      "minDstGasConfig": [100000, 160000]
    }
  }
}
```

## Hardhat Network Configurations

### Mainnet Networks

```typescript
networks: {
  ethereum: {
    url: "https://mainnet.infura.io/v3/YOUR_KEY",
    chainId: 1,
    accounts: accounts(),
  },
  bsc: {
    url: "https://bsc-dataseed1.binance.org",
    chainId: 56,
    accounts: accounts(),
  },
  avalanche: {
    url: "https://api.avax.network/ext/bc/C/rpc",
    chainId: 43114,
    accounts: accounts(),
  },
  polygon: {
    url: "https://polygon-rpc.com",
    chainId: 137,
    accounts: accounts(),
  },
  arbitrum: {
    url: "https://arb1.arbitrum.io/rpc",
    chainId: 42161,
    accounts: accounts(),
  },
  optimism: {
    url: "https://mainnet.optimism.io",
    chainId: 10,
    accounts: accounts(),
  },
  fantom: {
    url: "https://rpc.ftm.tools",
    chainId: 250,
    accounts: accounts(),
  },
  base: {
    url: "https://mainnet.base.org",
    chainId: 8453,
    accounts: accounts(),
  },
  mantle: {
    url: "https://rpc.mantle.xyz",
    chainId: 5000,
    accounts: accounts(),
  },
  linea: {
    url: "https://rpc.linea.build",
    chainId: 59144,
    accounts: accounts(),
  },
  scroll: {
    url: "https://rpc.scroll.io",
    chainId: 534352,
    accounts: accounts(),
  },
  zksync: {
    url: "https://mainnet.era.zksync.io",
    chainId: 324,
    accounts: accounts(),
  }
}
```

### Testnet Networks

```typescript
networks: {
  fuji: {
    url: "https://api.avax-test.network/ext/bc/C/rpc",
    chainId: 43113,
    accounts: accounts(),
  },
  'bsc-testnet': {
    url: "https://data-seed-prebsc-1-s1.binance.org:8545",
    chainId: 97,
    accounts: accounts(),
  },
  mumbai: {
    url: "https://rpc-mumbai.maticvigil.com",
    chainId: 80001,
    accounts: accounts(),
  },
  'arbitrum-goerli': {
    url: "https://goerli-rollup.arbitrum.io/rpc",
    chainId: 421613,
    accounts: accounts(),
  },
  'optimism-goerli': {
    url: "https://goerli.optimism.io",
    chainId: 420,
    accounts: accounts(),
  },
  'base-goerli': {
    url: "https://goerli.base.org",
    chainId: 84531,
    accounts: accounts(),
  }
}
```

## Gas Settings Recommendations

### Standard Settings (Most L1s)

```json
"minDstGasConfig": [100000, 160000]
"inBoundBlockConfirmations": 12-20
"outBoundBlockConfirmations": 12-20
```

### L2 Optimized (Arbitrum, Optimism, Base, etc.)

```json
"minDstGasConfig": [2000000, 3200000]
"inBoundBlockConfirmations": 15-20
"outBoundBlockConfirmations": 15-20
```

### Polygon Specific (High Reorg Risk)

```json
"minDstGasConfig": [100000, 160000]
"inBoundBlockConfirmations": 100
"outBoundBlockConfirmations": 100
```

### ZK Rollups (zkSync, Scroll, Linea)

```json
"minDstGasConfig": [3000000, 4800000]
"inBoundBlockConfirmations": 10-15
"outBoundBlockConfirmations": 10-15
```

## Finding Chain-Specific Values

### Oracle & Relayer Addresses

LayerZero uses standard oracle/relayer addresses across most chains:

**Default Oracle:** `0x150A58e9E6BF69ccEb1DBA5ae97C166DC8792539`  
**Default Relayer:** Varies by chain, check LayerZero docs

Find official addresses at: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids

### Block Confirmations

Choose based on chain characteristics:

| Chain Type | Confirmations | Reasoning |
|------------|---------------|-----------|
| Fast finality (Avalanche, BSC) | 12-15 | Sub-second finality |
| Standard (Ethereum) | 15-20 | ~3 min finality |
| Reorg prone (Polygon) | 100+ | Frequent reorgs |
| L2s (Arbitrum, Optimism) | 15-20 | Batch submissions |
| ZK Rollups | 10-15 | Math-based finality |

### Gas Limits

Start conservative and adjust based on actual usage:

| Transfer Type | Recommended Gas |
|--------------|-----------------|
| L1 → L1 | 100k - 200k |
| L1 → L2 | 2M - 3M |
| L2 → L2 | 2M - 3M |
| ZK Rollup | 3M - 5M |

**Pro tip:** Monitor failed transactions and increase by 50% if you see "out of gas" errors.

## LayerZero Chain IDs

**Important:** LayerZero uses its own chain ID mapping, different from EVM chain IDs!

| Chain | EVM Chain ID | LayerZero Chain ID |
|-------|--------------|-------------------|
| Ethereum | 1 | 101 |
| BSC | 56 | 102 |
| Avalanche | 43114 | 106 |
| Polygon | 137 | 109 |
| Arbitrum | 42161 | 110 |
| Optimism | 10 | 111 |
| Fantom | 250 | 112 |
| Base | 8453 | 184 |
| Mantle | 5000 | 181 |

Full list: https://layerzero.gitbook.io/docs/technical-reference/mainnet/supported-chain-ids

## Notes

- All configurations above are **examples** - always verify against official LayerZero documentation
- Oracle and relayer addresses may change - check docs before deployment
- Test on testnets before mainnet deployment
- Start with conservative gas limits and increase if needed
- Monitor LayerZero Scan after deployment for any issues


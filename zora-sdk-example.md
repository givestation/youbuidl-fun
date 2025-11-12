# Zora + Base: Quick example (deploy a project token)

This file shows a minimal developer-focused example for deploying a simple project token using the on-chain tooling referenced in this repo (viem + Zora integration). It's intended as a starting point — adapt the parameters and security practices for production.

Prerequisites

- Node.js installed
- Environment variables set in `.env`: `RPC_URL` (Base RPC), `PRIVATE_KEY` (deployer key)
- `npm install viem @noble/hashes` (or your preferred provider library)

Example (TypeScript, minimal)

```ts
import { createPublicClient, http, createWalletClient, custom } from 'viem'
import { mainnet } from 'viem/chains'
import { privateKeyToAccount } from 'viem/accounts'
// Replace with the Zora factory ABI & address used in this project
const ZORA_FACTORY_ADDRESS = '0x777777751622c0d3258f214F9DF38E35BF45baF3'
const ZORA_FACTORY_ABI = [
  // minimal ABI entry for the factory method you use, e.g. deployCreatorCoin
  { "inputs": [ { "internalType": "address", "name": "owner", "type": "address" }, { "internalType": "string", "name": "name", "type": "string" }, { "internalType": "string", "name": "symbol", "type": "string" } ], "name": "deployCreatorCoin", "outputs": [ { "internalType": "address", "name": "", "type": "address" } ], "stateMutability": "nonpayable", "type": "function" }
]

async function deployToken() {
  const rpc = process.env.RPC_URL || 'https://base-mainnet.example'
  const privateKey = process.env.PRIVATE_KEY!

  const publicClient = createPublicClient({ transport: http(rpc) })
  const account = privateKeyToAccount(privateKey)
  const walletClient = createWalletClient({ account, transport: http(rpc) })

  // Example call to factory (adjust name/symbol and params)
  const tx = await walletClient.writeContract({
    address: ZORA_FACTORY_ADDRESS,
    abi: ZORA_FACTORY_ABI,
    functionName: 'deployCreatorCoin',
    args: [account.address, 'MyProject', 'MPROJ'],
    gas: 1_000_000,
  })

  console.log('Tx hash:', tx)
  const receipt = await publicClient.waitForTransactionReceipt({ hash: tx })
  console.log('Deployed; receipt:', receipt)
}

deployToken().catch((err) => {
  console.error(err)
  process.exit(1)
})
```

Notes

- Replace the factory ABI and function name with the actual contract you plan to call (the `bosch000` snapshot includes examples and contract references). The above is intentionally minimal.
- Consider using a factory or upgradeable deployment pattern if you expect iterations.
- Use proper nonce management, gas estimation, and robust error handling in production scripts.

Reward hooks (Zora + trading-fee rewards)

Many projects configure the marketplace/contract hooks so a fraction of trading fees or protocol fees route to a project treasury or reward contract. In practice you:

1. Deploy token / bonding curve.
2. Configure on-chain fee receivers or call marketplace registration APIs.
3. Implement off-chain cron or on-chain logic to snapshot and distribute rewards to contributors (this repo's server contains cron examples for reward reminders and distributions).

See `bosch000/server/supabase-storage.ts` and `server/reward-reminder-cron.ts` for server-side examples that integrate DB state with reward distribution flows.

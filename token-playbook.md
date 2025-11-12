# Token Playbook — YouBuidl / Bosch project

This playbook gives developers a practical, short checklist for launching a token-native fundraising project on Base + Zora. It's designed to be actionable and complement the example in `zora-sdk-example.md`.

Contract & Token Design

- Choose token type: ERC20, ERC3475 (NFT-based), or Zora Creator Coin depending on economics.
- Decide supply model: fixed supply, mint-on-contribution, or bonding curve.
- Decide fee model: set marketplace/trading fee recipient to project treasury or reward contract.

On-chain deployment checklist

1. Prepare deploy keys and RPC: set `PRIVATE_KEY` (use a deployment-specific key) and `RPC_URL`.
2. Use the `zora-sdk-example.ts` as a template to call the factory or deploy your contract.
3. Verify the token contract on the block explorer and record addresses in repo `contracts/`.

Off-chain integration

- Backend (this repo): Implement webhooks/cron that listen for trades or transfers and record them to your DB.
- Use Drizzle (already used in this repo) for typed SQL + migrations. Keep `migrations/` up-to-date and test on a local Postgres before pushing to remote.

Reward mechanics (ideas)

- Trading-fee split: 70% to creator, 30% to contributor rewards pool.
- Snapshot rewards: periodically snapshot token holders and distribute from the reward pool based on weight and contribution metrics.
- Activity rewards: use off-chain signals (contributions, comments, PRs) combined with on-chain holdings to weight distributions.

Example distribution flow

1. On trade, marketplace emits event → backend records volume and fee.
2. Cron aggregates fees into `rewards_epoch` (e.g., weekly).
3. At epoch end, compute each contributor's score (token holdings * activity multiplier).
4. Generate distribution transactions or off-chain reward vouchers (e.g., Merkle proofs) to efficiently pay out.

Security & Ops

- Never keep high-privilege keys in the repo. Use environment secrets or a secure keystore.
- Test migrations and rollbacks locally (dockerized Postgres) before applying to hosted Supabase.
- Ensure monitoring for cron jobs and reward distribution failures.

Developer Resources

- Small example: `bosch000/docs/zora-sdk-example.md` (deploy token via Zora factory)
- Server reward hooks: see `bosch000/server/` for cron and DB integration patterns.

Next steps (suggested)

1. Add a CI job that runs migrations on a staging DB and runs basic integration tests for reward distributions.
2. Create a sample frontend flow showing how contributors buy tokens (connect wallet → swap → contribute).
3. Draft an on-chain governance or recovery plan for the treasury.

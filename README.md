# YouBuidl

YouBuidl is an open-source multi-chain web3 protocol designed to empower and reward contributors for projects and ideas uploaded and submitted by open-source developers. Created by GiveStation with a mission to foster innovation and collaboration within the decentralized ecosystem, YouBuidl facilitates the funding of projects across various blockchain networks while incentivizing active participation.

## Features

- **Multi-chain Support**: YouBuidl supports multiple blockchain networks, enabling developers to leverage different ecosystems for their projects.
- **Funding Opportunities**: Open-source developers can upload their projects and ideas to YouBuidl, opening up opportunities for funding and support from the community.
- **Quadratic Funding**: YouBuidl previously employed Quadratic Funding to allocate resources efficiently; we are now evolving the platform to support token-based fundraising models for greater sustainability and clarity.
- **Rewards for Contributors**: Contributors are rewarded for their contributions to projects hosted on YouBuidl, fostering a culture of collaboration and innovation.
- **Transparency and Decentralization**: Built on decentralized technologies, YouBuidl ensures transparency in funding processes and eliminates central points of control.

## Grants and Support

YouBuidl has received significant support from the web3 community, including:

- **RPGF 3 Grant by Optimism**: YouBuidl recently received a web3 grant called RPGF 3 by Optimism, amounting to 7,454.50 OP in tokens. This grant serves as a testament to the platform's commitment to fostering open-source development.
- **Mini Grants from Arbitrum and Optimism**: In addition to the RPGF 3 grant, YouBuidl has also received mini grants from both Arbitrum and Optimism in the past, further validating its role in supporting the decentralized ecosystem.

## Get Involved

YouBuidl thrives on community participation and welcomes developers, contributors, and enthusiasts to join the movement. Here's how you can get involved:

- **Contribute Code**: Dive into our GitHub repository and contribute to the development of YouBuidl.
- **Submit Projects**: Have a groundbreaking idea or project? Submit it to YouBuidl for funding and support.
- **Spread the Word**: Help us grow the community by spreading the word about YouBuidl on social media and among your networks.

## Submit your project
Are building anything opensource? The submit your project by visiting:

- **YouBuidl.dev**: (https://youbuidl.dev)



## Support and Contact

For inquiries, support, or collaboration opportunities, feel free to reach out to us:

- **Email**: [contact@youbuidl.com](mailto:contact@youbuidl.dev)
- **Twitter**: [@YouBuidl](https://twitter.com/Givestation)
- **Discord**: [YouBuidl Community](https://discord.gg/givestation)

Join us in shaping the future of open-source development and decentralized innovation with YouBuidl!

---

## Partnership: GiveStation, Every1.fun, and YouBuidl

YouBuidl is a product built by GiveStation and now operates as a sub-project under the Every1.fun umbrella at youbuidl.every1.fun. Briefly:

- **GiveStation** — an organization focused on tooling and infrastructure for public goods and community-driven funding. GiveStation builds products that make it easier to raise funds, reward contributors, and sustain open-source work.
- **Every1.fun** — a broader Web3 community and platform hosting creator tooling, marketplaces, and public goods categories. Every1.fun provides discoverability, user flows, and infrastructure where sub-projects like YouBuidl can run and reach a larger audience.
- **YouBuidl** — the product and protocol for funding public goods and rewarding contributors; now integrated with Every1.fun to host a dedicated "Public Goods" category.

This partnership allows YouBuidl to leverage Every1.fun's audience and infrastructure while providing specialized tooling for token-native fundraising of public goods projects.

## From Quadratic Funding → Token-native Fundraising

Historically YouBuidl used Quadratic Funding to distribute grants. We are evolving that model: Public Goods projects on Every1.fun can now raise funds by launching tokenized funding instruments (creator coins / project tokens) that give contributors direct access to project economics. This upgrade offers:

- Clear on-chain token ownership and transferability (better long-term alignment).
- Direct participation for supporters (buying/minting tokens instead of one-off donations).
- Improved discoverability and composability with DeFi tooling (markets, bonding curves, liquidity).

## How Public Goods projects can raise funds for their project token

The platform supports a simple, repeatable flow for token fundraising. High-level steps:

1. **Project onboarding** — Create a project page in the Public Goods category on Every1.fun / YouBuidl. Provide metadata, repo links, and a brief funding plan.
2. **Token design and parameters** — Choose the token model (simple ERC-20 creator coin, bonding curve, capped supply, or vesting rules). YouBuidl provides templates and recommended defaults for common patterns.
3. **Mint / Launch** — Use the on-chain deployment tooling integrated in the bosch snapshot (Zora/Base integration or configurable contract factories) to deploy the token or create a bonding curve.
4. **Fundraising flow** — Supporters purchase tokens directly (one-time buy, periodic contributions, or subscription-style purchases). Token purchases can be tied to early access, governance, or milestone rewards.
5. **Discovery & marketplace** — Projects are surfaced in the Public Goods category for discovery and can be listed in integrated marketplaces or promoted via the Every1.fun discovery features.
6. **Post-launch mechanics** — Provide vesting schedules, treasury management, and reward distribution; use tools for claiming, airdrops, and contributor rewards.

### Best practices and safeguards

- Start with a clear funding goal and communicate how token funds will be used.
- Use vesting and treasury rules to protect early contributors and avoid immediate dump risk.
- Provide on-chain metadata and documentation so others can verify token parameters.

## Where this lives in the repo

- `bosch000/` — full snapshot (client + server) that contains the implementation and developer tooling used to run and test the YouBuidl + Every1.fun integration.
- `bosch000/migrations/` — database schema and migration scripts (Drizzle Kit). Run migrations before running server tasks that query the app database.
- `bosch000/.env` — local environment variables (do not commit secrets).

## Next steps and options

- If you want to promote the `bosch-main` snapshot as primary, I can create a backup of `main` and either open a PR or force-update `main` to point at `bosch-main` (I recommended the PR route to preserve history).
- I can also add a short blurb for the YouBuidl landing page that explains the Every1.fun partnership and token-native fundraising flow.

---


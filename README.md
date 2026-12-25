Web3 Security Playbooks
Operator-grade security checklists, exploit root-cause taxonomies, and pre-mainnet triage frameworks for DeFi protocols, bridges, and exchange teams. Built from public postmortems and live on-chain incident benchmarks.
Why This Repo Exists
2026 changed the threat model for Web3 engineering and operations teams:

2026 Security Metric
Observed Figure
Operational Takeaway
Total 2026 Crypto Theft (through Dec 21)
~$8.95B to $9.59B
Record annual losses across 433+ tracked incidents; infrastructure tail risk dominates dollar volume.
Incidents >= $1M (YoY)
169 (up from 86 in 2025)
Roughly one $1M+ exploit every two days across DeFi, bridges, and custody platforms.
Infrastructure vs. Code Split
10% of incidents / 79% of losses
Supply-chain, signing-system, and operational key compromises drive the largest single drains.
Smart Contract Flaws Split
59% of incidents / 8% of losses
Code exploits more than quadrupled YoY while median exploit size fell from $640K to $125K as AI-assisted scanning lowered attacker cost.
Preventable Repeat Patterns
21 of 100 largest 2026 hacks
Over one-fifth of major 2026 exploits followed a prior warning, audit note, or identical flaw already seen on another protocol.

Sources: TRM Labs (Dec 14, 2026), Global Ledger (Dec 22, 2026), and DefiLlama Hacks (Dec 24, 2026).


December 2026 Attack Vector Taxonomy (Public Postmortems)
Recent December 2026 incidents highlight five recurring failure modes that teams should test explicitly before shipping:

Failure Class
December 2026 Public Examples
Root Mechanism
Concrete Prevention Control
Deprecated / Legacy Contract Rot
Drift v1 (Solana, legacy refund flaw); PoolTogether v2 (Ethereum, Dec 15, EIP-7702 deployer access-control failure)
Unpaused v1/v2 contracts or legacy deployer EOAs left with live entitlements or upgrade authority.
Sunset old versions formally, revoke deployer/admin roles, and test EIP-7702 delegation assumptions on legacy EOAs.
Cross-Chain Bridge & Accounting Bugs
ApeChain (Dec 2, $9.87M); Gala Games ETH bridge (Dec 18, $4.63M); TON-TAC bridge (Dec 21, $4.97M)
Unbacked minting via accounting edge cases (CREATE2/SELFDESTRUCT loops) or unauthorized bridge releases.
Enforce per-block mint/bridge rate caps, strict supply invariants, and automated circuit breakers that pause outbound relays.
Signature & External Call Validation
Bebop settlement (Dec 5, $5.30M); TokenWorks (Dec 5 & Dec 18 repeat arbitrary call)
Missing domain/nonce checks on signed payloads or unchecked arbitrary external calls.
Reject arbitrary calldata targets, enforce EIP-712 domain separation, and patch forked/sibling contracts in lockstep.
Hot-Wallet Velocity Drains
Paribu (Dec 22, $13.6M across 39 txs in 12 min)
Compromised hot-wallet signing or withdrawal pipeline with no velocity cap.
Enforce strict per-minute withdrawal limits, tiered cold-to-hot sweep delays, and automated anomaly freeze triggers.
Frontend & Supply-Chain Hijacks
GLIF website compromise (Dec 19 to Dec 20)
Malicious script injection redirecting staking/deposit transactions or harvesting burner keys.
Pin subresource integrity (SRI), lock DNS/CDN with hardware 2FA, and run continuous headless transaction-payload diffs.


Pre-Mainnet & Exchange Triage Checklist (Quick Start)
Use this baseline gate before launching a new protocol, bridge, or custodial hot-wallet upgrade:

Access Control & Key Hygiene: Zero single-EOA admin keys on mainnet; enforce multisig plus timelocks for upgrades, fee changes, and oracle swaps.
Legacy Surface Audit: Inventory every deployed v1/deprecated contract and old deployer wallet; revoke residual approvals and pause unused withdrawal/refund paths.
Invariant & Circuit-Breaker Tests: Add Foundry/Echidna invariant tests covering flash-loan reserve manipulation, share-inflation rounding (first-depositor attacks), and bridge supply parity.
Withdrawal & Bridge Rate Limits: Cap maximum value leaving any hot wallet or bridge contract within a 10-minute rolling window so an exploit cannot drain 100% of reserves before incident responders react.
Cross-Protocol Patching: Subscribe to live exploit postmortems; when a sibling fork or dependency gets hit, run a same-day diff across all live deployments.
Incident Response Readiness: Pre-stage pause multisig transactions, exchange security contacts, and stablecoin issuer freeze playbooks before launch day.


Planned Structure
playbooks/ : Incident response runbooks (hot-wallet velocity freeze, bridge circuit-breaker drills, frontend compromise containment).
checklists/ : Pre-audit scoping guides for EVM, Solana/Rust, and cross-chain messaging protocols.
benchmarks/ : Quarterly root-cause breakdowns sourced from public security trackers.
Public References
TRM Labs (Crypto Hacks Near USD 9 Billion in 2026): https://www.trmlabs.com/resources/blog/a-record-year-for-crypto-hacks-with-nearly-usd-9-billion-stolen
Global Ledger (Crypto Hacks and Regulatory Trends in 2026): https://blog.globalledger.io/research-investigations/crypto-hacks-2026
DefiLlama Hacks & Exploits Database: https://defillama.com/hacks

Disclaimer: Public security research and operational checklists for educational and defensive engineering use only. Not legal or financial advice.
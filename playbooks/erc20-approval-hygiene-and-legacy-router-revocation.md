ERC-20 Approval Hygiene and Legacy Router Revocation Playbook
Last Updated: 2026-12-26Scope: EVM multi-chain wallets, DeFi swap aggregators, bridge routers, and treasury operationsPrimary Case Study: Butter Network Legacy Router V3 exploit (December 24, 2026)


1. Why Legacy Routers Become Standing Vaults
Most DeFi users assume that once a swap completes and a wallet disconnects from a frontend, the smart contract loses access to their funds. On EVM networks, that assumption is false.

Standard ERC-20 approve(spender, amount) calls write a persistent allowance mapping on the token contract itself. Because many swap interfaces default to type(uint256).max (unlimited approval) to save gas on future trades, every wallet that routes a trade through a DEX aggregator or cross-chain router leaves behind a standing withdrawal permission. That permission survives:

Disconnecting the wallet from the dApp frontend
Months or years of zero interaction with the protocol
Protocol upgrades to a newer router version (e.g., V3 to V4)
Wallet-level contract blacklists (which only block new approvals, not existing on-chain allowances)

A November 13, 2026 Ethereum approval study by Stablecoin Insider found that 14.3% of wallet USDC approvals were unlimited, with some standing allowances remaining active for nearly four years after the original transaction.


2. Case Study: Butter Network Legacy Router V3 (Dec 24, 2026)
On December 24, 2026, attackers drained user wallets through Butter Network's legacy ButterRouterV3 contract without stealing a single seed phrase or requiring victims to sign a new transaction.

Metric
Verified Data
Source
Exploit Date
December 24, 2026 (first flagged ~10:37 UTC)
Blockaid / CoinMarketCap
Compromised Contract (EVM)
0xEE030ec6F4307411607E55aCD08e628Ae6655B86 (ButterRouterV3, Solidity 0.8.20)
Etherscan / Olympix
Affected Networks
Ethereum, BNB Chain, Arbitrum, Base, Optimism (same deterministic address) + TRON (separate address)
Blockaid / Binance Wallet
Estimated Losses
$3.17M combined ($2.8M EVM + ~$372K TRON via Blockaid); ~$3.05M across 2,507 wallets (Unchained)
Blockaid / Olympix
Root Attack Pattern
Legacy router retained active user approvals; attacker bypassed executor whitelist and selector blacklist (transfer, approve, transferFrom) by mutating call behavior after pre-execution checks passed
Olympix technical breakdown
Wallet-Layer Response
Binance Wallet blacklisted the contract and confirmed zero losses among keyless wallet users, while warning users that blacklisting does not revoke historical on-chain permissions
Binance Wallet / FinanceFeeds

Key operational lesson: Deterministic multi-chain deployment (CREATE2) amplifies legacy-router risk. Deploying ButterRouterV3 to the exact same address across Ethereum, BNB Chain, Arbitrum, Base, and Optimism meant one post-check call flaw exposed standing approvals across every chain simultaneously.


3. Approval Surface Comparison: ERC-20 vs. Permit vs. Permit2
Security teams and active operators need distinct defenses for on-chain allowances versus off-chain signed permits.

Standard
Grant Mechanism
Default Expiry
Visible on Approval Dashboards?
How to Revoke
ERC-20 approve()
On-chain transaction modifying token allowance[owner][spender]
None (persists indefinitely until spent or reset)
Yes (Revoke.cash, Etherscan, wallet managers)
Send approve(spender, 0) on each affected chain
EIP-2612 Permit
Off-chain signed message submitted on-chain by spender or relayer
Signature deadline set in signed payload
No while unsubmitted; yes only after on-chain execution
Hard to cancel pre-submission (requires nonce increment if supported); revoke allowance once on-chain
Uniswap Permit2
One-time ERC-20 approval to Permit2 contract + off-chain time-bound signatures per app
App-level permits expire automatically; underlying Permit2 approval does not
Underlying Permit2 approval is visible; unused off-chain signatures are not
Call Permit2 lockdown() for batch revocation or revoke the base token approval to Permit2

Context: Scam Sniffer's January 2026 annual report noted that Permit and Permit2 signatures accounted for 38% of large-case drainer losses in 2025, even as overall EVM drainer volume declined with better wallet warnings.


4. Multi-Chain Emergency Revocation Runbook
When a legacy router, bridge, or aggregator is flagged:

Navigate via bookmark or manual URL entry only. Never click "emergency revoke" links in X replies, Telegram DMs, or sponsored search results. Fake revoke domains (hyphenated variants, typosquats, or Vercel/Pages subdomains) spike within minutes of major exploits.
Audit read-only first. Paste the public wallet address into Revoke.cash or the chain explorer's Token Approval Checker (Etherscan, BscScan, Arbiscan, BaseScan) without connecting a wallet.
Check every network separately. Allowances are stored per token, per chain. Even if a router shares one deterministic EVM address (0xEE03...B86), revoking on Ethereum does not revoke on BNB Chain, Arbitrum, Base, or Optimism. Non-EVM chains like TRON require a separate check.
Prioritize exposure in order:
Spenders tied to an active exploit or deprecated V1/V2/V3 router
Unlimited allowances on stablecoins (USDC, USDT) and liquid blue-chips (WETH, WBTC, BNB)
Unknown or unverified spender contracts
Verify the transaction payload before signing. A revoke calls approve(spender, 0). Confirm the spender matches the compromised contract and the allowance value is 0. Median Ethereum mainnet revoke gas was roughly $0.02 in November 2026.
Confirm zeroed state and ignore "recovery" DMs. Refresh the checker after finality to verify the row is gone. Revoking stops future drains; it never recovers already-transferred funds.


5. Checklist for Protocol and Wallet Teams
Deprecate legacy routers loudly: When migrating from V3 to V4, surface an in-app banner prompting returning users to revoke old router allowances rather than quietly swapping the frontend endpoint.
Avoid unlimited approvals by default: Request exact swap amounts (or capped allowances) unless the user explicitly opts into an unlimited approval.
Use time-bounded Permit2 signatures carefully: Keep signature deadlines short (minutes, not months) and expose a clean UI path to lockdown().
Enforce post-call invariant checks, not just pre-call filters: Selector blacklists and executor whitelists fail if downstream call data can be altered after validation. Pair router logic with balance-delta and allowance invariants.
Clarify wallet blacklist limits: When blacklisting a compromised contract, explicitly inform users that blocking new approvals leaves historical on-chain permissions intact.


6. Sources
Blockaid & CoinMarketCap Academy (Dec 24, 2026): Butter Network Exploit Hits $3M, Users Told to Revoke Access
Olympix Security (Dec 25, 2026): Butter Network Hack (Dec 2026): How $3.17M Was Lost
FinanceFeeds (Dec 24, 2026): Butter Network Exploit: ~$3.2M Drained via Old Approvals
Stablecoin Insider (Nov 13, 2026): How to Check and Revoke USDC and USDT Token Approvals
Vault Capital (Nov 27, 2026): Token Approvals: What They Are, How to Check and Revoke Them
Revoke.cash (Jun 25, 2026): How to Verify You're on the Real Revoke.cash
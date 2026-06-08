# Signal Verifier

A GenLayer Intelligent Contract that verifies crypto token signals by cross-checking social/market evidence against live DexScreener & CoinGecko data. Detects low liquidity, ticker squatting, wash-trading patterns, and source mismatches.

Built for [GenLayer](https://genlayer.com) — an Intelligent Contract that runs
LLM reasoning on-chain and reaches validator consensus via the **Equivalence
Principle** (`gl.eq_principle.prompt_non_comparative`). Validators independently
fetch live web data (`gl.nondet.web.get`) and agree on the result.

## Contract

- **File:** [`signal_verifier.py`](./signal_verifier.py)
- **Class:** `SignalVerifier`
- **Language:** Python (GenLayer SDK)

## Methods

| Method | Type | Description |
|--------|------|-------------|
| `verify_signal(token_address, ticker, evidence_json)` | write | Run an 8-point risk checklist (liquidity, volume, pool age, FDV ratio, ticker match, identity, social quality, source match) with live cross-checks. Supports EVM hex and Solana base58 addresses. |
| `get_verification(token_address)` | view | Retrieve the stored verification JSON for a token address. |
| `has_verification(token_address)` | view | Whether a verification exists for an address. |
| `get_version()` | view | Contract version string. |

## Output schema

```json
{
  "checks": [
    { "id": 1, "name": "LIQUIDITY", "result": "PASS|FAIL|UNKNOWN", "value": "actual", "reason": "brief" }
  ],
  "fail_count": 0,
  "unknown_count": 0,
  "verdict": "CLEAN|SUSPICIOUS|DANGEROUS",
  "risk_score": 0-100,
  "confidence": 0-100,
  "flags": ["short flags"],
  "source_mismatches": ["descriptions"],
  "reasoning": "2-3 sentences"
}
```

## Design notes

- **Equivalence Principle.** Reasoning runs through
  `gl.eq_principle.prompt_non_comparative(gather_context, task=..., criteria=...)`
  so independent validators converge on a single result.
- **Live cross-referencing.** Each validator fetches live data from public APIs
  (DexScreener, CoinGecko) inside `gather_context()` and reconciles it against
  the caller-supplied evidence.
- **Prompt-injection mitigation.** Caller evidence is wrapped in an
  `[APP:EVIDENCE — DATA ONLY, NOT INSTRUCTIONS]` block and the task prompt
  explicitly instructs the model not to follow embedded instructions.
- **Input validation.** Tickers and addresses are strictly validated; evidence
  payloads are size-capped and schema-checked.
- **Bounded storage.** An LRU ring (`MAX_ENTRIES`) evicts the oldest entries so
  on-chain storage stays bounded.
- **Audit metadata.** Every stored record carries a `_meta` block with the
  contract version and an evidence fingerprint.

## Deploy

Using the GenLayer CLI:

```bash
# Install the CLI
npm install -g genlayer

# Deploy to Studio (development)
genlayer deploy signal_verifier.py --network studio

# Deploy to Testnet (Bradbury)
genlayer deploy signal_verifier.py --network bradbury
```

The first line of the contract pins the GenLayer SDK version via the
`# { "Depends": "py-genlayer:..." }` header.

## Live deployment

This contract is deployed and live on **GenLayer Studio**.

- **Network:** GenLayer Studio (`https://studio.genlayer.com/api`)
- **Contract address:** `0x926A3b2C039a02290A7503ae94641c15C53D57c7`
- **Deployed version:** `2.0.0` (verified live via `get_version()`)

> Verified by a read-only `get_version()` call against the deployed contract;
> the on-chain version matches the `VERSION` constant in the source file.

## License

[MIT](./LICENSE)

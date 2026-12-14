# GenLayer SLA Attestor — Intelligent Contract

Verifies a SaaS vendor's SLA claim against its own public status page. Validators fetch the page and reach consensus on SLA_MET / SLA_BREACHED / UNVERIFIABLE, storing the verdict on-chain for SLA credit disputes instead of trusting vendor self-reports.

## Contract
- Network: GenLayer Studio Next (chain 61997), RPC https://studio-dev.genlayer.com/api
- Address: `0x684A6b7dA1e636c3Eb3144784a0322a1043857b8`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0x684A6b7dA1e636c3Eb3144784a0322a1043857b8
- Source: `contracts/`

## Methods
- `attest(status_url, claim)` write — e.g. `attest("https://www.githubstatus.com", "GitHub services operational with no major outage today")`
- `get_attestation(idx)` view — latest attestation JSON
- `get_count()` view

## Deploy
```bash
npm install genlayer-js
node deploy.mjs   # reads code, estimates fees (600/600 timeunits), deployContract, waits FINALIZED
```
Note: pin the runner header exactly as in the source; `py-genlayer:test/latest` are rejected.

## Expected verification result
Calling `attest("https://www.githubstatus.com", "GitHub services operational with no major outage today")` returns `SLA_MET`; `get_count()` = 1 (verified 2026-12-14, tx 0xf8fafa852d46ef784f9e855683186ab731f71d763e1a26576935a30ebb2f5eb2).

## Trust model
Validators independently fetch the authoritative evidence and run the LLM
judgment; consensus is on a closed label only (leader/validator via
`gl.vm.run_nondet_unsafe`). External content is fenced as untrusted data to
resist prompt injection. The verdict + evidence URL are stored on-chain.

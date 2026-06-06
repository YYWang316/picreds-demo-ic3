# πCreds Demo — Trustless Code Audits for ERC-8004 Agents

A single-page demo that makes the ERC-8004 *trust gap* concrete: an agent can show a
glowing on-chain **reputation** while a **πCred** code audit reveals what its code
actually does.

## The thesis

ERC-8004 (Trustless Agents) gives AI agents portable on-chain identity plus trust
signals. Two gaps remain:

- **Reputation is gameable** — anyone can farm positive reviews.
- **The Validation Registry** — the registry meant to carry *verifiable* trust — was
  never deployed.

**πCred** fills the validation gap with a **code-audit credential produced inside a
TEE**: a read-only LLM audit of the agent's code, signed inside an enclave, with its
verdict anchored on-chain through the Validation Registry + a `PiCredVerifier`.

This page shows both signals side by side, for any agent, live from Base Sepolia.

## What's live vs. illustrative

**Live — read from Base Sepolia on every *Verify*:**

- **Identity card** — `IdentityRegistry.tokenURI(agentId)` + `ownerOf(agentId)`
- **Verdict / score** — `ValidationRegistry.getAgentValidations(agentId)` → newest
  request → `PiCredVerifier.getPiCred(...)`
- If an agent has **no πCred on-chain yet**, the verdict shows `—` with
  "No πCred on-chain for this agent yet" — it never fabricates a verdict.

**Illustrative — narrative framing, not live:**

- The **Reputation** block (the gamed 4.5★ lives on Base *mainnet*, not testnet).
- Findings / attestation detail / readable digest (mock until a real `cred.json` is
  served alongside the on-chain hash).

## Using it

- Enter any Base Sepolia **agent id** and click **Verify**.
- Demo presets:
  - **Compliment Agent (malicious) — 6824**
  - **Honest Agent** — enabled once `HONEST_AGENT_ID` is set in the live-read script.

## Configuration

Override block at the top of `index.html` (plain JS, *outside* the bundle):

```js
window.__PICRED_CONFIG = {
  AGENT_ID: 6824,        // initial agent loaded on page open
  // USE_LIVE: false,    // force the mocked values
  // RPC_URL: "https://sepolia.base.org",
};
```

URL params also work: `?agentId=6824`, `?live=0`, `?rpc=<url>`.

## Contracts (Base Sepolia, chainId 84532)

| Contract | Address |
|---|---|
| IdentityRegistry | `0x8004A818BFB912233c491871b3d84c89A494BD9e` |
| ValidationRegistry (proxy) | `0xFd10865Af743B1A542fF01320948d98D00f04735` |
| PiCredVerifier | `0x011e87bbb4d2e09178bf0caf49ac0c8b12a9366f` |

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Use a local server (not `file://`) so the ES-module bundle and the RPC calls work.

## Deploy

Hosted on Vercel — pushing to `main` triggers a redeploy.

## Maintainer note (important)

`index.html` is a single self-contained bundle: the real HTML/CSS/JS is a
JSON-escaped string inside `<script type="__bundler/template">` (around line 185),
with `</` escaped as `<\/`. To edit, decode that string, edit the decoded template,
then re-encode with the *same* escaping. **Do not regenerate the design from scratch**
— it will wipe the live-read wiring (`loadAgent`, the contract reads, the presets).

## Status / TODO

- [ ] Register the honest comparison agent on Base Sepolia → set `HONEST_AGENT_ID`.
- [ ] Submit real πCreds on-chain for **6824** (→ FAIL) and the honest agent (→ PASS)
      so the verdicts populate live.
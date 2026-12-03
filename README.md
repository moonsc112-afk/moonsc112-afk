### moonsc112-afk

Security researcher, smart contracts and web/API authorization surfaces.

I hunt bugs the report-driven way: read the program's rubric and scope first, map
the intended security model, then test whether every route, tool, and token type
enforces the same checks, and prove it with a working PoC.

**Focus**
- Smart contracts: EVM (Solidity/Vyper) and Solana (Anchor). Authorization,
  accounting and rounding, oracle manipulation, reentrancy, privilege escalation,
  loss-of-funds paths.
- Web / API / OAuth / MCP: org and tenant scoping, token-type confusion, IDOR,
  allowlist bypass, confirmation-gate TOCTOU, SSRF, query scoping.

**Selected work**
- [mcp-policy-probe](https://github.com/moonsc112-afk/mcp-policy-probe): local
  harness that reproduces MCP tool policy bypasses on redirect hops, tool aliases,
  and argument confusion, with tests and a sample run.
- [foundry-invariant-starter](https://github.com/moonsc112-afk/foundry-invariant-starter):
  a Foundry invariant harness with a bounded handler, three accounting invariants,
  and a deterministic replay.
- [agent-policy-tests](https://github.com/moonsc112-afk/agent-policy-tests): 14
  pytest cases for agent tool policy, covering aliases, path traversal, argument
  confusion, and markdown image exfiltration.

**Method**
- PoC-first, not scanner output.
- Impact quantified against the program's own severity rubric.
- Rule-compliant: test only what I own, low volume, stop at proof, minimal
  redacted evidence, coordinated disclosure.

**Tooling**
- EVM: Foundry, slither, echidna, medusa, solc-select
- Solana: Anchor / Agave, on-chain PoC against deployed bytecode
- Web/OAuth/MCP: curl and browser harnesses, custom JSON-RPC / PKCE clients
- AI-agent-assisted recon and evidence; account-side actions kept manual

**Activity**
- Bug bounty on HackenProof.

> Pinning reproducible PoCs and disclosed writeups here as they go public.
